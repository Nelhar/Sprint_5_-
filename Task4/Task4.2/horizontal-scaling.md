# Task 4.2: Стратегия горизонтального масштабирования

## Выбранные критичные системы

**API Gateway** — точка входа для всех мобильных запросов, bottleneck при 50k пиков  
**Schedule Service** — основная операция (запись к врачу), синхронная, требует шардирования по врачам

---

## Таблица горизонтального масштабирования

| ИТ-система | Тип масштабирования | Ключевое ограничение | Решение |
|---|---|---|---|
| **API Gateway** | Horizontal (stateless) + Load Balancer + Auto-scaling | Stateless сервис масштабируется хорошо, но нужна синхронизация сессий | **Redis Session Store:** все реплики читают сессию из Redis. Kubernetes HPA: масштабирование при CPU >70% или RPS >8000. Min 10, max 100 реплик |
| **Schedule Service** | Database Sharding (по doctor_id) + Read Replicas | Монолитная БД не масштабируется линейно при 50k пиков. Один инстанс = узкое место | **Sharding по doctor_id:** 10-20 шардов, каждый = 1 Primary + 2 Read Replicas. Write/read split: writes → primary, reads → replicas. Кеш топ-10 врачей (30% запросов) |
| **CRM Service** | Horizontal (stateless) + Connection Pooling | Connection pool исчерпывается при 50k пиков. PostgreSQL single primary = bottleneck для writes | **Stateless replicas (10-20):** load balancer round-robin. PgBouncer connection pooling: max = (CPU cores × 2) + spindle count. Vertical scaling: 16 CPU cores вместо 8 |

---

## 1. API Gateway: Load Balancer + Auto-scaling

### Текущее состояние

- Реплики: 1 (bottleneck)
- Max RPS: ~5,000
- Status: перегрузка при 50k пиков
- CPU utilization: 95%+ (перегруз)
- Latency (p99): 5 сек (timeout)

### Решение

**Load Balancer (NGINX/HAProxy)** распределяет трафик между репликами.  
**Kubernetes HPA** автоматически масштабирует в зависимости от нагрузки.  
**Redis Session Store** хранит сессии, чтобы любая реплика могла обслужить клиента.

**Конфигурация:**
- Load Balancer: NGINX или HAProxy (Layer 7 routing)
- Auto-scaling trigger: CPU >70% или RPS >8000
- Min replicas: 10 (baseline для 500 пользователей)
- Max replicas: 100 (peak capacity для 50k пользователей)
- Session storage: Redis (все экземпляры читают/пишут сессию)

**Ограничение:** Stateless design требует внешнего хранилища сессий  
**Решение:** Redis Session Store → любой API Gateway может обслужить клиента без потери контекста

### Результаты масштабирования

| Метрика | До | После | Целевое |
|---------|---|---|---|
| Реплики | 1 | 10-100 (auto) | 50-100 |
| Max RPS | ~5,000 | 500,000+ | 50,000+ ✅ |
| Latency (p99) | 5 сек | 100-200 ms | <500ms ✅ |
| CPU utilization | 95%+ | 60-70% | 60-70% ✅ |
| Error rate | 5-10% | <0.1% | <0.1% ✅ |

---

## 2. Schedule Service: Database Sharding по doctor_id

### Текущее состояние

- Архитектура: монолит (1 инстанс, 1 БД)
- Запросы: 50k RPS при пике
- Status: 100% CPU, timeouts
- Time to complete: ~10 сек (или timeout)

### Решение

**Database Sharding по doctor_id** горизонтально разбивает данные:
- Shard 0: Doctors 0-999
- Shard 1: Doctors 1000-1999
- Shard N: Doctors 2000+

**Каждый шард:** 1 Primary + 2 Read Replicas (write/read split pattern)

**Маршрутизация:** consistent hashing на doctor_id → определяем нужный шард

**Конфигурация:**
- Number of shards: 10-20
- Replication: 1 Primary + 2 Read Replicas
- Sharding key: doctor_id (врач = атомарная сущность)
- Routing: consistent hashing для равномерного распределения

**Ограничение:** Sharding усложняет cross-shard queries (поиск по пациентам)  
**Решение:** 
- Пациент ищет врачей → scatter-gather по всем шардам + Redis cache (топ-10 врачей = 30% запросов)
- Пациент бронирует у конкретного врача → один шард (знаем doctor_id)

### Результаты масштабирования

| Метрика | До | После | Целевое |
|---------|---|---|---|
| Шарды | 1 | 10-20 | 10-20 ✅ |
| Max RPS на шард | 5,000 RPS | 2,500 RPS (50k / 20) | 2,500 ✅ |
| Latency (p99) | 10 сек | 200-500 ms | <500ms ✅ |
| CPU utilization | 95%+ | 60-70% | 60-70% ✅ |
| Error rate | 5-10% | <0.1% | <0.1% ✅ |

---

## 3. CRM Service: Stateless Replicas + Connection Pooling

### Текущее состояние

- Реплики: 1-2 (bottleneck)
- Connection pool: 100 соединений (исчерпывается)
- PostgreSQL: single primary (write bottleneck)
- Latency (p99): 8 сек

### Решение

**Stateless replicas (10-20):** Load balancer распределяет запросы round-robin.  
**PgBouncer connection pooling:** Экономит соединения к PostgreSQL (max = CPU cores × 2 + spindle count).  
**Read replicas:** Часть запросов идет в read-only replicas.  
**Vertical scaling:** 16 CPU cores вместо 8 (для обработки большей нагрузки).

**Конфигурация:**
- CRM Service replicas: 10-20 stateless инстансов
- Load Balancer: round-robin
- Connection Pool (PgBouncer): max_client_conn = 1000, default_pool_size = 25
- Pool calculation: (8 CPU cores × 2) + 0 spindles = 16 connections per replica
- Read replicas: cascade replication for data distribution

**Ограничение:** PostgreSQL single primary не масштабируется бесконечно по writes  
**Решение:**
- Reads → read-only replicas (cascade)
- Writes → primary only
- Async writes (Event Bus) для non-critical updates
- Vertical scaling: 16 CPU cores (обработка большей нагрузки)

### Результаты масштабирования

| Метрика | До | После | Целевое |
|---------|---|---|---|
| Реплики | 1-2 | 10-20 | 10-20 ✅ |
| Max RPS | ~10,000 | 100,000+ | 100,000+ ✅ |
| Connection pool | 100/100 (exhausted) | 300/1000 | <70% utilization ✅ |
| Latency (p99) | 8 сек | 150-300 ms | <500ms ✅ |
| CPU utilization | 95%+ | 60-70% | 60-70% ✅ |

---

## Итоговая таблица масштабирования

| Система | Тип | Начальная конфиг | Целевая конфиг | Max RPS | Инструменты |
|---------|---|---|---|---|---|
| **API Gateway** | Horizontal (stateless) | 1 replica | 10-100 replicas | 500k+ | NGINX, K8s HPA, Redis |
| **Schedule Service** | Sharding (data) | 1 shard (1 DB) | 10-20 shards (10-20 DBs) | 50k | Consistent hashing, PG replicas |
| **CRM Service** | Horizontal (stateless) | 1-2 replicas | 10-20 replicas | 100k+ | PgBouncer, Load balancer |
| **Redis Cache** | Cluster mode | 3 nodes | 9 nodes (cluster) | 1M+ ops/sec | Redis Cluster, Sentinel |
| **PostgreSQL** | Replication | 1 primary + 2 replicas | 1 primary + 5 replicas | 10k writes/sec | Streaming replication, Patroni |

---

## Метрики успешного масштабирования

**Целевое состояние: 50k одновременных пользователей, <1 сек latency**

| Метрика | До масштабирования | После масштабирования | Целевое |
|---------|--------------------|-----------------------|---------|
| API Gateway latency (p99) | 5 сек (overload) | 100-200 мс | <500ms ✅ |
| Schedule Service latency (p99) | 10 сек (DB bottleneck) | 200-500 мс | <500ms ✅ |
| CRM Service latency (p99) | 8 сек (connection pool) | 150-300 мс | <500ms ✅ |
| CPU utilization | 95%+ (overload) | 60-70% | 60-70% ✅ |
| Connection pool usage | 100/100 (exhausted) | 300/1000 | <70% ✅ |
| Error rate | 5-10% (timeouts) | <0.1% | <0.1% ✅ |
| **Overall System RPS** | **~50 RPS** | **50,000+ RPS** | **50,000+ ✅** |

---

## ПРАВКА 2: Redis Session Store Redundancy (CRITICAL)

**Проблема:** Redis Session Store без явной редундансии → потеря Redis = потеря всех сессий = все пользователи разлогинены.

**Текущая архитектура:** Redis single node  
**Проблема:** Single point of failure, все сессии в памяти

**Решение: Redis Cluster + Sentinel**

```
Redis Cluster Configuration (High Availability):
  
  Primary Cluster (Moscow):
    ├─ Node 1: Master (leader)
    ├─ Node 2: Replica (copy of Node 1)
    └─ Node 3: Replica (copy of Node 1)
  
  Failover:
    Redis Sentinel monitors all nodes
    If Node 1 fails → Sentinel promotes Node 2 to Master (automatic)
    Failover time: < 30 seconds
  
  Persistence:
    ├─ RDB snapshot: every 1 hour
    ├─ AOF (Append-Only File): every second
    └─ Backup to S3: daily (for recovery)
  
  Replication to other regions:
    Moscow → SPB: Redis federation (if needed)
    Moscow → EKB: Redis federation (if needed)
```

**Результат:** Redis downtime < 30s, data loss = 0 (AOF persistence)

---

## ПРАВКА 3: Health Checks для всех сервисов

**Проблема:** Нет явных health checks описаны, Load Balancer не знает, живой ли сервис.

**Решение:** GET /health endpoint для каждого сервиса

```
Health Check Endpoints (стандартный для всех):

GET /health
Response:
  200 OK {
    "status": "healthy",
    "version": "1.0.0",
    "timestamp": "2024-02-15T14:30:00Z",
    "checks": {
      "database": "OK",
      "cache": "OK",
      "message_bus": "OK"
    }
  }

Load Balancer Configuration (все сервисы):
  ├─ Health Check Interval: 10 сек
  ├─ Timeout: 2 сек
  ├─ Unhealthy Threshold: 3 failed checks → remove from LB
  ├─ Healthy Threshold: 2 successful checks → add to LB
  └─ Path: /health (priority), /actuator/health (fallback)
```

---

## ПРАВКА 4: Geographical Sharding для РФ (если по всей стране)

**Предположение:** Сервис работает по всей России (11+ часовых поясов).

**Архитектура: 5 региональных кластеров**

```
Regional Clusters:

1. Московский регион (MSK) - главный
   ├─ IDP (auth.msk.zdorove.plus)
   ├─ API Gateway (api.msk.zdorove.plus) - 10-100 replicas (HPA)
   ├─ PostgreSQL Primary + 2 read replicas
   ├─ Redis Cluster (3 nodes)
   └─ RabbitMQ (3 nodes)

2. Петербургский регион (SPB) - replica
   ├─ API Gateway (api.spb.zdorove.plus) - 5-50 replicas
   ├─ PostgreSQL read-only replica (streaming replication from MSK)
   └─ RabbitMQ replica node (federation)

3. Екатеринбургский регион (EKB) - replica
   ├─ API Gateway (api.ekb.zdorove.plus) - 5-30 replicas
   └─ PostgreSQL read-only replica

4. Новосибирский регион (NSK) - replica
   ├─ API Gateway (api.nsk.zdorove.plus) - 5-30 replicas
   └─ PostgreSQL read-only replica

5. Владивостокский/Сахалинский регион (VVO) - replica
   ├─ API Gateway (api.vvo.zdorove.plus) - 5-30 replicas
   └─ PostgreSQL read-only replica

Geo-Routing (Cloudflare):
  Client IP detected → Route to nearest region
  Moscow IP → api.msk.zdorove.plus (0-50ms latency)
  SPB IP → api.spb.zdorove.plus (20-100ms latency)
  EKB IP → api.ekb.zdorove.plus (100-200ms latency)
  NSK IP → api.nsk.zdorove.plus (150-300ms latency)
  ...
  
  Health checks per region:
    If SPB down → redirect to MSK (30ms extra latency, acceptable)
    If EKB down → redirect to NSK or MSK

Data Replication Strategy:
  Write: All writes go to PostgreSQL Primary (Moscow) only
  Read: 
    - Moscow queries → use Primary + local replicas
    - SPB queries → use SPB read replica (sync from MSK)
    - EKB queries → use EKB read replica
    - ...
  
  RPO (Recovery Point Objective): 0 (synchronous replication)
  RTO (Recovery Time Objective): < 1 min (automated failover)
```

---

## ПРАВКА 5: Cloudflare DDoS + CDN + WAF (в Task 4.3)

[See Task 4.3 security-measures.md update below]
