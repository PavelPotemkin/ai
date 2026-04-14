# Nuxt App

Скилл для создания и поддержки Nuxt 4 SPA проектов.

## Когда использовать
- `/nuxt-app create <name>` — создать новый проект
- `/nuxt-app` — при работе с существующим проектом, для подсказок по паттернам

## Стек
- Nuxt 4, Vue 3, TypeScript
- Tailwind CSS 4 через @tailwindcss/vite
- @pavelpotemkin/utils (HttpClient, Result, isOk/isErr, formatFloatLine, formatCount)
- Zod 3 для доменных схем и валидации API-ответов
- @nuxtjs/i18n (strategy: no_prefix)
- VueUse
- ESLint с single quotes

## Структура проекта

```
app/
├── assets/css/main.css
├── components/           # Vue-компоненты
├── composables/          # Простые composables (useTranslation и т.д.)
├── domain/               # Zod-схемы и типы по фичам
├── features/             # Стейт + API-логика по фичам (useState)
├── layouts/              # default.vue + кастомные
├── lib/                  # Хелперы: routes.ts, constants.ts
├── middleware/            # auth.ts, no-auth.ts, admin.ts
├── pages/                # Роутинг (file-based), минимум логики
├── plugins/              # 01.init.ts — инициализация фич
├── services/             # api.ts — HttpClient facade
└── app.vue
```

## nuxt.config.ts

```typescript
export default defineNuxtConfig({
  ssr: false,
  modules: ['@nuxt/eslint', '@nuxtjs/i18n', '@nuxt/fonts'],

  imports: {
    dirs: ['services', 'features', 'domain', 'lib'],
    presets: [{
      from: '@pavelpotemkin/utils',
      imports: ['HttpClient', 'isOk', 'isErr', 'unwrap', 'Ok', 'Err', 'formatFloatLine', 'formatCount', 'validateSchema', 'mustValue', 'awaitMs', 'debounce', 'throttle'],
    }],
  },

  vite: {
    plugins: [tailwindcss()],
  },
})
```

## Паттерны

### services/api.ts — HttpClient facade

```typescript
const httpClient = new HttpClient({
  baseURL: useRuntimeConfig().public.apiUrl,
  withCredentials: true,
})

function request<T>(opts: { method: string; path: string; schema: ZodType<T>; body?: unknown }) {
  return httpClient[opts.method]<T>(opts.path, opts.body, { schema: opts.schema })
}

export const api = {
  auth: {
    login: (body: LoginBody) => request({ method: 'post', path: '/auth/login', schema: TokenSchema, body }),
    me: () => request({ method: 'get', path: '/auth/me', schema: UserSchema }),
  },
  catalog: {
    getAll: () => request({ method: 'get', path: '/catalog', schema: CatalogSchema }),
  },
}
```

### domain/ — Zod-схемы

```typescript
export const UserSchema = z.object({
  id: z.number(),
  name: z.string().nullable(),
  phone: z.string(),
  role: z.string(),
})
export type User = z.infer<typeof UserSchema>
```

Для snake_case API → camelCase:
```typescript
const GameSchema = z.object({
  total_cost_ton: z.number(),
}).transform(raw => ({
  totalCostTon: raw.total_cost_ton,
}))
```

Для рекурсивных структур:
```typescript
export const CategorySchema: z.ZodType<Category> = z.lazy(() => z.object({
  id: z.number(),
  children: z.array(CategorySchema).optional(),
}))
```

### features/ — стейт + бизнес-логика

```typescript
export function useCartFeature() {
  const items = useState<CartItem[]>(() => [])
  const pending = useState(() => false)

  async function init() {
    pending.value = true
    const res = await api.cart.get()
    if (isOk(res)) items.value = res.value
    pending.value = false
  }

  function destroy() {
    items.value = []
  }

  return { items, pending, init, destroy }
}
```

### plugins/01.init.ts — инициализация

```typescript
export default defineNuxtPlugin(async () => {
  const userFeature = useUserFeature()
  const configFeature = useConfigFeature()
  await Promise.all([userFeature.init(), configFeature.init()])
})
```

### middleware/auth.ts

```typescript
export default defineNuxtRouteMiddleware(async () => {
  const { isLoggedIn } = useUserFeature()
  if (!isLoggedIn.value) return navigateTo('/login')
})
```

### Страница — три состояния

```vue
<script setup lang="ts">
const feature = useCatalogFeature()
onMounted(() => feature.init())
onUnmounted(() => feature.destroy())
</script>

<template>
  <div v-if="feature.pending.value">
    <Skeleton v-for="i in 6" :key="i" />
  </div>

  <div v-else-if="!feature.items.value.length">
    Пусто
  </div>

  <div v-else>
    <ProductCard v-for="item in feature.items.value" :key="item.id" :product="item" />
  </div>
</template>
```

### Правила на страницах
- Feature создаётся один раз наверху файла, не инлайн внутри обработчиков
- Нельзя вызывать API напрямую из pages — всё через features/
- Result не через тернарники: нельзя `foo = isOk(res) ? res.value : fallback`
- На ошибки — явный фидбек пользователю (toast), не молчаливый провал

### Result-паттерн на страницах

```typescript
const onSubmit = async () => {
  const res = await api.auth.login(form)
  if (isOk(res)) {
    navigateTo('/')
  } else {
    toast.add({ title: t('auth.loginError'), color: 'error' })
  }
}
```

## Как добавить новую фичу

1. Создать схему в `domain/feature-name.ts`
2. Добавить API-методы в `services/api.ts`
3. Создать `features/feature-name.ts` с useState + init/destroy
4. Если нужна инициализация при старте — добавить в `plugins/01.init.ts`
5. Создать страницу в `pages/`

## URL как состояние
- Фильтры, сортировка, пагинация, поиск — хранить в URL (query params)
- Позволяет шарить ссылку с сохранённым состоянием

## Как добавить i18n ключи

- Файлы локализации в `i18n/locales/*.json`
- В коде: `t('section.key')`
- Исключения (не переводить): валюты (TON, USD), бренды, единицы измерения
