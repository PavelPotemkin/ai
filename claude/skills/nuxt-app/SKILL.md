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
├── modules/
│   ├── catalog/
│   │   ├── api.ts
│   │   ├── domain.ts
│   │   ├── hooks.ts
│   │   ├── store.ts
│   │   ├── lib.ts                  # опц.
│   │   ├── config.ts               # опц.
│   │   ├── realtime.ts             # опц.
│   │   ├── components/
│   │   │   ├── product-card.vue
│   │   │   ├── filters.vue
│   │   │   └── skeleton.vue
│   │   ├── pages/
│   │   │   ├── catalog-page.vue
│   │   │   └── product-page.vue
│   │   ├── assets/
│   │   │   └── empty.svg
│   │   └── index.ts
│   ├── cart/
│   │   ├── api.ts
│   │   ├── domain.ts
│   │   ├── hooks.ts
│   │   ├── store.ts
│   │   ├── components/
│   │   │   └── cart-item.vue
│   │   ├── pages/
│   │   │   └── cart-page.vue
│   │   └── index.ts
│   └── user/
│       ├── api.ts
│       ├── domain.ts
│       ├── hooks.ts
│       ├── store.ts
│       └── index.ts
├── shared/
│   ├── services/
│   │   └── http.ts                 # httpClient + request()
│   ├── ui/                         # KIT-компоненты проекта
│   │   ├── ui-button.vue
│   │   ├── ui-input.vue
│   │   └── ui-modal.vue
│   ├── composables/
│   │   └── use-translation.ts
│   ├── lib/
│   │   ├── routes.ts
│   │   └── constants.ts
│   └── assets/
│       ├── css/main.css
│       └── icons/
├── pages/                          # Nuxt file-based роутинг, тонкие обёртки
│   ├── index.vue
│   ├── catalog.vue
│   ├── catalog/[id].vue
│   └── cart.vue
├── layouts/
│   └── default.vue
├── middleware/
│   ├── auth.ts
│   └── no-auth.ts
├── plugins/
│   └── 01.init.ts                  # дёргает init() из модулей
└── app.vue
```

## Слои

- `shared/` — кросс-модульное: UI-кит проекта, http-клиент, утилиты, ассеты. Без бизнес-логики.
- `modules/<m>/` — фича целиком: api + схемы + стейт + ui + страницы.

## Анатомия модуля

Обязательные:
- `api.ts` — методы API только этой фичи, импортит `request`/`httpClient` из `~/shared/services/http`
- `domain.ts` — Zod-схемы и типы
- `hooks.ts` — композаблы (`use*Feature`, точечные хуки)
- `components/` — UI этой фичи
- `pages/` — page-компоненты (`<m>-page.vue`)
- `index.ts` — публичный API модуля

Опциональные:
- `store.ts` — `useState`-обёртки (если у модуля есть стейт)
- `lib.ts` — чистые утилиты модуля
- `config.ts` — константы
- `realtime.ts` — подписки/события
- `assets/` — ассеты этой фичи

## nuxt.config.ts

```typescript
export default defineNuxtConfig({
  ssr: false,
  modules: ['@nuxt/eslint', '@nuxtjs/i18n', '@nuxt/fonts'],

  imports: {
    dirs: [
      'shared/composables',
      'shared/lib',
      'modules/*/hooks.ts',
      'modules/*/store.ts',
      'modules/*/lib.ts',
    ],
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

## Страницы: модуль + Nuxt-обёртка

Nuxt-роутинг остаётся file-based в `app/pages/`. Каждый файл — тонкая обёртка вокруг page-компонента из модуля. Вся логика страницы (init/destroy, состояния pending/empty/data) живёт в модульной странице.

### `modules/catalog/pages/catalog-page.vue`

```vue
<script setup lang="ts">
import ProductCard from '../components/product-card.vue'
import Skeleton from '../components/skeleton.vue'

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

### `app/pages/catalog.vue`

```vue
<script setup lang="ts">
import { CatalogPage } from '~/modules/catalog'

definePageMeta({ middleware: 'auth' })
</script>

<template>
  <CatalogPage />
</template>
```

## Правила импортов

- Между модулями — только через `~/modules/<m>` (публичный `index.ts`). Глубокие пути в чужой модуль запрещены.
- Внутри модуля — относительные пути (`./domain`, `../components/...`).
- `shared/*` импортится откуда угодно.
- Композаблы и стор модуля доступны автоимпортом — `useCatalogFeature()` без import.

## Паттерны

### shared/services/http.ts

```typescript
export const httpClient = new HttpClient({
  baseURL: useRuntimeConfig().public.apiUrl,
  withCredentials: true,
})

export function request<T>(opts: { method: string; path: string; schema: ZodType<T>; body?: unknown }) {
  return httpClient[opts.method]<T>(opts.path, opts.body, { schema: opts.schema })
}
```

### modules/catalog/api.ts

```typescript
import { request } from '~/shared/services/http'
import { CatalogSchema, ProductSchema } from './domain'

export const catalogApi = {
  getAll: () => request({ method: 'get', path: '/catalog', schema: CatalogSchema }),
  getOne: (id: number) => request({ method: 'get', path: `/catalog/${id}`, schema: ProductSchema }),
}
```

### modules/catalog/domain.ts

```typescript
export const ProductSchema = z.object({
  id: z.number(),
  title: z.string(),
  priceTon: z.number(),
})
export type Product = z.infer<typeof ProductSchema>

export const CatalogSchema = z.array(ProductSchema)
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

### modules/catalog/store.ts

```typescript
import type { Product } from './domain'

export function useCatalogStore() {
  const items = useState<Product[]>(() => [])
  const pending = useState(() => false)
  return { items, pending }
}
```

### modules/catalog/hooks.ts

```typescript
import { catalogApi } from './api'

export function useCatalogFeature() {
  const { items, pending } = useCatalogStore()

  async function init() {
    pending.value = true
    const res = await catalogApi.getAll()
    if (isOk(res)) items.value = res.value
    pending.value = false
  }

  function destroy() {
    items.value = []
  }

  return { items, pending, init, destroy }
}
```

### modules/catalog/index.ts (публичный API)

```typescript
export { default as CatalogPage } from './pages/catalog-page.vue'
export type { Product } from './domain'
```

### plugins/01.init.ts — инициализация

```typescript
export default defineNuxtPlugin(async () => {
  await Promise.all([useUserFeature().init(), useConfigFeature().init()])
})
```

### middleware/auth.ts

```typescript
export default defineNuxtRouteMiddleware(async () => {
  const { isLoggedIn } = useUserFeature()
  if (!isLoggedIn.value) return navigateTo('/login')
})
```

### Правила в страницах модуля
- Feature создаётся один раз наверху файла, не инлайн внутри обработчиков
- Нельзя вызывать API напрямую из page-компонента — всё через хуки модуля
- Result не через тернарники: нельзя `foo = isOk(res) ? res.value : fallback`
- На ошибки — явный фидбек пользователю (toast), не молчаливый провал

### Result-паттерн

```typescript
const onSubmit = async () => {
  const res = await userApi.login(form)
  if (isOk(res)) {
    navigateTo('/')
  } else {
    toast.add({ title: t('auth.loginError'), color: 'error' })
  }
}
```

## Как добавить новую фичу

1. Создать папку `modules/<name>/`
2. `domain.ts` — Zod-схемы и типы
3. `api.ts` — методы API через `request` из `~/shared/services/http`
4. `store.ts` — `useState`-обёртки (если у фичи есть стейт)
5. `hooks.ts` — `use<Name>Feature()` с init/destroy
6. `components/` — UI этой фичи
7. `pages/<name>-page.vue` — page-компонент со всей логикой страницы
8. `index.ts` — экспорт страниц, типов, хуков для внешнего использования
9. `app/pages/<route>.vue` — тонкая обёртка с `definePageMeta`, рендерит `<NamePage />`
10. Если нужна инициализация при старте — добавить вызов `init()` в `plugins/01.init.ts`

## URL как состояние
- Фильтры, сортировка, пагинация, поиск — хранить в URL (query params)
- Позволяет шарить ссылку с сохранённым состоянием

## i18n
- Файлы локализации в `i18n/locales/*.json`
- В коде: `t('section.key')`
- Исключения (не переводить): валюты (TON, USD), бренды, единицы измерения
