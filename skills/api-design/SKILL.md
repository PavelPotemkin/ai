# API Design

Скилл для проектирования REST API. Конвенции для URL, статусов, ошибок, пагинации, фильтрации, версионирования.

## Когда использовать

- Проектирование новых эндпоинтов
- Ревью API-контрактов
- Добавление пагинации/фильтров/сортировки
- Стандартизация формата ошибок
- Стратегия версионирования
- Rate limiting

## URL

### Правила

- Ресурсы — существительные во множественном числе, lowercase, kebab-case
- Без глаголов в URL (`getUsers` — плохо)
- Вложенность через `/` для отношений владения
- Экшены вне CRUD — глагол в конце пути, только когда реально не укладывается в CRUD

```
GOOD
GET    /api/v1/users
GET    /api/v1/users/:id
POST   /api/v1/users
PATCH  /api/v1/users/:id
DELETE /api/v1/users/:id
GET    /api/v1/users/:id/orders
POST   /api/v1/orders/:id/cancel
POST   /api/v1/auth/login

BAD
/api/v1/getUsers          # глагол в URL
/api/v1/user              # единственное число
/api/v1/team_members      # snake_case
/api/v1/users/123/getOrders
```

## HTTP методы

| Метод | Идемпотентный | Безопасный | Для чего |
|-------|---------------|------------|----------|
| GET | ✓ | ✓ | Чтение |
| POST | ✗ | ✗ | Создание, экшены |
| PUT | ✓ | ✗ | Полная замена |
| PATCH | ✗ | ✗ | Частичное обновление |
| DELETE | ✓ | ✗ | Удаление |

## Status codes

### Справочник

```
# Success
200 OK                    GET, PATCH с ответом
201 Created               POST создал (добавить Location)
204 No Content            DELETE, PUT без тела ответа

# Client errors
400 Bad Request           невалидный JSON, malformed запрос
401 Unauthorized          нет auth или невалидный токен
403 Forbidden             auth есть, прав нет
404 Not Found             ресурс не существует
409 Conflict              дубликат, конфликт состояния
422 Unprocessable Entity  валидный JSON, но семантически невалидные данные
429 Too Many Requests     rate limit (+ Retry-After)

# Server errors
500 Internal Server Error внутренняя ошибка (не раскрывать детали)
502 Bad Gateway           upstream сервис упал
503 Service Unavailable   временная перегрузка (+ Retry-After)
```

### Антипаттерны

```
# BAD — 200 на всё, статус в теле
HTTP/1.1 200 OK
{ "status": 404, "success": false, "error": "Not found" }

# GOOD — HTTP статус семантически
HTTP/1.1 404 Not Found
{ "error": { "code": "not_found", "message": "User not found" } }

# BAD — 500 для валидации
# GOOD — 422 с details по полям

# BAD — 200 для созданного ресурса
# GOOD
HTTP/1.1 201 Created
Location: /api/v1/users/abc-123
```

## Формат ответа

### Success

```json
{
  "data": {
    "id": "abc-123",
    "email": "alice@example.com",
    "name": "Alice",
    "createdAt": "2025-01-15T10:30:00Z"
  }
}
```

### Коллекция с пагинацией

```json
{
  "data": [
    { "id": "abc-123", "name": "Alice" },
    { "id": "def-456", "name": "Bob" }
  ],
  "meta": {
    "total": 142,
    "page": 1,
    "perPage": 20,
    "totalPages": 8
  }
}
```

### Error

```json
{
  "error": {
    "code": "validation_error",
    "message": "Request validation failed",
    "details": [
      { "field": "email", "code": "invalid_format", "message": "Must be a valid email" },
      { "field": "age", "code": "out_of_range", "message": "Must be between 0 and 150" }
    ]
  }
}
```

### Правила формата

- Один envelope для всех ответов — или с `data`, или плоский, но не смешивать
- Ошибки всегда в поле `error`, никогда как часть `data`
- Ошибки валидации — массив `details` с `field`/`code`/`message` по каждому полю
- `code` — машиночитаемый snake_case идентификатор (`not_found`, `rate_limit_exceeded`)
- `message` — человекочитаемый текст, не раскрывающий внутренности (без SQL, стеков)
- Decimal — строкой (`"12.50"`), не числом — чтобы не терять точность
- Timestamps — явно указать формат (ISO 8601 / Unix ms)

## Пагинация

### Offset-based — для админок

```
GET /api/v1/users?page=2&perPage=20
```

**Плюсы:** просто, можно прыгнуть на страницу N
**Минусы:** медленно на больших offset, нестабильно при конкурентных вставках

### Cursor-based — для фидов

```
GET /api/v1/users?cursor=eyJpZCI6MTIzfQ&limit=20
```

```json
{
  "data": [...],
  "meta": {
    "hasNext": true,
    "nextCursor": "eyJpZCI6MTQzfQ"
  }
}
```

**Плюсы:** константная производительность, стабильно при вставках
**Минусы:** нельзя прыгнуть на произвольную страницу

### Что когда использовать

| Кейс | Тип |
|------|-----|
| Админки, <10K записей | Offset |
| Бесконечный скролл, фиды | Cursor |
| Публичные API | Cursor по умолчанию |
| Поиск | Offset (юзер ждёт номера страниц) |

## Фильтрация / сортировка / поиск

### Фильтры

```
# Равенство
GET /api/v1/orders?status=active&customerId=abc-123

# Операторы (bracket notation)
GET /api/v1/products?price[gte]=10&price[lte]=100
GET /api/v1/orders?createdAt[after]=2025-01-01

# Несколько значений (через запятую)
GET /api/v1/products?category=electronics,clothing

# Вложенные поля (dot notation)
GET /api/v1/orders?customer.country=US
```

### Сортировка

```
# Одно поле, префикс - для desc
GET /api/v1/products?sort=-createdAt

# Несколько полей
GET /api/v1/products?sort=-featured,price,-createdAt
```

### Поиск

```
GET /api/v1/products?q=wireless+headphones
```

### Sparse fieldsets

```
# Вернуть только указанные поля
GET /api/v1/users?fields=id,name,email
```

## Auth

```
# Bearer token (пользователи)
Authorization: Bearer eyJhbGciOi...

# API key (сервер-сервер)
X-API-Key: sk_live_abc123
```

### Уровни проверки

1. **Authentication** — токен валидный? → 401 если нет
2. **Authorization** — есть ли доступ к ресурсу? → 403 если нет
3. **Resource ownership** — это ресурс юзера? → 403 если чужой
4. **Role-based** — у роли есть право? → 403 если нет

Порядок проверок: 401 → 404 (существует ли) → 403 (доступ).

Важно: на несуществующий чужой ресурс возвращать 404, а не 403 — чтобы не раскрывать существование.

## Rate limiting

### Headers

```
HTTP/1.1 200 OK
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1640000000

# При превышении
HTTP/1.1 429 Too Many Requests
Retry-After: 60
{
  "error": {
    "code": "rate_limit_exceeded",
    "message": "Rate limit exceeded. Try again in 60 seconds."
  }
}
```

### Тарифы

| Уровень | Лимит | Окно | Кейс |
|---------|-------|------|------|
| Anonymous | 30/min | По IP | Публичные эндпоинты |
| Authenticated | 100/min | По user | Обычный API |
| Premium | 1000/min | По API key | Платные тарифы |
| Internal | 10000/min | По сервису | Service-to-service |

## Версионирование

### URL path (рекомендую)

```
/api/v1/users
/api/v2/users
```

Плюсы: явно, легко маршрутизировать, кэшируется.

### Стратегия

1. Начинать с `/api/v1/` — не версионировать пока не нужно
2. Максимум 2 активные версии (текущая + предыдущая)
3. Deprecation: анонс → `Sunset: <date>` header → 410 Gone после даты
4. **Не-breaking** (без новой версии):
   - Новые поля в ответе
   - Новые опциональные query-параметры
   - Новые эндпоинты
5. **Breaking** (новая версия):
   - Удаление/переименование полей
   - Изменение типа поля
   - Изменение URL-структуры
   - Смена метода auth

## Примеры (Fastify + Zod)

### Создание ресурса

```typescript
const createUserBody = z.object({
  email: z.string().email(),
  name: z.string().min(1).max(100),
})

app.post('/users', async (request, reply) => {
  const body = createUserBody.safeParse(request.body)

  if (!body.success) {
    return reply.status(422).send({
      error: {
        code: 'validation_error',
        message: 'Request validation failed',
        details: body.error.issues.map(i => ({
          field: i.path.join('.'),
          code: i.code,
          message: i.message,
        })),
      },
    })
  }

  const user = await userService.create(body.data)

  return reply
    .status(201)
    .header('Location', `/api/v1/users/${user.id}`)
    .send({ data: user })
})
```

### Error handler

```typescript
fastify.setErrorHandler((error, _request, reply) => {
  if (error instanceof NotFoundError) {
    return reply.status(404).send({ error: { code: 'not_found', message: error.message } })
  }
  if (error instanceof UnauthorizedError) {
    return reply.status(401).send({ error: { code: 'unauthorized', message: error.message } })
  }
  if (error instanceof ConflictError) {
    return reply.status(409).send({ error: { code: 'conflict', message: error.message } })
  }
  fastify.log.error(error)
  return reply.status(500).send({ error: { code: 'internal_error', message: 'Internal Server Error' } })
})
```

### Пагинация (cursor)

```typescript
const query = z.object({
  cursor: z.string().optional(),
  limit: z.coerce.number().min(1).max(100).default(20),
})

app.get('/users', async (request) => {
  const { cursor, limit } = query.parse(request.query)
  const cursorId = cursor ? Number(Buffer.from(cursor, 'base64').toString()) : 0

  const rows = await db.query.users.findMany({
    where: gt(users.id, cursorId),
    orderBy: users.id,
    limit: limit + 1,
  })

  const hasNext = rows.length > limit
  const data = rows.slice(0, limit)
  const nextCursor = hasNext ? Buffer.from(String(data.at(-1)!.id)).toString('base64') : null

  return { data, meta: { hasNext, nextCursor } }
})
```

## Чеклист перед шипом эндпоинта

- [ ] URL по конвенции (мн.ч., kebab-case, без глаголов)
- [ ] Правильный HTTP-метод
- [ ] Правильный status code (не 200 на всё)
- [ ] Input валидирован схемой (Zod)
- [ ] Ошибки в стандартном формате (code, message, details)
- [ ] Пагинация на list-эндпоинтах
- [ ] Auth обязателен (или явно помечен публичным)
- [ ] Authorization проверяется (owner / role)
- [ ] Rate limiting настроен
- [ ] Ответ не раскрывает внутренности (стеки, SQL)
- [ ] Нейминг полей консистентен с другими эндпоинтами
- [ ] Документация обновлена (updates/)
