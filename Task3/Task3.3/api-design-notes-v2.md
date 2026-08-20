# Task 3.3: Комментарии к дизайну API

## Подход к пагинации

### Выбранный подход: **Offset-based pagination**

```
GET /appointments?limit=20&offset=0       → стр. 1 (записи 0-19)
GET /appointments?limit=20&offset=20      → стр. 2 (записи 20-39)
GET /appointments?limit=20&offset=40      → стр. 3 (записи 40-59)
```

### Обоснование

| Подход | Плюсы | Минусы | Использование |
|--------|-------|--------|---------------|
| **Offset-based** | • Просто реализовать |• Понимаемо пользователем |• Работает на любой БД |• Легко для мобильного | • Медленно на больших offset (N+1 SELECT) |• Может быть непредсказуемо при изменениях данных | ✅ **Выбран для MVP** |
| **Cursor-based** | • Быстро на любом offset |• Стабильно при изменениях данных |• Лучше для бесконечного скролла | • Сложнее реализовать |• Требует кодирования cursor |• Сложнее для мобильного разработчика | ⚠️ Для больших наборов (> 100k) |

**Почему Offset для MVP:**
- Мобильное приложение может получить макс 42 записи (из примера в ответе 200)
- Offset-based достаточно быстр для такого размера
- Проще для мобильного разработчика (нет нужно парсить cursor)
- На 100 записей на пациента offset-based ответит за < 10ms

**В будущем (если данные вырастут):** переходим на cursor-based с сохранением обратной совместимости.

---

## Подход к версионированию API

### Выбранный подход: **URL-based versioning** (`/api/v1/...`)

```
https://api.zdorove.plus/v1/appointments          ← текущая версия (стабильная)
https://api.zdorove.plus/v2/appointments          ← будущая версия (при breaking changes)
https://staging-api.zdorove.plus/v1/appointments  ← staging окружение
```

### Обоснование

| Подход | Плюсы | Минусы | Выбор |
|--------|-------|--------|-------|
| **URL versioning** | • Явное в URL |• Легко мокировать |• Хорошо кешируется |• Стандарт REST | • Дублирование кода |• Много версий в production | ✅ **Выбран** |
| **Header versioning** | • Нет дублирования URL |• Явное в контракте | • Требует чтения header |• Сложно мокировать |• Проблемы с кешированием | ❌ Не подходит |
| **Accept header** | • Чистый URL | • Не стандартно для REST |• Нестабильное кеширование | ❌ Сложно |
| **Query parameter** | • Гибко | • Не явно в пути | ⚠️ Альтернатива |

**Почему URL-based:**
- ✅ Явно видно в браузере и логах: `/v1/appointments`
- ✅ Легко мокировать: `http://localhost:8080/api/v1/appointments`
- ✅ Хорошо кешируется: CDN кеширует `/v1/` отдельно от `/v2/`
- ✅ Стандарт для публичных API (Google, GitHub, Stripe используют URL versioning)
- ✅ Мобильное приложение может быть на v1, а веб на v2 одновременно

---

## Политика версионирования

### Для Minor версий (v1.1, v1.2, ...):
- Добавление новых опциональных полей в ответе (backward compatible)
- Добавление новых query параметров с default значениями
- Улучшения производительности

**Клиент:** Обновляет сразу, нет breaking changes

### Для Major версий (v2, v3, ...):
- Удаление полей
- Переименование полей
- Изменение структуры ответа
- Удаление endpoint-ов

**Клиент:** Должен явно перейти на новую версию (обновить URL в коде)

---

## Примеры использования в мобильном приложении

### iOS (Swift)

```swift
// Пример: получить предстоящие записи
let url = URL(string: "https://api.zdorove.plus/v1/appointments?status=upcoming&limit=20&offset=0")!
var request = URLRequest(url: url)
request.setValue("Bearer \(accessToken)", forHTTPHeaderField: "Authorization")

URLSession.shared.dataTask(with: request) { data, response, error in
    if let data = data {
        let appointments = try JSONDecoder().decode(
            AppointmentsResponse.self,
            from: data
        )
        print("Записи: \(appointments.data)")
    }
}.resume()
```

### Android (Kotlin + Retrofit)

```kotlin
interface AppointmentsService {
    @GET("v1/appointments")
    suspend fun getAppointments(
        @Query("status") status: String = "upcoming",
        @Query("limit") limit: Int = 20,
        @Query("offset") offset: Int = 0,
        @Header("Authorization") token: String
    ): Response<AppointmentsResponse>
}

// Использование:
val response = appointmentsService.getAppointments(
    status = "upcoming",
    limit = 20,
    offset = 0,
    token = "Bearer $accessToken"
)
```

---

## Инструменты для тестирования API

### Swagger UI (встроен в OpenAPI)

```
https://api.zdorove.plus/docs
```

Автоматически генерируется из `appointments-api.yaml`:
- Интерактивное тестирование запросов
- Документация по параметрам
- Примеры ответов
- Попытка запроса прямо из браузера (требует OAuth token)

### Postman

```
1. Импортировать appointments-api.yaml в Postman
2. Создать Environment с переменной: {{base_url}} = https://api.zdorove.plus/v1
3. Создать OAuth 2.0 Authorization
4. Тестировать разные query параметры:
   - GET {{base_url}}/appointments?status=upcoming&limit=10
   - GET {{base_url}}/appointments?limit=100&offset=20
```

---

## Обратная совместимость (Versioning strategy)

### Если нужно добавить новое поле:

**v1 ответ (текущий):**
```json
{
  "success": true,
  "data": [
    {
      "id": "appt_123",
      "doctor_name": "Иван Петров",
      "appointment_date": "2024-02-15T14:30:00Z"
    }
  ]
}
```

**v1 ответ (после добавления поля):**
```json
{
  "success": true,
  "data": [
    {
      "id": "appt_123",
      "doctor_name": "Иван Петров",
      "appointment_date": "2024-02-15T14:30:00Z",
      "doctor_phone": "+7-999-123-45-67"  ← новое поле
    }
  ]
}
```

✅ **Это OK!** Мобильное приложение (v1.0) просто проигнорирует новое поле `doctor_phone`.

### Если нужно удалить поле:

❌ **Нельзя в v1!** Создаём v2:

```yaml
# v2 ответ (удалено поле doctor_phone)
openapi: 3.1.0
servers:
  - url: https://api.zdorove.plus/v2
```

Старое мобильное приложение (v1.0) продолжит работать с `/v1/appointments`.
Новое приложение (v2.0) обновляет URL на `/v2/appointments`.

---

## Гарантия доставки событий (Event Delivery)

### Подход: Transactional Outbox/Inbox Pattern

**Проблема:** Между коммитом `appointment` в БД и публикацией события в RabbitMQ может произойти сбой → событие потеряется.

**Решение:** Двухфазный коммит (TWO-PHASE COMMIT)

```
Процесс бронирования:
  
  BEGIN TRANSACTION
    1. INSERT appointment (id, doctor_id, patient_id, date_time)
    2. INSERT outbox_events (event_id, event_type, payload, published=false)
  COMMIT (или ROLLBACK если ошибка)
  
  → API возвращает 200 OK
  
  Background Outbox Worker:
    1. SELECT * FROM outbox_events WHERE published = false
    2. Публикует в RabbitMQ (AMQP)
    3. UPDATE outbox_events SET published = true
    4. Retry с exponential backoff при ошибке
```

**Гарантии:**
- ✅ **At-least-once delivery** — событие гарантированно доставлено
- ✅ **Zero event loss** — даже если app упадёт, событие будет опубликовано позже
- ✅ **Idempotency** — Inbox pattern для обработки дублей (для LIS System)

**Детали:** см. [outbox-inbox-pattern.md](outbox-inbox-pattern.md)

---

## Резюме дизайна API

| Аспект | Решение | Риск/Обоснование |
|--------|---------|-----------------|
| **Пагинация** | Offset-based (limit, offset) | Подходит для MVP, легко расширить на cursor-based |
| **Версионирование** | URL-based (/v1/, /v2/) | Явно, стандартно, кешируется хорошо |
| **Аутентификация** | OAuth 2.0 Bearer token | Стандарт, безопасно, поддерживается всеми SDK |
| **Event Delivery** | Transactional Outbox/Inbox | At-least-once, zero loss, idempotent |
| **Ошибки** | JSON с error.code и error.message | Структурировано, легко обработать на клиенте |
| **Формат дат** | ISO 8601 (2024-02-15T14:30:00Z) | Стандарт, не зависит от временной зоны |
| **Статус коды** | 200, 401, 500 | Минимум для MVP, легко расширить |

