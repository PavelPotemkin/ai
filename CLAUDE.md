# AI Coder Config

Персональная конфигурация для AI-кодеров. Правила, агенты, скиллы, хуки, MCP.

## Поддержка

- **Claude Code** — работает из коробки (читает `CLAUDE.md`)
- **Codex CLI** — требует добавления: Codex читает `AGENTS.md`. Сделать симлинк `AGENTS.md → CLAUDE.md` или дублировать содержимое.

## Структура

```
.
├── CLAUDE.md          # Глобальные правила (всегда загружаются)
├── rules/             # Правила (по условию загрузки)
│   ├── common/        # Без paths — всегда активны
│   │   ├── coding-style.md
│   │   ├── testing.md
│   │   └── security.md
│   ├── frontend/
│   │   └── vue.md     # paths: **/*.vue
│   └── lang/
│       └── typescript.md  # paths: **/*.ts, **/*.tsx
├── agents/            # Специализированные агенты
│   ├── architect.md
│   ├── code-reviewer.md
│   ├── doc-writer.md
│   ├── project-init.md
│   └── refactor-cleaner.md
├── skills/            # Скиллы под конкретные контексты
│   ├── api-design/
│   ├── debugging/
│   ├── e2e-testing/
│   ├── node-service/
│   └── nuxt-app/
├── settings/          # Хуки, env переменные
│   └── README.md
└── mcp/               # MCP-серверы
    └── README.md
```

## Что как работает

### CLAUDE.md — всегда в контексте

Базовые правила: язык, процесс, работа с файлами, агенты, документация. Загружается автоматически при старте сессии.

### rules/ — по условию

- **`rules/common/*.md`** — без frontmatter `paths`, всегда активны (стиль кода, тесты, безопасность).
- **`rules/frontend/vue.md`** — `paths: ["**/*.vue"]`, активируется только при работе с `.vue` файлами.
- **`rules/lang/typescript.md`** — `paths: ["**/*.ts", "**/*.tsx"]`, только для TypeScript.

### agents/ — вызываются явно

| Агент | Когда вызывать | Model |
|-------|----------------|-------|
| `project-init` | Первая работа в проекте где нет CLAUDE.md | sonnet |
| `architect` | Проектирование БД, API-контрактов, фронт-флоу | opus |
| `code-reviewer` | После любого изменения кода (автоматически) | sonnet |
| `doc-writer` | Написание API Reference / Design Spec / Implementation Plan / Feature Update | sonnet |
| `refactor-cleaner` | Чистка dead code, дупликатов, упрощение | sonnet |

Независимых агентов запускать параллельно. Агентов, которые трогают одни файлы — последовательно.

### skills/ — справочники по контексту

| Skill | Когда |
|-------|-------|
| `nuxt-app` | Nuxt 4 SPA проекты |
| `node-service` | Fastify сервисы с Drizzle + PostgreSQL |
| `api-design` | Проектирование REST API (конвенции, ошибки, пагинация, версии) |
| `e2e-testing` | Playwright E2E тесты |
| `debugging` | Систематическая отладка багов |

Скиллы — это знания под конкретную задачу. Не загружаются автоматически, Claude применяет когда релевантно.

### settings/ — конфиг для `~/.claude/settings.json`

Черновик настроек: env переменные (`ENABLE_TOOL_SEARCH=true`), хуки (PostToolUse: format/lint/typecheck, PreToolUse: блок больших файлов).

### mcp/ — MCP серверы

Черновик MCP-конфига: Context7 (актуальные доки), GitHub, PostgreSQL, Playwright.

## Установка

1. Склонировать в домашнюю директорию:
   ```bash
   git clone <repo> ~/.claude
   ```
2. Либо положить файлы в `~/.claude/`:
   - `CLAUDE.md` → `~/.claude/CLAUDE.md`
   - `rules/`, `agents/`, `skills/` → `~/.claude/`
3. Собрать `~/.claude/settings.json` из `settings/README.md` и `mcp/README.md`
4. Проверить в новом проекте — при первом запуске должен сработать `project-init`

## Workflow

### Новый проект

1. Claude запускает `project-init` — сканирует стек, создаёт локальный `CLAUDE.md` и `.claude/settings.json` с хуками под команды проекта
2. Юзер даёт задачу → Claude показывает план с рекомендацией скиллов/агентов
3. Юзер подтверждает ("да"/"делай") → Claude пишет код
4. После кода: хуки прогоняют format/lint/typecheck
5. Claude запускает `code-reviewer` и репортит проблемы

### Проектирование фичи

1. `architect` — проектирует БД/API/флоу, отдаёт Design Spec с trade-offs
2. `doc-writer` — оформляет в Implementation Plan если нужно
3. Реализация по чанкам
4. `code-reviewer` после каждого чанка
5. `doc-writer` — апдейт в `updates/dd-mm-yyyy-name.md`

### Чистка кодовой базы

1. `refactor-cleaner` — knip/depcheck + grep, категоризирует по риску, чистит по порядку (dead code → deps → duplicates → simplify → slop)

## Принципы

- **Простота** — меньше кода, без лишних абстракций
- **Верификация** — не говорить "готово" без доказательств (тесты, билд, линтер)
- **Контроль** — план перед кодом, явное подтверждение
- **Минимум токенов** — `ENABLE_TOOL_SEARCH=true`, не перечитывать файлы, skills только релевантные
