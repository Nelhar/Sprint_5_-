# Task 3.2: Распределенные транзакции через SAGA (Orchestration)

## Обзор

**SAGA pattern** — это распределенная транзакция, которая разбивается на несколько локальных транзакций, связанных через Message Bus. Каждая локальная транзакция обновляет БД и публикует событие. Если что-то пошло не так, запускаются компенсирующие транзакции (compensating transactions) в обратном порядке.

**Выбран подход:** Orchestration SAGA (не Choreography), где Orchestrator координирует шаги и rollback'и.

---

## Сценарий: Запись к врачу с оплатой

### Шаг-за-шагом с компенсирующими действиями

| Шаг | Действие | Транзакция (SOT) | Идемпотентность | Компенсирующее действие |
|---|---|---|---|---|
| **0** | **Инициация SAGA** | Orchestrator создает sagaId (UUID) | sagaId = unique identifier | N/A |
| **1** | **Зарезервировать слот** | Schedule Service: INSERT appointment (RESERVED) | Idempotency key: sagaId + "_slot_reservation" | cancel_reservation (UPDATE status=CANCELLED) |
| **2** | **Проверить полис** | Anti-corruption Layer: SELECT FROM 1С + кеш | Idempotency key: sagaId + "_policy_check" (read-only) | N/A (read-only) |
| **3** | **Обработать платеж** | Payment Gateway: POST /charges (CAPTURE money) | Idempotency key: sagaId + "_payment" (deduplicate) | refund_charge (вернуть деньги) |
| **4** | **Финализировать запись** | Schedule Service: UPDATE appointment (CONFIRMED) | Идемпотентна (уже зарезервирована) | cancel_reservation (откатить на шаг 1) |
| **5** | **Публикация события** | Message Bus: PUBLISH "appointment_created" | Event deduplication по event_id | Event уже опубликовано — это OK (at-least-once) |

---

## Успешный сценарий (Timeline)

```
T+0s:    Client: POST /appointments {doctor_id, date, payment}
T+0.1s:  Orchestrator: create sagaId = "appt_12345_saga"

T+0.2s:  [TRANSACTION 1 - Idempotency: sagaId + "_slot_reservation"]
         Schedule Service: reserve_slot(doctor_id=1, slot_id=456)
         → INSERT appointment: status=RESERVED, slot_id=456
         → publish "slot_reserved"

T+0.5s:  [TRANSACTION 2 - Idempotency: sagaId + "_policy_check" (read-only)]
         Anti-corruption Layer: check_policy(patient_id=789)
         → SELECT from local_policies OR 1С (with circuit breaker)
         → status=VALID, coverage=80%
         → publish "policy_verified"

T+1.0s:  [TRANSACTION 3 - Idempotency: sagaId + "_payment"]
         Payment Gateway: process_charge(amount=500, idempotent_key=sagaId+"_payment")
         → status=CAPTURED, charge_id=789
         → publish "payment_captured"

T+1.5s:  [TRANSACTION 4]
         Schedule Service: finalize_appointment(appointment_id=123, status=CONFIRMED)
         → UPDATE appointment: status=CONFIRMED
         → publish "appointment_confirmed"

T+2.0s:  [TRANSACTION 5]
         Message Bus: publish "appointment_created" 
         → deduplication_key = sagaId

T+2.5s:  Notification Service (async): send SMS
T+3.0s:  Client: 200 OK {appointment_id=123, status=CONFIRMED}
```

---

## Failure Scenarios с Compensating Transactions

### Сценарий 1: Ошибка при проверке полиса (шаг 2)

```
T+0.5s:  [TRANSACTION 2] Anti-corruption Layer: check_policy(patient_id=789)
         → Circuit Breaker OPEN: 1С недоступна (error_rate > 80%)
         → Нет локального кеша
         → status=FAILED
         → publish "policy_check_failed"

         ⚠️  ROLLBACK ЗАПУСКАЕТСЯ (compensating transactions в обратном порядке):

T+0.6s:  [COMPENSATION 1] Schedule Service: cancel_reservation(
           idempotency_key: sagaId + "_cancel_slot")
         → UPDATE appointment: status=CANCELLED
         → release slot_id=456 for other patients
         → publish "slot_cancelled"

T+1.0s:  Client: 400 Bad Request 
         {error: "Policy check failed. Appointment cancelled and slot released."}
```

**Компенсирующие действия:**
- Слот отпущен (доступен для других пациентов)
- Денег не снято (платеж не был обработан)

---

### Сценарий 2: Ошибка при обработке платежа — Timeout (шаг 3)

```
T+1.0s:  [TRANSACTION 3] Payment Gateway: process_charge(
           amount=500, 
           idempotent_key: sagaId + "_payment")
         → Timeout! (платежный шлюз не ответил за 5 сек)
         
         Retry attempt 2 с ТЕМ ЖЕ idempotent_key:

T+1.5s:  Payment Gateway: видит дубликат по ключу
         → проверяет: платеж уже был обработан?
         → ДА! charge_id=789, status=CAPTURED
         → возвращает статус первого платежа: CAPTURED ✓

T+1.6s:  [TRANSACTION 4] Schedule Service: finalize_appointment(...)
         → status=CONFIRMED

         SUCCESS! (идемпотентность спасла ситуацию)
         Деньги сняты ровно ОДИН раз ✅
```

**Ключ:** Одинаковый idempotent_key гарантирует, что платежный шлюз распознает дубликат.

---

### Сценарий 3: Ошибка при обработке платежа — Declined (шаг 3)

```
T+1.0s:  [TRANSACTION 3] Payment Gateway: process_charge(
           amount=500,
           idempotent_key: sagaId + "_payment")
         → Insufficient funds (genuinely declined)
         → status=DECLINED
         → NO money captured
         → publish "payment_declined"

         ⚠️  ROLLBACK ЗАПУСКАЕТСЯ:

T+1.2s:  [COMPENSATION 1] Schedule Service: cancel_reservation(
           idempotency_key: sagaId + "_cancel_slot")
         → UPDATE appointment: status=CANCELLED
         → publish "slot_cancelled"

T+1.6s:  Client: 402 Payment Required
         {error: "Payment declined. Appointment cancelled."}
```

**Компенсирующие действия:**
- Слот отпущен (так как платеж не прошел)
- Никакие деньги не возвращаются (они не были захвачены)

---

### Сценарий 4: Успешный платеж, но ошибка финализации (шаг 4)

```
T+1.5s:  [TRANSACTION 3] Payment Gateway: process_charge(...)
         → status=CAPTURED ✓ (деньги захвачены!)
         → charge_id=789

T+2.0s:  [TRANSACTION 4] Schedule Service: finalize_appointment(appointment_id=123)
         → Database connection pool exhausted
         → ERROR: cannot update appointment
         → publish "finalize_failed"

         ⚠️  ROLLBACK ЗАПУСКАЕТСЯ (критично! деньги были захвачены):

T+2.2s:  [COMPENSATION 2] Payment Gateway: refund_charge(
           idempotency_key: sagaId + "_refund",
           original_charge_id: 789,
           amount: 500)
         → Refund successful, status=REFUNDED
         → деньги вернулись пациенту (1-3 рабочих дня)
         → publish "payment_refunded"

T+2.6s:  [COMPENSATION 1] Schedule Service: cancel_reservation(
           idempotency_key: sagaId + "_cancel_slot")
         → UPDATE appointment: status=CANCELLED
         → publish "slot_cancelled"

T+3.0s:  Client: 500 Internal Server Error
         {error: "Appointment confirmation failed. Payment refunded to your card."}
```

**Компенсирующие действия в обратном порядке:**
1. Refund платежа (деньги вернулись на карту)
2. Отмена зарезервированного слота

**ВАЖНО:** Рефунд должен быть отправлен на ту же карту (обычно 1-3 рабочих дня).

---

## Идемпотентность для критичных операций

### 1. POST /appointments (Запись к врачу)

```
Header:
  Idempotency-Key: "appt_12345_saga_uuid"

Логика:
  1. Проверить: есть ли запись с этим ключом в schedule_service.idempotency_log?
  2. Если да → вернуть результат из логов (не выполнять SAGA повторно)
  3. Если нет → выполнить SAGA, сохранить результат

Database (schedule_service):
  idempotency_log {
    idempotency_key: "appt_12345_saga_uuid",
    method: "POST",
    endpoint: "/appointments",
    saga_result: {appointment_id: 123, status: CONFIRMED},
    created_at: 2024-02-15 14:30:00,
    TTL: 24 hours
  }

Пример duplicate request:
  Request 1:  POST /appointments {doctor_id=1, date, payment}
              Idempotency-Key: "saga_123"
  Response 1: 200 OK {appointment_id=456}

  [Network timeout... клиент думает, что ошибка]

  Request 2:  POST /appointments {doctor_id=1, date, payment}
              Idempotency-Key: "saga_123"  ← SAME key
  Response 2: 200 OK {appointment_id=456}  ← SAME result (не создана вторая запись!)
```

---

### 2. POST /authenticate (Аутентификация)

```
Header:
  Idempotency-Key: "auth_session_uuid"

Логика:
  1. Проверить: есть ли сеанс с этим ключом?
  2. Если да → вернуть существующий access_token
  3. Если нет → создать новый сеанс

Database (auth_service):
  auth_sessions {
    session_id: UUID,
    user_id: "patient_123",
    access_token: "eyJhbGc...",
    refresh_token: "eyJhbGc...",
    idempotency_key: "auth_session_uuid",
    created_at: 2024-02-15 14:30:00,
    expires_at: 2024-02-15 15:30:00  ← 1 час
  }

Пример:
  Request 1:  POST /authenticate {email, password}
              Idempotency-Key: "auth_abc123"
  Response 1: 200 OK {access_token, refresh_token}
  [Сеанс создан]

  Request 2 (retry): POST /authenticate {email, password}
                     Idempotency-Key: "auth_abc123"
  Response 2: 200 OK {access_token, refresh_token}  ← SAME (не создан новый!)
```

---

### 3. GET /lab-results (Получение результатов)

```
Read-only операция, но идемпотентность важна для tracking и избежания перегрузки LIS:

Header:
  Idempotency-Key: "lab_results_request_xyz"

Логика:
  1. Сохранить idempotency_key для каждого GET запроса
  2. Если retry с SAME key → вернуть cached result (не запрашивать LIS)
  3. Audit log для tracking

Database (crm_service):
  audit_log {
    idempotency_key: "lab_results_request_xyz",
    method: "GET",
    endpoint: "/lab-results",
    patient_id: "patient_123",
    response: {...lab results...},
    timestamp: 2024-02-15 14:30:00,
    TTL: 24 hours
  }

Пример:
  Request 1:  GET /lab-results?patient_id=123
              Idempotency-Key: "lab_req_xyz"
  Response 1: 200 OK {results: [...]}

  Request 2 (retry): GET /lab-results?patient_id=123
                     Idempotency-Key: "lab_req_xyz"
  Response 2: 200 OK {results: [...]}  ← SAME cached (не переполняет LIS adapter)
```

---

## 2. Обоснование выбора типа SAGA

### Выбранный тип: **Orchestration SAGA** (Orchestrator-based)

**Почему Orchestration SAGA, а не Choreography?**

| Критерий | Choreography SAGA | Orchestration SAGA | Выбор |
|----------|-------------------|-------------------|-------|
| **Явный порядок шагов** | Неявный (через события) | Явный (координатор) | Orchestration ✅ |
| **Контроль над потоком** | Слабый (каждый компонент знает следующего) | Сильный (координатор управляет) | Orchestration ✅ |
| **Количество компонентов** | OK для 3-4 компонентов | OK для > 4 компонентов | Orchestration ✅ |
| **Тестируемость** | Сложнее (нужно мокировать события) | Проще (тестируем Orchestrator) | Orchestration ✅ |
| **Отладка при ошибке** | Сложно (нужно прослеживать цепочку событий) | Проще (видна вся цепочка в Orchestrator) | Orchestration ✅ |
| **Масштабируемость** | Хорошо (slackly coupled) | Хорошо (централизованное управление) | Оба ✓ |

**Обоснование в контексте сценария:**

Сценарий "Запись + Оплата + Резервирование" имеет:
1. **Явный порядок:** Сначала резервирование слота, потом проверка полиса, потом платеж, потом резервирование в LIS
2. **Критичные зависимости:** Платеж не может произойти, если слот не зарезервирован; LIS-резервирование зависит от успеха платежа
3. **Компенсирующие транзакции:** При ошибке платежа нужно откатить резервирование; при ошибке LIS нужно вернуть деньги
4. **Высокие требования к консистентности:** Деньги и слот должны быть синхронизированы

**Orchestration SAGA позволяет:**
- ✅ Контролировать порядок шагов
- ✅ Явно определять компенсирующие транзакции
- ✅ Быстро откатывать при ошибке
- ✅ Отслеживать статус всего процесса из одного места
- ✅ Легко тестировать и отлаживать

**Альтернатива (Choreography) была бы хороша, если бы:**
- Было много независимых компонентов (> 5)
- Не было явного порядка выполнения
- Не было критичных компенсирующих транзакций

**Вывод:** Orchestration SAGA — идеальный выбор для этого сценария.

---

## 3. Компенсирующие транзакции

| # | Шаг сценария | Компенсирующее действие | Риск, который устраняется | Когда выполняется |
|---|---|---|---|---|
| **1** | **Резервирование слота в Schedule** `reserve_slot()` | **Отмена резервирования** `cancel_slot_reservation(res_id)` | • Пациент видит, что слот занят, но платеж не прошел<br>• Врач видит запись, которая не оплачена<br>• Слот "зависает" на долго<br>**КРИТИЧНЫЙ: потеря доверия пациента** | При ошибке платежа (шаг 3) или при ошибке LIS (шаг 4) |
| **3** | **Обработка платежа** `charge_patient(amount, idempotent_key)` | **Возврат платежа (Refund)** `refund_payment(txn_id)` | • Деньги списаны, но слот не зарезервирован<br>• Деньги списаны, но LIS-резервирование не прошло<br>• Пациент потерял деньги за услугу, которую не получит<br>**КРИТИЧНЫЙ: финансовые потери** | При ошибке LIS-резервирования (шаг 4) или при ошибке на шаге 1 (retry) |
| **4** | **Резервирование слота в LIS** `reserve_lab_slot()` | **Отмена резервирования в LIS** `cancel_lab_reservation(lab_res_id)` | • Пациент получил подтверждение, но LIS не зарезервировал время<br>• Пациент приходит в лабораторию, а слот не занят для него<br>• Хаос в расписании лабораторий<br>**КРИТИЧНЫЙ: невозможность выполнить услугу** | Если LIS недоступен (timeout > 2s) или API возвращает ошибку |
| **2** | **Проверка полиса** `verify_policy()` | **Нет компенсации** (read-only операция) | • Это только чтение данных, мы не меняем состояние<br>• Если полис невалиден → отклоняем на этом шаге (до резервирования) | N/A (не требуется) |

**Таблица компенсирующих транзакций:**

```
Шаг 1: Reserve Slot
  ├─ Success → Шаг 2
  ├─ Failure → [COMPENSATION NEEDED] Cancel Slot Reservation

Шаг 2: Verify Policy
  ├─ Success → Шаг 3
  ├─ Invalid Policy → [COMPENSATION] Cancel Slot Reservation (step 1)
  └─ Timeout → [COMPENSATION] Cancel Slot Reservation (step 1)

Шаг 3: Process Payment
  ├─ Success → Шаг 4
  ├─ Failure → [COMPENSATION] Cancel Slot Reservation (step 1)
  └─ Timeout → [COMPENSATION] Cancel Slot Reservation (step 1)

Шаг 4: Reserve Lab Slot
  ├─ Success → SAGA COMPLETE ✓
  ├─ Failure → [COMPENSATION] 
  │   ├─ Refund Payment (step 3)
  │   └─ Cancel Slot Reservation (step 1)
  └─ Timeout → [COMPENSATION]
      ├─ Refund Payment (step 3)
      └─ Cancel Slot Reservation (step 1)
```

**Критичный момент:** Порядок компенсаций важен!
- Сначала откатываем платеж (возвращаем деньги)
- Потом откатываем слот (освобождаем время врача)
- Иначе врач останется с "зарезервированным" временем, а пациент потеряет деньги

---

## 4. Механизм обеспечения идемпотентности

### Проблема

Если на любом шаге SAGA произойдет сбой (например, сеть упадет после успешного платежа, но до публикации события), то при рестарте SAGA может:
- **Дважды зарезервировать слот** (두 запи ски на врача)
- **Дважды списать деньги** (два платежа)
- **Дважды зарезервировать лабораторию** (два слота)

### Решение: Idempotent Keys на каждом шаге

#### 1. **Idempotent Key для резервирования слота**

```java
// На входе в SAGA:
String sagaId = UUID.randomUUID().toString(); // appt_123

// Шаг 1: Reserve Slot
String slotReservationKey = sagaId + "_slot_reservation";
ScheduleService.reserveSlot(
  doctor_id, slot_id,
  idempotent_key: slotReservationKey  // <- критично!
)

// Механизм в ScheduleService:
class ScheduleService {
  Map<String, ReservationId> idempotentLog = new ConcurrentHashMap();
  
  String reserveSlot(String doctorId, String slotId, String idempotentKey) {
    // 1. Проверяем: видели ли этот ключ раньше?
    if (idempotentLog.containsKey(idempotentKey)) {
      return idempotentLog.get(idempotentKey); // <- return same result
    }
    
    // 2. Выполняем резервирование
    String reservationId = UUID.randomUUID().toString();
    slotReservationTable.insert({
      reservation_id: reservationId,
      doctor_id: doctorId,
      slot_id: slotId,
      idempotent_key: idempotentKey,  // <- для отката
      status: "RESERVED"
    });
    
    // 3. Логируем
    idempotentLog.put(idempotentKey, reservationId);
    
    return reservationId;
  }
}
```

**Гарантия:** Даже если сеть упадет и мы вызовем `reserveSlot` 10 раз с одним `idempotentKey`, слот будет зарезервирован только один раз.

#### 2. **Idempotent Key для платежа**

```java
// Шаг 3: Process Payment
String paymentIdempotentKey = sagaId + "_payment";
PaymentResult paymentResult = PaymentService.charge(
  patient_id, amount,
  idempotent_key: paymentIdempotentKey  // <- обязательно!
)

// Механизм в PaymentService:
class PaymentService {
  PaymentResult charge(String patientId, BigDecimal amount, String idempotentKey) {
    // 1. Проверяем: видели ли этот ключ раньше?
    Payment existingPayment = paymentTable.findBy(idempotent_key: idempotentKey);
    if (existingPayment != null) {
      return existingPayment; // <- return same result, no double charge!
    }
    
    // 2. Вызываем платежный шлюз
    String transactionId = paymentGateway.charge(patientId, amount);
    
    // 3. Логируем платеж
    paymentTable.insert({
      transaction_id: transactionId,
      patient_id: patientId,
      amount: amount,
      idempotent_key: idempotentKey,  // <- для откатки
      status: "CAPTURED",
      created_at: now()
    });
    
    return new PaymentResult(transactionId, "CAPTURED");
  }
}
```

**Гарантия:** Даже при 5 retry платежа, деньги будут списаны только один раз.

#### 3. **Idempotent Key для резервирования в LIS**

```java
// Шаг 4: Reserve Lab Slot
String labReservationKey = sagaId + "_lab_reservation";
LabReservation labRes = LISService.reserveSlot(
  patient_id, test_type, date,
  idempotent_key: labReservationKey
)

// Механизм в LIS (через adapter):
class LISAdapter {
  String reserveLab(String patientId, String testType, String date, 
                    String idempotentKey) {
    // 1. Проверяем: видели ли этот ключ раньше?
    if (lisReservationLog.contains(idempotentKey)) {
      return lisReservationLog.get(idempotentKey);
    }
    
    // 2. Резервируем в LIS
    String labReservationId = UUID.randomUUID().toString();
    lisTable.insert({
      lab_reservation_id: labReservationId,
      patient_id: patientId,
      test_type: testType,
      date: date,
      adapter_idempotent_key: idempotentKey,  // <- наш идентификатор
      lis_status: "RESERVED"
    });
    
    // 3. Логируем
    lisReservationLog.put(idempotentKey, labReservationId);
    
    return labReservationId;
  }
}
```

### Хранение Idempotent Keys

```sql
-- Таблица для хранения выполненных операций
CREATE TABLE idempotent_operations (
  idempotent_key VARCHAR(255) PRIMARY KEY,
  saga_id VARCHAR(255),
  operation_type ENUM('reserve_slot', 'verify_policy', 'charge_payment', 'reserve_lab'),
  result TEXT,  -- JSON результат операции
  executed_at TIMESTAMP,
  expires_at TIMESTAMP  -- TTL: удаляем через 24 часа
);

-- Запросы:
-- INSERT: При выполнении операции
INSERT INTO idempotent_operations 
  (idempotent_key, saga_id, operation_type, result, executed_at, expires_at)
VALUES ('appt_123_payment', 'appt_123', 'charge_payment', '{"txn_id":"txn_001"}', now(), now() + INTERVAL 24 HOUR);

-- SELECT: При retry операции
SELECT result FROM idempotent_operations 
WHERE idempotent_key = 'appt_123_payment';
```

### Результат: гарантия идемпотентности

```
SAGA запускается: sagaId = "appt_123"

Попытка 1:
  ✓ Reserve Slot (key: appt_123_slot_reservation) → res_001
  ✓ Verify Policy → valid
  ✓ Charge Payment (key: appt_123_payment) → txn_001
  ✗ Reserve Lab Slot → TIMEOUT (сеть упала)

SAGA перезапускается с тем же sagaId:

Попытка 2:
  ✓ Reserve Slot (key: appt_123_slot_reservation) → res_001 (same!)
  ✓ Verify Policy → valid
  ✓ Charge Payment (key: appt_123_payment) → txn_001 (same, no double charge!)
  ✓ Reserve Lab Slot (key: appt_123_lab_reservation) → lab_001

РЕЗУЛЬТАТ: Один слот, один платеж, один лабораторный слот ✅
```

---

## Итоговая архитектура SAGA для запись + платеж + резервирование

```
┌─────────────────────────────────────────────────────┐
│  Appointment Orchestrator (SAGA Orchestrator)       │
│                                                     │
│  SAGA State Machine:                                │
│  ─────────────────────────────────────────────────  │
│  START                                              │
│    ↓                                                │
│  1️⃣  reserveSlot(idempotent_key)                    │
│    ├─ Success → 2️⃣                                  │
│    └─ Failure → COMPENSATE & ABORT                  │
│    ↓                                                │
│  2️⃣  verifyPolicy()                                 │
│    ├─ Success → 3️⃣                                  │
│    └─ Failure → COMPENSATE(1) & ABORT              │
│    ↓                                                │
│  3️⃣  chargePayment(idempotent_key)                  │
│    ├─ Success → 4️⃣                                  │
│    └─ Failure → COMPENSATE(1) & ABORT              │
│    ↓                                                │
│  4️⃣  reserveLab(idempotent_key)                     │
│    ├─ Success → PUBLISH EVENT & END                │
│    └─ Failure → COMPENSATE(3,1) & ABORT            │
│                                                     │
│  Compensation Logic:                                │
│  ─────────────────────────────────────────────────  │
│  COMPENSATE(1): cancelSlotReservation()             │
│  COMPENSATE(3): refundPayment()                     │
│  COMPENSATE(3,1): refundPayment() + cancelSlot()   │
│                                                     │
│  State Persistence:                                 │
│  ─────────────────────────────────────────────────  │
│  • SAGA State DB: текущий шаг + idempotent keys    │
│  • Idempotent Log: результаты каждой операции      │
│  • Compensation Log: выполненные откаты             │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## SAGA State Machine (простой вариант)

```
[START] sagaId = "appt_12345_saga"
  ↓
[STEP 1: RESERVE_SLOT] (idempotency: sagaId + "_slot_reservation")
  SUCCESS → STEP 2
  FAIL → ABORT (no compensation needed)
  ↓
[STEP 2: CHECK_POLICY] (idempotency: sagaId + "_policy_check")
  SUCCESS → STEP 3
  FAIL → COMPENSATION(1): cancel_slot_reservation() → ABORT
  ↓
[STEP 3: PROCESS_PAYMENT] (idempotency: sagaId + "_payment")
  SUCCESS → STEP 4
  TIMEOUT → RETRY with same key → Payment Gateway deduplicates
  DECLINED → COMPENSATION(1) → ABORT
  ↓
[STEP 4: FINALIZE_APPOINTMENT]
  SUCCESS → STEP 5
  FAIL → COMPENSATION(3: refund, 1: cancel_slot) → ABORT
  ↓
[STEP 5: PUBLISH_EVENT]
  SUCCESS → COMPLETE ✅
  FAIL → At-least-once retry (automatic)
```

---

## Таблица компенсирующих транзакций

| Шаг | Основное действие | Компенсирующее действие | Идемпотентность компенсации | Запускается при |
|---|---|---|---|---|
| **1** | Reserve slot | Cancel slot reservation | sagaId + "_cancel_slot" | Fail на шаге 2, 3, 4 |
| **2** | Check policy (read-only) | N/A | N/A | N/A |
| **3** | Process payment | Refund payment | sagaId + "_refund" | Fail на шаге 4 ONLY |
| **4** | Finalize appointment | N/A (already done) | N/A | N/A |

---

## Мониторинг SAGA

| Метрика | Целевое значение | Alert threshold |
|---------|---|---|
| **SAGA success rate** | >99.5% | <99.0% |
| **Rollback rate** | <0.5% | >1.0% |
| **Avg SAGA duration** | <2 сек | >5 сек |
| **Idempotency cache hits** | >95% | <90% |
| **Message queue depth** | <100 | >500 |
| **Compensation success** | >99% | <98% |
| **Payment timeout recovery** | 100% | <95% |

