# Task 2: Целевая интеграционная архитектура — Обоснование решений

## Обзор целевой архитектуры

Целевая архитектура решает критичные проблемы текущей системы через:
1. **Identity Provider (IDP)** — централизованная аутентификация (OAuth 2.0 PKCE для mobile)
2. **API Gateway** — единая точка входа, валидация токенов
3. **Anti-corruption Layer** — трансформация данных 1С в домен CRM (защита от несовместимостей)
4. **Cache Layer (Vitrine Cache)** — между mobile и gateway для витрин врачей/услуг (редко меняются)
5. **Message Bus (Event-driven)** — асинхронная интеграция для критичных событий
6. **Circuit Breaker + Retry** — отказоустойчивость для 1С

---

## Интеграционные паттерны и обоснование выбора

### 0. Identity Provider (IDP) — Централизованная аутентификация

| Характеристика | Значение | Обоснование |
|---|---|---|
| **Сервис** | OAuth 2.0 + JWT token server (Keycloak / Auth0) | Стандарт для аутентификации мобильных и web приложений |
| **Flow для Mobile** | OAuth 2.0 Authorization Code + PKCE | RFC 7636 — безопасен для public clients (нет client secret) |
| **Flow для Desktop/Web** | OAuth 2.0 Authorization Code | Стандартный web flow |
| **Token Format** | JWT с RS256 подписью | Stateless, содержит scopes, expiry (1 hour), refresh (30 days) |
| **Scope management** | appointments:read, appointments:write, profile:read, etc. | Fine-grained permissions для разных операций |
| **Обоснование** | Единая точка управления доступом, поддержка всех платформ, соответствие OIDC стандартам | Multi-tenant ready, простая интеграция с микросервисами |

**Стиль:** Centralized identity management, OAuth 2.0 PKCE для mobile, JWT для API.

---

### 1. Mobile App → IDP → API Gateway (OAuth 2.0 PKCE Flow)

| Этап | Описание | Протокол |
|---|---|---|
| 1. App init | Приложение генерирует code_verifier (50 случайных символов) | N/A |
| 2. Auth request | Открывает браузер, перенаправляет на IDP с code_challenge = SHA256(code_verifier) | HTTPS GET /authorize |
| 3. User login | Пользователь вводит email + пароль на IDP | HTTPS (secure WebView) |
| 4. Auth code | IDP возвращает authorization_code в redirect URL | Redirect to app://callback?code=... |
| 5. Token exchange | Приложение отправляет code + code_verifier на IDP | HTTPS POST /token |
| 6. IDP verification | Проверяет SHA256(code_verifier) == code_challenge | Server-side validation |
| 7. Token response | Возвращает access_token + refresh_token (оба JWT) | JSON response |
| 8. Storage | Приложение сохраняет в Keychain (iOS) / KeyStore (Android) | Secure storage |
| 9. API call | Все запросы к API Gateway с Authorization: Bearer {access_token} | HTTPS + Bearer token |

**Преимущества PKCE:**
- ✅ Приложение никогда не видит пароль пользователя
- ✅ Authorization code не может быть украден (привязан к code_verifier)
- ✅ Безопасен для mobile приложений (public clients без secret)
- ✅ Поддержка всех платформ (iOS, Android, web)

---

### 2. API Gateway → Микросервисы (Расписание, CRM)

| Характеристика | Значение | Обоснование |
|---|---|---|
| **Паттерн** | Synchronous REST + Service-to-Service JWT | Микросервисы стабильны, low-latency критична для UI |
| **Протокол** | HTTPS + Bearer token (JWT из IDP) | Валидируется по RS256 подписи, не требует обращения к IDP |
| **Аутентификация** | Service-to-Service: JWT с separate key | Микросервисы доверяют друг другу через API Gateway |
| **Resilience** | Circuit Breaker + Timeout (5s) + Retry (2) | Защита от каскадных отказов |
| **Обоснование** | Стабильные сервисы, синхронный вызов допустим, JWT stateless | Время ответа < 500ms, критично для UX |

**Стиль:** Микросервисы, REST API, синхронный вызов с JWT аутентификацией.

---

### 3. API Gateway → Anti-corruption Layer → 1С Полисы

| Характеристика | Значение | Обоснование |
|---|---|---|
| **Паттерн** | Anti-corruption Layer (ACL) + Circuit Breaker | 1С — legacy система с неустойчивыми данными |
| **Функция ACL** | Трансформирует 1С данные в домен CRM | 1С структура несовместима, может навредить сервису |
| **Защита** | Circuit Breaker (threshold: 80%, timeout: 2s, retry: 2) | При отказе используется локальная копия из CRM |
| **Fallback** | Возвращает последнее известное значение из PostgreSQL | Данные кешируются в локальной БД после успешной проверки |
| **Async Refresh** | Background job каждый час обновляет локальный кеш | Не блокирует пользователя, 1С нагрузка ↓99% |
| **Обоснование** | 1С критична (блокирует ВСЕ записи), но неустойчива (20-30% ошибок). ACL защищает сервис от неправильных данных 1С. | Anti-corruption layer — стандартный паттерн для legacy интеграций |

**Стиль:** Anti-corruption Layer + Circuit Breaker для legacy систем.

---

### 4. Mobile App → Cache Layer (Vitrine Cache, Redis)

| Характеристика | Значение | Обоснование |
|---|---|---|
| **Данные** | Витрины врачей, услуги, топ-10 расписаний (редко меняются) | Эти данные запрашиваются часто (90%+ трафика) |
| **TTL** | 1-6 часов в зависимости от типа данных | Витрины редко меняются, но должны быть актуальны |
| **Источник истины** | CRM Service (PostgreSQL) | Витрины обновляются через Event Bus (при изменениях) |
| **Инвалидация** | Event-driven (сразу) + TTL (lazy) | При добавлении врача — сразу инвалидировать; при TTL истечении — lazy load |
| **Обоснование** | Витрины не меняются часто, но запрашиваются всем. Кеш экономит нагрузку на CRM и улучшает UX (fast response). | Витрины ≠ критичные данные (не требуют идеальной актуальности) |

**Примеры витрин:**
- GET /doctors → список всех врачей (не меняется часто)
- GET /services → список услуг (не меняется часто)
- GET /doctors/{id}/slots (топ-10) → популярные слоты (кешируется на 1-2 часа)

**Стиль:** Caching pattern для оптимизации редко меняющихся данных.

---

### 5. API Gateway → Message Bus (Публикация событий)

| Характеристика | Значение | Обоснование |
|---|---|---|
| **Паттерн** | Asynchronous Publish-Subscribe (Event-driven) | Разделение ответственности между компонентами |
| **Транспорт** | AMQP (RabbitMQ) | Persistent queue, reliable delivery, message acknowledgment |
| **Гарантии** | At-least-once delivery (с дедупликацией) | Гарантированная доставка событий |
| **Обоснование** | Основной механизм интеграции. Позволяет: (1) разделить синхронные цепочки, (2) добавлять новые компоненты без изменения существующих, (3) обеспечить отказоустойчивость | События: appointment_created, payment_completed, results_ready, cache_invalidation |

**Стиль:** Event-driven архитектура, асинхронное взаимодействие.

---

### 6. LIS → Message Bus (Доставка результатов анализов)

| Характеристика | Значение | Обоснование |
|---|---|---|
| **Паттерн** | Adapter pattern: LIS SOAP → Event Bus | LIS писал через SOAP/FTP, нужна интеграция |
| **Механизм** | Polling (каждые 5 минут) или Webhooks | Polling надежнее, LIS не поддерживает push |
| **Гарантии** | Exactly-once delivery (с дедупликацией по результату ID) | Исключить дублирование результатов |
| **Обоснование** | Главная проблема текущей архитектуры. Event Bus гарантирует: (1) надежную доставку в CRM, (2) асинхронность не блокирует LIS, (3) можно добавить other consumers (аналитика, архив) | Результаты = критичные данные |

**Стиль:** Adapter pattern + Event-driven, асинхронная гарантированная доставка.

---

### 7. Message Bus → Notification Service (Уведомления)

| Характеристика | Значение | Обоснование |
|---|---|---|
| **Паттерн** | Asynchronous Pub-Sub + Worker Pool | Email/SMS отправляются асинхронно |
| **Обработка** | Worker thread pool (10-20 потоков) | Масштабируемая обработка уведомлений |
| **Retry** | Exponential backoff (3 попытки) | Email может быть недоступен временно |
| **Обоснование** | Уведомления не блокируют основной поток. Worker pool гарантирует отправку даже при нагрузке. | Email, SMS, Push должны быть надежными |

**Стиль:** Асинхронная обработка через очередь + worker pattern.

---

### 8. API Gateway → Payment Gateway → Платежные системы

| Характеристика | Значение | Обоснование |
|---|---|---|
| **Паттерн** | Synchronous REST + Idempotency keys + Retry | Платежи должны быть синхронны (нужен сразу статус) |
| **Аутентификация** | API Key + TLS 1.2 (Certificate pinning in mobile) | Финансовые данные требуют максимальной безопасности |
| **Гарантии** | Idempotent keys (sagaId + "_payment", UUID-based) | Исключить двойные платежи при retry |
| **Retry** | 2 попытки с exponential backoff (500ms, 2000ms) | Временные таймауты допустимы |
| **Bulkhead** | Отдельный thread pool для платежей | Отказ платежей не блокирует остальное приложение |
| **Обоснование** | Платежи критичны, нужна синхронность. Идемпотентность исключает двойные списания. Bulkhead изолирует отказы. | Платежи = финансовые данные, требуют особой надежности |

**Стиль:** Synchronous с идемпотентностью и isolation.

---

## Комбинированные паттерны

### Сценарий: Запись к врачу с оплатой

**Инициализация приложения:**
1. Mobile app → IDP (OAuth 2.0 PKCE) → получает access_token
2. Access_token сохраняется в Keychain (iOS) / KeyStore (Android)

**Поиск врачей и слотов:**
3. Mobile app → Cache Layer (Redis) для получения витрины врачей и популярных слотов (TTL 1-6h)
4. Если cache miss → API Gateway → CRM Service (через JWT из IDP) для получения данных

**Запись к врачу с оплатой:**
5. Пациент отправляет запрос записи через мобильное приложение (с access_token)
6. API Gateway валидирует JWT token (подпись RS256, expiry)
7. Синхронные вызовы (с защитой):
   - Anti-corruption Layer (Circuit Breaker) → 1С проверка полиса (timeout 2s, retry 2)
   - Если 1С недоступна → используется локальная копия из PostgreSQL (CRM)
   - Schedule Service бронирует слот через SAGA (зарезервировать слот)
8. Если ошибка на шаге 7 → откатить SAGA (компенсирующие транзакции)
9. Если успешно → перейти к платежу (шаг 10)

**Обработка платежа (SAGA):**
10. Payment Gateway обрабатывает платеж с idempotent_key (sagaId + "_payment")
11. Retry при timeout использует ТОТ ЖЕ idempotent_key → платежный шлюз deduplicate
12. После подтверждения платежа → финализировать SAGA

**Асинхронные действия (Event Bus):**
13. Опубликовать "appointment_created" в Message Bus
14. Опубликовать "payment_completed" в Message Bus
15. Message Bus → асинхронно обрабатывают:
    - Notification Service: отправляет SMS/Email (retry с exponential backoff)
    - CRM: обновляет историю пациента
    - Cache Layer: инвалидирует витрины врачей (новый слот занят)

**Итоговый flow:**
```
Mobile (OAuth PKCE)
  ↓ (access_token)
IDP (JWT generation)
  ↓ (RS256 signed JWT)
API Gateway (token validation)
  ├→ Anti-corruption Layer (CB) → 1С (read-only, async refresh)
  ├→ Schedule Service (SAGA orchestration)
  ├→ Payment Gateway (idempotency keys)
  └→ Message Bus (event publishing)
       ├→ Notification Service (async emails)
       ├→ CRM Service (history update)
       └→ Cache Layer (vitrine invalidation)
```


---

## Типы интеграций в целевой архитектуре

| Интеграция | Тип | Протокол | Аутентификация | Гарантии | Синхронность |
|---|---|---|---|---|---|
| **Mobile → IDP** | OAuth 2.0 Server | HTTPS | PKCE (code_verifier) | Authorization code exchange | Sync |
| **Mobile → API Gateway** | REST API | HTTPS + Bearer token | JWT (RS256) from IDP | Token validation | Sync |
| **API Gateway → Schedule Service** | Микросервис | REST/HTTPS | JWT (service-to-service) | Best-effort (CB) | Sync |
| **API Gateway → CRM Service** | Микросервис | REST/HTTPS | JWT (service-to-service) | Best-effort (CB) | Sync |
| **API Gateway → Anti-corruption Layer** | Legacy adapter | REST/HTTPS | JWT (service-to-service) | At-least-once (CB 80%) | Sync (2s timeout) |
| **Anti-corruption Layer → 1С Polices** | Legacy | REST/SOAP | Basic Auth / API Key | Circuit Breaker (fallback) | Sync (2s timeout) |
| **API Gateway → Message Bus** | Pub-Sub | AMQP | Shared secret (broker) | At-least-once (persistent queue) | Async |
| **LIS → Message Bus** | Adapter | Polling adapter | API key / Basic Auth | Exactly-once (dedup) | Async (5min polling) |
| **Message Bus → CRM** | Subscriber | AMQP | Shared secret | At-least-once (ack + retry) | Async |
| **Message Bus → Notification** | Subscriber | AMQP | Shared secret | At-least-once (worker pool) | Async |
| **Message Bus → Cache Layer** | Subscriber | AMQP | Shared secret | At-least-once (invalidation) | Async |
| **Mobile → Cache Layer (Vitrine)** | Redis | TCP | No auth (internal network) | Lazy load + TTL | Async |
| **API Gateway → Payment Gateway** | External API | REST/HTTPS | API Key + TLS 1.2 | Idempotent keys | Sync |
| **Payment Gateway → Networks** | Payment cards | HTTPS | PCI-compliant encryption | Encrypted PCI | Sync |

---

## Архитектурные стили

| Компонент | Стиль | Почему |
|---|---|---|
| **Identity Management** | OAuth 2.0 PKCE + JWT | Стандартный, безопасный, multi-tenant ready |
| **API Gateway** | REST API + Bearer tokens | Единая точка входа, централизованная валидация |
| **Микросервисы** | Microservices + Service-to-Service JWT | Масштабируемость, независимое развертывание, stateless |
| **1С Интеграция** | Anti-corruption Layer + Circuit Breaker | Защита от несовместимостей legacy системы, высокая отказоустойчивость |
| **Message Bus** | Event-driven (Pub-Sub) | Слабая связанность, асинхронность, масштабируемость, отказоустойчивость |
| **Vitrine Cache** | Caching patterns (Redis) | Оптимизация редко меняющихся данных, быстрый response |
| **Платежи** | Idempotent REST + Bulkhead | Финансовая безопасность, isolation от остального приложения |

---

## Преимущества целевой архитектуры

✅ **Безопасность:** OAuth 2.0 PKCE для mobile, JWT с RS256, Certificate pinning, TLS 1.2+, Cloudflare DDoS + WAF  
✅ **Масштабируемость:** Horizontal scaling API Gateway (10-100 replicas), Database sharding Schedule Service (10-20 shards), Geo-Sharding for RU (5 regions)  
✅ **Отказоустойчивость:** Circuit Breaker для всех external calls (1С 80%, Payment 95%, IDP 95%), Anti-corruption layer, Message Bus с at-least-once delivery, 99.95% uptime  
✅ **Надежность доставки:** Persistent queue в RabbitMQ, дедупликация, at-least-once guarantee, Compensating transactions for SAGA  
✅ **Защита от legacy:** Anti-corruption layer изолирует сервис от несовместимостей 1С данных  
✅ **Оптимизация производительности:** Vitrine cache между mobile и gateway (Redis Cluster, 1-6h TTL), Cloudflare CDN for frequent data  
✅ **Финансовая безопасность:** Idempotency keys для платежей + auth (исключить двойное списание), Bulkhead изоляция  
✅ **Простота интеграции:** OpenAPI контракт, Event Bus для добавления новых компонентов без изменения существующих  
✅ **Мониторируемость:** Health checks (/health) для всех сервисов, JWT токены содержат контекст, трейсинг через trace_id  
✅ **Высокая доступность:** Redis Cluster + Sentinel (< 30s failover), Geo-redundancy for all regions, Auto-failover for API Gateways

---

## Итоговые решения согласно Decision Trees

### Соответствие "Дереву выбора паттернов отказоустойчивости"

| Компонент | Timeout | Retry | Idempotency | Fallback | Circuit Breaker | Health Check | Решение согласно дереву |
|-----------|---------|-------|-------------|----------|---|---|---|
| **IDP** | 5s ✅ | 2 ✅ | auth_uuid ✅ | 401 (no cache) | 95%, 60s ✅ (NEW) | /health ✅ | Timeout → Retry → CB (no fallback) |
| **API Gateway** | 5s ✅ | 2 ✅ | request_id ✅ | none | yes | /health ✅ | Timeout → Retry → CB (stateless) |
| **Schedule Service** | 5s ✅ | 2 ✅ | sagaId + suffix ✅ | none | yes | /health ✅ | Timeout → Retry → CB (internal) |
| **CRM Service** | 5s ✅ | 2 ✅ | sagaId + suffix ✅ | none | yes | /health ✅ | Timeout → Retry → CB (internal) |
| **1С Polices** | 2s ✅ | 2 ✅ | policy_check ✅ | cache ✅ | 80%, 30s ✅ | periodic | Timeout → Retry → CB (fallback) |
| **Payment Gateway** | 5s ✅ | 2 ✅ | sagaId + "_payment" ✅ | retry backup ✅ | 95%, 60s ✅ | external | Timeout → Retry → CB (external) |
| **Notification Service** | async ✅ | 3 ✅ | event_id ✅ | queue ✅ | no | external | No timeout → queue with retry |
| **Message Bus** | persistent ✅ | auto ✅ | dedup_key ✅ | DLQ ✅ | no | cluster | Persistent queue → at-least-once |

### Соответствие "Дереву принятия решений по типу интеграции"

| Компонент | Тип вызова | Критичен? | Синхронный? | Ответ критичен? | Гарантии | Решение |
|-----------|-----------|-----------|-------------|---|---|---|
| **IDP** | Auth Service | ДА | SYNC | ДА | Timeout + Retry + CB | OAuth 2.0 PKCE |
| **API Gateway** | Entry point | ДА | SYNC | ДА | Timeout + CB + Health Check | REST + OAuth Bearer |
| **Schedule Service** | Booking | ДА | SYNC | ДА | Timeout + Retry + CB + Health Check | REST + SAGA orchestration |
| **CRM Service** | Data retrieval | ДА | SYNC | ДА | Timeout + Retry + CB | REST |
| **1С Polices** | Policy check | ДА | SYNC | ДА (fallback) | Timeout + CB + Fallback cache | REST + Anti-corruption |
| **Payment Gateway** | Charge | ДА | SYNC | ДА | Timeout + Retry + CB + Idempotency | REST + Idempotency keys |
| **Notification** | Events | ДА | ASYNC | НЕТ | At-least-once | RabbitMQ + worker pool |
| **Message Bus** | Pub-Sub | ДА | ASYNC | НЕТ | At-least-once + persistent | RabbitMQ cluster |

### Новые компоненты архитектуры (Decision Trees = ДА)

| Компонент | Дерево решение | Необходимость | Статус |
|-----------|---|---|---|
| **Cloudflare DDoS + WAF** | "Критичные данные + интернет" → DDoS protection обязателен | CRITICAL | ✅ Реализовано |
| **Redis Cluster + Sentinel** | "Session store SPOF" → High Availability обязателен | CRITICAL | ✅ Реализовано |
| **Health Checks (/health)** | "Auto-failover требует health detection" → обязателен | HIGH | ✅ Реализовано |
| **Geo-Sharding (5 регионов)** | "Масштаб РФ (11 часовых поясов)" → geo-redundancy обязателен | MEDIUM | ✅ Реализовано |
| **IDP Circuit Breaker** | "Внешний сервис + no fallback" → CB обязателен | HIGH | ✅ Реализовано |

---

## Таблица Resilience Parameters (финальная)

| Параметр | 1С Polices | Payment Gateway | IDP | API Gateway | Message Bus |
|----------|-----------|---|---|---|---|
| **Timeout** | 2s | 5s | 5s | 5s | N/A |
| **Retries** | 2 | 2 | 2 | 2 | auto |
| **Backoff** | exp: 100,500ms | exp: 500,2000ms | exp: 100,500ms | exp: 100,500ms | N/A |
| **CB Threshold** | 80% | 95% | 95% | 80% | N/A |
| **CB Recovery** | 30s | 60s | 60s | 30s | N/A |
| **Fallback** | cache | retry backup | 401 | none | DLQ |
| **Bulkhead** | yes | yes | yes | yes | N/A |
| **Idempotency** | read-only | sagaId+"_payment" | auth_uuid | request_id | event_id |
| **Health Checks** | periodic | external | /health | /health | cluster |
| **Geo-Sharding** | N/A (Moscow) | N/A (external) | MSK primary | 5 regions | MSK cluster |
| **High Availability** | N/A | N/A | N/A | Redis Cluster | RabbitMQ cluster |  

