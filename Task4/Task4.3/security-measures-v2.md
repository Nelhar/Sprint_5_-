# Task 4.3: Проектирование базовых мер безопасности

## 1. Схема аутентификации пользователей

### Выбранный подход: OAuth 2.0 + PKCE (Authorization Code Flow)

**Почему OAuth 2.0 PKCE?**
- Стандарт для мобильных приложений (RFC 7636)
- Приложение никогда не видит пароль (только token)
- Безопасен для public clients (нет client secret)
- Поддерживается всеми платформами (iOS, Android, Web)

### Процесс аутентификации (RFC 8252: System Browser, NOT WebView)

**⚠️ ВАЖНО:** RFC 8252 требует для нативных приложений использовать СИСТЕМНЫЙ браузер, не встроенный WebView!

1. **Приложение генерирует code_verifier** (50 случайных символов)
2. **Вычисляет code_challenge** = SHA256(code_verifier)
3. **ОТКРЫВАЕТ СИСТЕМНЫЙ БРАУЗЕР** (не WebView внутри приложения):
   - iOS: `ASWebAuthenticationSession` (или `SFSafariViewController`)
   - Android: `Chrome Custom Tabs` (или системный браузер)
   - Web: обычный браузер
4. **Пользователь вводит** email + пароль в СИСТЕМНОМ браузере (не в приложении)
   - Преимущество: браузер имеет собственную защиту (Autofill, password managers, etc)
   - Пароль никогда не передается в приложение
   - User agent detection: браузер может обнаружить фишинг
5. **Auth Server создает** authorization_code, перенаправляет на приложение (deep link)
6. **Приложение ловит** authorization_code через redirect URL (custom scheme)
7. **Отправляет на Auth Server:** authorization_code + code_verifier
8. **Auth Server проверяет:** SHA256(code_verifier) == code_challenge (сохраненный)
9. **Если верно:** возвращает access_token + refresh_token
10. **Приложение сохраняет** в Keychain (iOS) или KeyStore (Android)
11. **Все запросы** отправляет с Authorization: Bearer {access_token}

### Token Format: JWT (JSON Web Token)

```
Header:  {"alg": "RS256", "typ": "JWT", "kid": "2024-key-1"}
Payload: {
  "sub": "patient_12345",
  "email": "ivan@example.com",
  "scopes": ["appointments:read", "profile:read"],
  "iat": 1642512000,
  "exp": 1642515600,      (1 hour)
  "iss": "https://auth.zdorove.plus"
}
Signature: RS256(header.payload, private_key)
```

**Преимущества JWT:**
- Stateless (не нужно проверять БД, только подпись)
- Информация о пользователе в самом token
- Защита от подделки (RSA подпись)
- Можно кешировать проверки

---

## Авторизация (Authorization) на основе OAuth 2.0 Scopes

**Принцип:** После успешной аутентификации (получение access_token), проверяем права пользователя через **scopes** в JWT.

### JWT Payload с Scopes

```json
{
  "sub": "patient_12345",
  "email": "ivan@example.com",
  "scopes": ["appointments:read", "appointments:write", "profile:read"],
  "roles": ["patient"],
  "iat": 1642512000,
  "exp": 1642515600,
  "iss": "https://auth.zdorove.plus"
}
```

### Доступные Scopes

| Scope | Кто | Доступ | Примеры |
|-------|-----|--------|---------|
| **appointments:read** | Пациент, Врач, Admin | GET /appointments | Список записей пациента |
| **appointments:write** | Пациент, Admin | POST /appointments (создание) | Бронирование записи |
| **appointments:cancel** | Пациент, Admin | DELETE /appointments/{id} | Отмена записи |
| **profile:read** | Пациент, Admin | GET /profile | Профиль пациента |
| **profile:write** | Пациент, Admin | PUT /profile | Обновление профиля |
| **results:read** | Пациент, Admin | GET /lab-results | Результаты анализов |
| **doctors:read** | Public (no auth) | GET /doctors | Поиск врачей |
| **admin:users** | Admin only | GET/PUT /admin/users | Управление пользователями |
| **admin:reports** | Admin only | GET /admin/reports | Отчеты по клинике |

### Проверка Authorization в API Gateway

```java
@Component
public class AuthorizationFilter implements Filter {
    
    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) 
            throws IOException, ServletException {
        
        HttpServletRequest httpRequest = (HttpServletRequest) request;
        String path = httpRequest.getRequestURI();
        String method = httpRequest.getMethod();
        
        // Шаг 1: Получить JWT токен из Authorization header
        String token = extractToken(httpRequest);
        if (token == null) {
            sendError(response, 401, "Missing Authorization header");
            return;
        }
        
        // Шаг 2: Проверить подпись (статический ключ, кеш)
        JwtClaims claims = verifyJWT(token);
        if (claims == null) {
            sendError(response, 401, "Invalid token signature");
            return;
        }
        
        // Шаг 3: Определить требуемый scope для endpoint-а
        String requiredScope = getRequiredScope(method, path);
        // Пример: GET /appointments → "appointments:read"
        //         POST /appointments → "appointments:write"
        
        // Шаг 4: Проверить наличие scope в JWT
        List<String> userScopes = (List<String>) claims.get("scopes");
        if (!userScopes.contains(requiredScope)) {
            sendError(response, 403, "Insufficient permissions (missing scope: " + requiredScope + ")");
            return;
        }
        
        // Шаг 5:授权通过, продолжить цепь фильтров
        httpRequest.setAttribute("user_id", claims.get("sub"));
        httpRequest.setAttribute("scopes", userScopes);
        chain.doFilter(request, response);
    }
    
    private String getRequiredScope(String method, String path) {
        if (path.startsWith("/appointments")) {
            if ("GET".equals(method)) return "appointments:read";
            if ("POST".equals(method)) return "appointments:write";
            if ("DELETE".equals(method)) return "appointments:cancel";
        }
        if (path.startsWith("/profile")) {
            if ("GET".equals(method)) return "profile:read";
            if ("PUT".equals(method)) return "profile:write";
        }
        if (path.startsWith("/lab-results")) return "results:read";
        if (path.startsWith("/admin")) return "admin:" + path.split("/")[2];
        return "unknown";
    }
}
```

### Authorization Errors (HTTP Response)

**403 Forbidden — Insufficient Permissions:**
```json
{
  "success": false,
  "error": {
    "code": "INSUFFICIENT_PERMISSIONS",
    "message": "Your account does not have permission to perform this action",
    "required_scope": "appointments:write",
    "available_scopes": ["appointments:read", "profile:read"]
  }
}
```

### Примеры Authorization Scenarios

#### Сценарий 1: Пациент пытается получить чужой профиль

```
Request:
  GET /profile/patient_67890
  Authorization: Bearer {token_for_patient_12345}
  Scopes in token: [appointments:read, profile:read]

Check:
  1. Token valid ✅
  2. Has scope "profile:read" ✅
  3. But trying to access different patient_id
     → Need additional resource-level authorization
  
Response: 403 Forbidden
  "You can only access your own profile"
```

#### Сценарий 2: Врач пытается создать запись

```
Request:
  POST /appointments
  Authorization: Bearer {token_for_doctor_123}
  Scopes in token: [appointments:read]  (врачи не могут создавать, только смотреть)

Check:
  1. Token valid ✅
  2. Requires scope "appointments:write"
  3. But token has only "appointments:read"
  
Response: 403 Forbidden
  "Insufficient permissions (missing scope: appointments:write)"
```

#### Сценарий 3: Admin пытается удалить пользователя

```
Request:
  DELETE /admin/users/patient_12345
  Authorization: Bearer {token_for_admin_999}
  Scopes in token: [admin:users, admin:reports, appointments:read]

Check:
  1. Token valid ✅
  2. Requires scope "admin:users"
  3. Has scope "admin:users" ✅
  
Response: 204 No Content
  User successfully deleted
```

### Resource-Level Authorization (дополнительно)

Для более детальной проверки прав (пациент может видеть только свои записи):

```java
@RestController
@RequestMapping("/appointments")
public class AppointmentsController {
    
    @GetMapping("/{appointment_id}")
    public ResponseEntity<Appointment> getAppointment(
            @PathVariable String appointment_id,
            @RequestAttribute String user_id,
            @RequestAttribute List<String> scopes) {
        
        // Шаг 1: Проверить scope
        if (!scopes.contains("appointments:read")) {
            return ResponseEntity.status(403).build();
        }
        
        // Шаг 2: Получить запись из БД
        Appointment appointment = appointmentService.findById(appointment_id);
        
        // Шаг 3: Проверить owner (пациент может видеть только свои)
        if (!appointment.patient_id.equals(user_id)) {
            return ResponseEntity.status(403).build();  // Чужая запись
        }
        
        return ResponseEntity.ok(appointment);
    }
}
```

### Сравнение Authorization подходов

| Подход | Способ реализации | Безопасность | Масштабируемость | Выбор |
|--------|-----------------|--------------|------------------|--------|
| **No Authorization** | Только аутентификация | ❌ Низкая | N/A | ❌ Опасно |
| **Role-based (RBAC)** | if(user.role == "admin") { ... } | ⚠️ Средняя | Ограничена | ⚠️ Для MVP |
| **Scope-based (OAuth)** | if(token.scopes.contains("admin:users")) { ... } | ✅ Высокая | ✅ Хорошо масштабируется | ✅ **Выбран** |
| **Attribute-based (ABAC)** | Complex rules с attributes | ✅ Очень высокая | Сложно | ⚠️ Для enterprise |

---

## 2. Политики Rate Limiting

| Тип запроса | Лимит | Единица времени | Действие при превышении | Обоснование |
|---|---|---|---|---|
| **Публичный: "Поиск врачей"** | 100 | 1 мин | 429 Too Many Requests | Открытый API, защита от DoS; поиск дорогостоящий |
| **Авторизованный: "Создание записи"** | 20 | 1 мин | 429 Too Many Requests | Критичный ресурс; клиент не может создать 20 записей/мин |
| **Авторизованный: "Получение записей"** | 300 | 1 мин | 429 Too Many Requests | Read-only, но защита от спама |
| **Авторизованный: "Обновление профиля"** | 10 | 1 мин | 429 Too Many Requests | Редко меняется профиль |
| **OAuth: "Запрос токена"** | 5 | 15 мин | 429 (lockout) | Защита от brute-force атак |
| **API: "Health check"** | 10,000 | 1 мин | Без ограничений | Для мониторинга |

### Реализация Rate Limiting

**Хранилище:** Redis с ключом формата `rl:{user_id}:{endpoint}` и TTL по длительности окна.

**Алгоритм:**
1. Получить counter из Redis для ключа
2. Если counter >= лимит → вернуть 429 Too Many Requests
3. Если counter < лимит → increment counter, установить TTL, вернуть 200
4. Response headers: RateLimit-Limit, RateLimit-Remaining, RateLimit-Reset, Retry-After

**Ответ 429:**
```json
{
  "success": false,
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Слишком много запросов. Повторите попытку через минуту.",
    "retry_after": 60
  }
}
```

---

## 3. Меры защиты при передаче данных

### Таблица обязательных мер защиты

| Мера | Реализация | Статус |
|------|-----------|--------|
| **HTTPS/TLS 1.2+** | Все endpoints через HTTPS (port 443). HTTP → HTTPS redirect (301). HSTS header: max-age=31536000 | ✅ Обязательно |
| **Сертификаты** | Signed by trusted CA (Let's Encrypt / Sectigo). Certificate pinning в мобильном приложении | ✅ Обязательно |
| **Strong ciphers** | TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384. No deprecated ciphers (SSLv3, TLSv1.0). Perfect Forward Secrecy (PFS) | ✅ Обязательно |
| **Encryption at rest** | Чувствительные данные (полисы, результаты) шифруются в БД. Encryption key в KMS, не в коде. Database encryption: EBS encryption (AWS) | ✅ Обязательно |
| **Защита от MITM** | Certificate pinning в приложении. OCSP stapling. CAA records | ✅ Обязательно |
| **Security headers** | Content-Security-Policy, X-Frame-Options: DENY, X-Content-Type-Options: nosniff, HSTS | ✅ Обязательно |
| **Защита от SQL injection** | Prepared statements (parameterized queries). ORM (Hibernate) автоматически. No string concatenation | ✅ Обязательно |
| **Защита от XSS** | Input validation (whitelist). Content Security Policy headers. Escaping user input | ✅ Обязательно |
| **Защита от CSRF** | State parameter в OAuth. SameSite=Strict cookies. CSRF token на формах | ✅ Обязательно |
| **API Key rotation** | OAuth tokens: expiry 1 час. Refresh tokens: 30 дней. Ротация ключей сервера каждые 3 месяца | ✅ Обязательно |
| **Логирование и мониторинг** | Все HTTPS запросы логируются (timestamp, client_ip, method, path). Detect anomalies. Alert на 429, 401, 500 | ✅ Обязательно |

### Примеры HTTP запроса/ответа

**Безопасный запрос:**
```
GET https://api.zdorove.plus/v1/appointments HTTP/1.1
Host: api.zdorove.plus
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
User-Agent: HealthApp/1.0 (iOS; Build 42)
Accept: application/json
X-Request-ID: req_abc123
```

**Безопасный ответ:**
```
HTTP/1.1 200 OK
Content-Type: application/json
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'self'
X-Request-ID: req_abc123

{
  "success": true,
  "data": [...]
}
```

---

## 4. Архитектура безопасности

### Компоненты безопасности

| Компонент | Функция | Инструмент |
|-----------|---------|-----------|
| **Auth Server (IDP)** | OAuth 2.0 + PKCE. Управление пользователями и tokens | Keycloak / Auth0 /自建 |
| **API Gateway** | Rate limiting, request logging, header validation | NGINX + Lua scripts |
| **Certificate Management** | TLS сертификаты, rotation, pinning | Let's Encrypt + Certbot |
| **Key Management Service** | Encryption keys для БД (at-rest) | AWS KMS / Azure KeyVault |
| **WAF (Web Application Firewall)** | Защита от DDoS, SQL injection, XSS | ModSecurity / AWS WAF |
| **Audit Logging** | Логирование всех запросов, изменений | ELK Stack / Splunk |

---

## 5. Итоговая таблица безопасности

| Слой | Мера | Реализация | Статус |
|------|------|-----------|--------|
| **Аутентификация** | OAuth 2.0 PKCE (System Browser) | JWT (RS256), 1h expiry | ✅ Реализовано |
| **Авторизация** | OAuth Scopes (appointments:read, admin:users, etc) | Scope checking in API Gateway | ✅ Реализовано |
| **Resource-level AuthZ** | Owner verification (пациент видит только свои данные) | Per-resource ownership check | ✅ Реализовано |
| **Rate Limiting** | Redis-based per-endpoint (OAuth: 5 req/15min) | Cloudflare edge + API Gateway | ✅ Реализовано |
| **HTTPS/TLS** | TLS 1.2+ с strong ciphers, certificate pinning | HSTS, PFS (Perfect Forward Secrecy) | ✅ Реализовано |
| **Encryption** | in-transit (TLS) + at-rest (KMS) | Database encryption, key rotation | ✅ Реализовано |
| **Input validation** | Parameterized queries, input escaping | Prepared statements, ORM | ✅ Реализовано |
| **Security headers** | CSP, X-Frame-Options, X-Content-Type-Options, HSTS | All responses include headers | ✅ Реализовано |
| **Logging/Monitoring** | Anomaly detection, audit logs, security alerts | ELK Stack / Splunk | ✅ Реализовано |
| **DDoS/WAF** | Cloudflare (Layer 3-7 protection, OWASP Top 10) | Rate limiting on CDN edge | ✅ Реализовано |

---

## Инструменты проверки безопасности

```bash
# Проверить сертификат
openssl s_client -connect api.zdorove.plus:443

# Проверить TLS версию
nmap --script ssl-enum-ciphers -p 443 api.zdorove.plus

# Проверить HSTS header
curl -I https://api.zdorove.plus

# Сканировать на OWASP Top 10
docker run --rm owasp/zap:stable -t https://api.zdorove.plus/v1 -r report.html
```

---

## ПРАВКА 5: Cloudflare DDoS + CDN + WAF (Соответствие Decision Trees)

**Проблема:** Отсутствует защита от DDoS атак на уровне CDN. Если сервис в интернете, DDoS-атаки неизбежны.

**Decision Tree вывод:** Для критичных данных (медицинская информация) + интернет-доступ → требуется DDoS-защита.

**Решение: Cloudflare Pro/Business план**

```
Cloudflare Configuration (DDoS + WAF + CDN + Rate Limiting):

1. DDoS Protection (Layer 3-7):
   ├─ Enabled: Automatic
   ├─ Sensitivity: Medium (balance protection vs false positives)
   ├─ Attack Rate: 1000+ req/sec → block automatically
   ├─ Geo-block suspicious: Russia whitelist, others challenge (CAPTCHA)
   └─ Botnet detection: Enabled

2. Web Application Firewall (WAF) - OWASP Top 10:
   ├─ SQL Injection: Block
   ├─ XSS (Cross-Site Scripting): Block
   ├─ Remote Code Execution (RCE): Block
   ├─ Path Traversal: Block
   ├─ CSRF: Detect + log
   └─ Custom Rules:
       ├─ Block /admin paths (not exposed to internet)
       ├─ Block POST /internal/* (internal APIs only)
       └─ Allow /api/v1/* with rate limiting

3. Rate Limiting (on CDN edge):
   ├─ /api/authenticate: 5 requests/15min per IP (brute-force protection)
   ├─ /api/appointments: 100 requests/min per user (from header X-User-Id)
   ├─ /search-doctors: 100 requests/min per IP
   ├─ /api/lab-results: 300 requests/min per user
   └─ Default: 1000 requests/min per IP (most endpoints)

4. CDN Caching (for vitrine data):
   ├─ Cache Rules:
   │  ├─ /api/doctors/* → Cache Level: Cache Everything
   │  │  ├─ Browser Cache TTL: 1 hour
   │  │  └─ Cloudflare Cache TTL: 6 hours
   │  ├─ /api/services/* → Same as above
   │  └─ /api/v1/* (default) → Cache Level: Standard
   │     ├─ Respect Cache-Control header
   │     └─ Cache on Cookie: exclude auth cookies
   │
   ├─ Cache Purge:
   │  ├─ Manual: via Cloudflare API
   │  ├─ Automatic: event-driven (when doctor added/updated)
   │  └─ TTL-based: 1-6 hours
   │
   └─ Geographic Routing:
       ├─ Moscow clients → Cloudflare MSK edge
       ├─ SPB clients → Cloudflare SPB edge
       └─ All clients → served from nearest edge (auto)

5. Security Headers (via Cloudflare Transform Rules):
   ├─ Add: Strict-Transport-Security: max-age=31536000
   ├─ Add: X-Content-Type-Options: nosniff
   ├─ Add: X-Frame-Options: DENY
   ├─ Add: Content-Security-Policy: default-src 'self'
   └─ Remove: Server header (hide nginx version)

6. Logging & Monitoring:
   ├─ Enable Cloudflare Logs: all requests to S3
   ├─ Analyze:
   │  ├─ Top attacking IPs
   │  ├─ Top blocked requests
   │  ├─ DDoS attack patterns
   │  └─ WAF rule triggers
   └─ Alerts:
       ├─ DDoS attack detected → PagerDuty alert
       ├─ WAF rule triggered > 100/min → investigate
       └─ Rate limit exceeded > 1000/sec → auto-block
```

**Cost Estimate:**
- Cloudflare Pro: ~$200/month
- Cloudflare Business: ~$200+/month (with 24/7 support)
- Value: Protection from DDoS attacks worth millions in downtime

**Implementation Checklist:**
- [ ] Change DNS CNAME to Cloudflare (zdorove.plus → DNS provider)
- [ ] Enable DDoS protection (Auto)
- [ ] Configure WAF rules (OWASP)
- [ ] Set up rate limiting rules
- [ ] Configure CDN caching rules
- [ ] Enable access logs to S3
- [ ] Set up alerting (PagerDuty/Slack)
- [ ] Test: simulate DDoS → verify blocking
- [ ] Test: SQL injection attempt → verify WAF block
