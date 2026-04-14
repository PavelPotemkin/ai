# MCP

MCP (Model Context Protocol) — серверы которые расширяют возможности Claude. Подключаются через `~/.claude/settings.json` → `mcpServers`.

## Что хотим подключить

### Must-have

**Context7** — актуальная документация библиотек
- Проблема: у Claude устаревшие доки (cutoff май 2025), API библиотек меняется
- Решение: Context7 подтягивает свежие доки любой npm/pypi библиотеки в контекст
- Кейс: "как использовать новое API Drizzle" → Claude запрашивает свежую доку, не угадывает
- Install: `@upstash/context7-mcp`

**GitHub MCP** — работа с репозиторием
- Issues, PRs, комменты, поиск по коду
- Кейс: "посмотри issue #42", "создай PR с этим описанием", "найди PR где мержили auth"
- Install: `@modelcontextprotocol/server-github` (требует PAT)

**PostgreSQL MCP** — прямые запросы к БД
- Проблема: Claude не знает текущего состояния БД, схемы, данных
- Решение: можно читать/писать таблицы напрямую
- Кейс: "сколько юзеров зарегистрировалось сегодня", "покажи схему таблицы orders"
- **Важно**: только read-only в проде, write-доступ только к dev/test
- Install: `@modelcontextprotocol/server-postgres`

### Nice-to-have

**Playwright MCP** — браузер-автоматизация
- Проблема: Claude не может реально открыть страницу и проверить что работает
- Решение: управляет Chromium, делает скриншоты, кликает, проверяет
- Кейс: "открой /checkout, заполни форму, покажи что вышло"
- Пересекается с нашим e2e-testing skill — но MCP для ручной проверки, не тестов
- Install: `@modelcontextprotocol/server-playwright` или `@executeautomation/playwright-mcp-server`

**Web Search** (Brave / Exa / другие) — поиск в интернете
- Кейс: "найди как решают эту ошибку", "что нового в Vue 3.5"
- У Claude Code уже есть WebSearch/WebFetch встроенные — MCP нужен если встроенные не хватает
- **Скип на старте** — встроенных достаточно

**Firecrawl** — парсинг сайтов
- Проблема: WebFetch ограниченно работает с SPA и защищёнными сайтами
- Решение: Firecrawl рендерит JS, обходит защиты, возвращает markdown
- Кейс: читать документацию с сайтов которые WebFetch не берёт
- **Скип на старте** — встроенного WebFetch обычно хватает

### Скип

**Sequential Thinking** — structured reasoning
- Идея: заставить модель рассуждать пошагово через отдельный тул
- В реальности: Claude 4.6 и так хорошо рассуждает через extended thinking
- Не ставим

**Desktop Commander** — управление файлами/процессами
- Пересекается с Bash и встроенными Read/Write
- Не ставим — встроенных достаточно

## Конфиг (черновик для settings.json)

```json
{
  "mcpServers": {
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp"]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}"
      }
    },
    "postgres-dev": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-postgres",
        "postgresql://user:pass@localhost:5432/mydb"
      ]
    },
    "playwright": {
      "command": "npx",
      "args": ["-y", "@executeautomation/playwright-mcp-server"]
    }
  }
}
```

## Безопасность

- **Токены только через env** — не хардкодить GITHUB_TOKEN в settings.json
- **PostgreSQL**: для прода — отдельный read-only пользователь в БД, не суперюзер
- **GitHub PAT**: минимальные скоупы — `repo` (если нужны PRs) или `public_repo`
- Проверить что `.claude/settings.json` в `.gitignore` если там есть креды (лучше использовать env)

## Что не делать

- Не ставить все MCP подряд — каждый жрёт контекст на описания тулов
- Не ставить MCP которые перекрываются с встроенными (WebFetch, Bash)
- Не давать write-доступ к продовым БД через MCP

## Roadmap

1. На установке конфига: **Context7 + GitHub** (минимум)
2. После — добавить **PostgreSQL** для каждого проекта отдельно (dev БД)
3. **Playwright MCP** — когда понадобится ручная проверка UI
4. Остальное — по необходимости
