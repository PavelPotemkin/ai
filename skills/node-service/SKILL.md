# Node Service

Скилл для создания и поддержки Node.js сервисов на Fastify.

## Когда использовать
- `/node-service create <name>` — создать новый сервис
- `/node-service` — при работе с существующим сервисом, для подсказок по паттернам

## Стек
- Fastify 5, TypeScript, ES Modules
- Drizzle ORM + PostgreSQL (postgres driver)
- Zod 3 для валидации
- @pavelpotemkin/utils (Result, validateSchema, ValidationError, mustValue)
- Pino логгер (встроен в Fastify)
- tsx для dev, tsc для build

## Структура проекта

```
src/
├── config/
│   └── env.ts              # Zod-валидация env переменных
├── database/
│   ├── index.ts            # Singleton подключение
│   ├── schema.ts           # Drizzle-схемы таблиц
│   └── migrations/         # Сгенерированные через drizzle-kit
├── lib/
│   └── errors.ts           # AppError, NotFoundError, UnauthorizedError
├── plugins/
│   ├── auth.ts             # Fastify-плагин аутентификации
│   └── error-handler.ts    # Глобальный обработчик ошибок
├── routes/
│   └── feature.ts          # Роуты по фичам
├── services/
│   └── feature.ts          # Классы бизнес-логики
└── index.ts                # Entry point
```

## Паттерны

### config/env.ts — валидация окружения

```typescript
import { z } from 'zod'

const envSchema = z.object({
  PORT: z.coerce.number().default(3000),
  DATABASE_URL: z.string(),
  CORS_ORIGIN: z.string().default('http://localhost:3001'),
})

export type Env = z.infer<typeof envSchema>

let _env: Env | undefined

export function getEnv(): Env {
  if (!_env) _env = envSchema.parse(process.env)
  return _env
}
```

### database/index.ts — синглтон

```typescript
import { drizzle } from 'drizzle-orm/postgres-js'
import postgres from 'postgres'
import * as schema from './schema.js'
import { getEnv } from '../config/env.js'

export { sql, eq, and, or } from 'drizzle-orm'

let _db: ReturnType<typeof createDb> | undefined

function createDb() {
  const client = postgres(getEnv().DATABASE_URL, { max: 10, idle_timeout: 20, connect_timeout: 10 })
  return drizzle(client, { schema })
}

export function getDb() {
  if (!_db) _db = createDb()
  return _db
}

export type Db = ReturnType<typeof getDb>
```

### database/schema.ts — таблицы

```typescript
import { pgTable, serial, text, integer, timestamp, uniqueIndex, index, varchar } from 'drizzle-orm/pg-core'

export const users = pgTable(
  'users',
  {
    id: serial('id').primaryKey(),
    name: text('name').notNull(),
    email: varchar('email', { length: 255 }).notNull(),
    createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  },
  (t) => [uniqueIndex('users_email_idx').on(t.email)],
)
```

Правила:
- `timestamptz` (withTimezone: true) для всех timestamps
- Индексы на все FK колонки
- `uniqueIndex` для уникальных полей

### lib/errors.ts — кастомные ошибки

```typescript
export class AppError extends Error {
  constructor(message: string, public statusCode: number = 500) {
    super(message)
    this.name = 'AppError'
  }
}

export class NotFoundError extends AppError {
  constructor(message = 'Not found') { super(message, 404) }
}

export class UnauthorizedError extends AppError {
  constructor(message = 'Unauthorized') { super(message, 401) }
}
```

### services/ — класс + синглтон

```typescript
import { getDb, eq } from '../database/index.js'
import { users } from '../database/schema.js'
import { NotFoundError } from '../lib/errors.js'

export class UserService {
  private db = getDb()

  async getById(id: number) {
    const user = await this.db.query.users.findFirst({ where: eq(users.id, id) })
    if (!user) throw new NotFoundError('User not found')
    return user
  }

  async create(data: { name: string; email: string }) {
    const [user] = await this.db.insert(users).values(data).returning()
    return user
  }
}

export const userService = new UserService()
```

### routes/ — Fastify роуты

```typescript
import type { FastifyInstance } from 'fastify'
import { z } from 'zod'
import { userService } from '../services/user.js'

const createUserBody = z.object({
  name: z.string().min(1),
  email: z.string().email(),
})

export async function userRoutes(app: FastifyInstance) {
  app.get('/:id', async (request) => {
    const { id } = request.params as { id: string }
    return userService.getById(Number(id))
  })

  app.post('/', async (request, reply) => {
    const body = createUserBody.safeParse(request.body)
    if (!body.success) return reply.status(400).send({ error: body.error.issues })
    return userService.create(body.data)
  })
}
```

### plugins/error-handler.ts

```typescript
import fp from 'fastify-plugin'
import type { FastifyInstance } from 'fastify'
import { AppError } from '../lib/errors.js'
import { ValidationError } from '@pavelpotemkin/utils'

export default fp(async (fastify: FastifyInstance) => {
  fastify.setErrorHandler((error, _request, reply) => {
    if (error instanceof AppError) {
      return reply.status(error.statusCode).send({ message: error.message })
    }
    if (error instanceof ValidationError) {
      return reply.status(422).send({ message: error.message })
    }
    fastify.log.error(error)
    return reply.status(500).send({ message: 'Internal Server Error' })
  })
})
```

### index.ts — точка входа

```typescript
import Fastify from 'fastify'
import cors from '@fastify/cors'
import { getEnv } from './config/env.js'
import errorHandlerPlugin from './plugins/error-handler.js'
import { userRoutes } from './routes/user.js'

const env = getEnv()

const app = Fastify({
  logger: process.env.NODE_ENV !== 'production'
    ? { level: 'info', transport: { target: 'pino-pretty', options: { colorize: true } } }
    : { level: 'info' },
})

await app.register(cors, { origin: env.CORS_ORIGIN, credentials: true })
await app.register(errorHandlerPlugin)
await app.register(userRoutes, { prefix: '/api/users' })

await app.listen({ port: env.PORT, host: '0.0.0.0' })
```

### Result-паттерн в сервисах (при работе с внешними API)

```typescript
import { isOk } from '@pavelpotemkin/utils'

async function fetchPrice(key: string) {
  const res = await externalClient.getPrice(key)
  if (!isOk(res)) throw res.error
  return res.value
}
```

### Background jobs

```typescript
function startInterval(fn: () => Promise<void>, ms: number): NodeJS.Timeout {
  const wrapped = () => { fn().catch(err => console.error('[scheduler]', err)) }
  wrapped()
  return setInterval(wrapped, ms)
}

// В index.ts после app.listen:
const timer = startInterval(async () => {
  await syncPrices()
}, 4 * 60 * 60 * 1000)

process.on('SIGTERM', async () => {
  clearInterval(timer)
  await app.close()
})
```

### Drizzle конфиг

```typescript
import { defineConfig } from 'drizzle-kit'

export default defineConfig({
  dialect: 'postgresql',
  schema: './src/database/schema.ts',
  out: './src/database/migrations',
  dbCredentials: { url: process.env.DATABASE_URL! },
})
```

## Безопасность
- Rate limiting на все публичные эндпоинты
- Валидация всех входных данных через Zod (safeParse)

## Команды

```
pnpm dev              # tsx watch src/index.ts
pnpm build            # tsc
pnpm start            # node dist/index.js
pnpm db:generate      # drizzle-kit generate
pnpm db:migrate       # drizzle-kit migrate
```

## Как добавить новую фичу

1. Добавить таблицу в `database/schema.ts` (индексы на FK!)
2. `pnpm db:generate` → `pnpm db:migrate`
3. Создать `services/feature.ts` — класс + `export const featureService = new FeatureService()`
4. Создать `routes/feature.ts` — Zod-схемы для body + роуты
5. Зарегистрировать в `index.ts`: `app.register(featureRoutes, { prefix: '/api/feature' })`

## Как добавить миграцию

Только через ORM:
```
pnpm db:generate
pnpm db:migrate
```
Никогда не писать SQL файлы миграций руками.
