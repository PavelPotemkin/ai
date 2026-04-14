# E2E Testing

Скилл для Playwright E2E-тестов. Page Object Model, конфиг, борьба с flaky-тестами, артефакты, CI.

## Когда использовать

- Настройка E2E с нуля
- Покрытие критичных пользовательских флоу
- Починка flaky-тестов
- Интеграция в CI/CD

## Структура

```
tests/
├── e2e/
│   ├── auth/
│   │   ├── login.spec.ts
│   │   └── register.spec.ts
│   ├── features/
│   │   ├── catalog.spec.ts
│   │   └── checkout.spec.ts
│   └── api/
│       └── endpoints.spec.ts
├── pages/              # Page Object классы
│   ├── LoginPage.ts
│   └── CatalogPage.ts
├── fixtures/           # переиспользуемые данные, auth-хелперы
│   ├── auth.ts
│   └── data.ts
└── playwright.config.ts
```

## Page Object Model

Один класс на страницу. Локаторы через `data-testid`, ожидания встроены в методы.

```typescript
import { Page, Locator } from '@playwright/test'

export class CatalogPage {
  readonly page: Page
  readonly searchInput: Locator
  readonly items: Locator
  readonly emptyState: Locator

  constructor(page: Page) {
    this.page = page
    this.searchInput = page.locator('[data-testid="search-input"]')
    this.items = page.locator('[data-testid="item-card"]')
    this.emptyState = page.locator('[data-testid="empty-state"]')
  }

  async goto() {
    await this.page.goto('/catalog')
    await this.page.waitForLoadState('networkidle')
  }

  async search(query: string) {
    await this.searchInput.fill(query)
    await this.page.waitForResponse(r => r.url().includes('/api/search'))
  }

  async itemsCount() {
    return this.items.count()
  }
}
```

## Селекторы

- **Всегда** `data-testid` — не классы, не id
- На важные элементы (кнопки действий, формы, состояния) — проставлять `data-testid` при разработке
- Имена testid — по роли, не по дизайну: `submit-btn`, не `blue-button`
- Для списков: общий testid на карточку (`item-card`), не уникальные на каждую

## Структура теста

```typescript
import { test, expect } from '@playwright/test'
import { CatalogPage } from '../../pages/CatalogPage'

test.describe('Catalog search', () => {
  let catalog: CatalogPage

  test.beforeEach(async ({ page }) => {
    catalog = new CatalogPage(page)
    await catalog.goto()
  })

  test('finds items by keyword', async () => {
    await catalog.search('phone')

    expect(await catalog.itemsCount()).toBeGreaterThan(0)
    await expect(catalog.items.first()).toContainText(/phone/i)
  })

  test('shows empty state when no matches', async () => {
    await catalog.search('xyznomatchzzz')

    await expect(catalog.emptyState).toBeVisible()
    expect(await catalog.itemsCount()).toBe(0)
  })
})
```

### Правила

- `describe` группирует тесты по фиче
- `beforeEach` — инициализация POM и навигация
- Один тест = один сценарий (не гонять 5 кейсов в одном `test()`)
- Assertions — только через `expect()` Playwright (auto-retry встроен)
- Не использовать `page.waitForTimeout(N)` — только условные ожидания

## playwright.config.ts

```typescript
import { defineConfig, devices } from '@playwright/test'

export default defineConfig({
  testDir: './tests/e2e',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,

  reporter: [
    ['html', { outputFolder: 'playwright-report' }],
    ['junit', { outputFile: 'playwright-results.xml' }],
  ],

  use: {
    baseURL: process.env.BASE_URL || 'http://localhost:3000',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
    actionTimeout: 10000,
    navigationTimeout: 30000,
  },

  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'firefox', use: { ...devices['Desktop Firefox'] } },
    { name: 'mobile-chrome', use: { ...devices['Pixel 5'] } },
  ],

  webServer: {
    command: 'pnpm dev',
    url: 'http://localhost:3000',
    reuseExistingServer: !process.env.CI,
    timeout: 120000,
  },
})
```

## Auth fixture

Залогиниваться в каждом тесте — медленно и ненадёжно. Через `storageState`:

```typescript
// tests/fixtures/auth.ts
import { test as base } from '@playwright/test'

export const test = base.extend<{}, { authState: string }>({
  authState: [async ({ browser }, use) => {
    const page = await browser.newPage()
    await page.goto('/login')
    await page.fill('[data-testid="email"]', 'test@example.com')
    await page.fill('[data-testid="password"]', process.env.TEST_PASSWORD!)
    await page.click('[data-testid="submit"]')
    await page.waitForURL('/')
    const state = await page.context().storageState()
    const path = 'tests/.auth/state.json'
    await page.context().storageState({ path })
    await page.close()
    await use(path)
  }, { scope: 'worker' }],
})
```

Использовать в конфиге:
```typescript
use: { storageState: 'tests/.auth/state.json' }
```

## Flaky-тесты

### Идентификация

```bash
pnpm playwright test tests/e2e/catalog.spec.ts --repeat-each=10
pnpm playwright test tests/e2e/catalog.spec.ts --retries=3
```

Если падает >1 раза из 10 — тест flaky.

### Карантин

Не чинится сейчас — не должен блокировать другие тесты:

```typescript
test('flaky: complex search', async () => {
  test.fixme(true, 'Flaky — issue #123')
  // код теста
})

// Или только в CI
test('complex search', async () => {
  test.skip(!!process.env.CI, 'Flaky в CI — issue #123')
})
```

### Причины и фиксы

**Race condition — клик до появления элемента:**
```typescript
// BAD
await page.click('[data-testid="button"]')

// GOOD — locator авто-ждёт element stable
await page.locator('[data-testid="button"]').click()
```

**Network timing — timeout вместо условия:**
```typescript
// BAD
await page.waitForTimeout(5000)

// GOOD
await page.waitForResponse(r => r.url().includes('/api/data'))
```

**Animation timing — клик посреди анимации:**
```typescript
// GOOD
await page.locator('[data-testid="menu"]').waitFor({ state: 'visible' })
await page.waitForLoadState('networkidle')
await page.locator('[data-testid="menu"]').click()
```

**Непредсказуемый порядок данных:**
```typescript
// BAD — зависит от порядка
await expect(items.first()).toContainText('Alice')

// GOOD — по конкретному признаку
await expect(page.locator('[data-testid="item"]', { hasText: 'Alice' })).toBeVisible()
```

## Артефакты

### Скриншоты

```typescript
// Весь viewport
await page.screenshot({ path: 'artifacts/after-login.png' })

// Вся страница (включая scroll)
await page.screenshot({ path: 'artifacts/full.png', fullPage: true })

// Конкретный элемент
await page.locator('[data-testid="chart"]').screenshot({ path: 'artifacts/chart.png' })
```

### Trace

Настраивается в конфиге: `trace: 'on-first-retry'`. Открывается:
```bash
pnpm playwright show-trace playwright-report/trace.zip
```

Показывает: таймлайн, сеть, DOM-снапшоты, console, источник действий.

### Video

В конфиге: `video: 'retain-on-failure'`. Webm файлы в `test-results/`.

## CI (GitHub Actions)

```yaml
# .github/workflows/e2e.yml
name: E2E
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: pnpm

      - run: pnpm install --frozen-lockfile
      - run: pnpm playwright install --with-deps

      - run: pnpm playwright test
        env:
          BASE_URL: ${{ vars.STAGING_URL }}

      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 30
```

## API-моки

Если бэк нестабилен или нужен конкретный сценарий — мокать роуты:

```typescript
test('shows error on API failure', async ({ page }) => {
  await page.route('**/api/catalog', route => {
    return route.fulfill({
      status: 500,
      body: JSON.stringify({ error: { code: 'internal_error' } }),
    })
  })

  await page.goto('/catalog')
  await expect(page.locator('[data-testid="error-banner"]')).toBeVisible()
})
```

## Что покрывать E2E

E2E — дорогие и медленные. Покрывать:

- **Критичные флоу**: логин, оплата, отправка заказа, создание ресурса
- **Интеграцию**: фронт ↔ бэк ↔ БД на одном пути
- **Регрессии**: баги которые уже были в продакшене

**Не** покрывать E2E (юнит/интеграция дешевле):
- Валидация форм (юнит-тесты компонентов)
- Логика сервисов на бэке (интеграционные с БД)
- Расчёты, трансформации (юнит)

## Чеклист

- [ ] Селекторы только через `data-testid`
- [ ] Один тест — один сценарий
- [ ] Нет `waitForTimeout` — только условные ожидания
- [ ] `auth fixture` вместо логина в каждом тесте
- [ ] Config с trace/screenshot/video на retry
- [ ] Flaky-тесты в карантине с issue-ссылкой, а не просто игнор
- [ ] CI загружает artifacts при падении
- [ ] Покрывают только критичные флоу, не всё подряд
