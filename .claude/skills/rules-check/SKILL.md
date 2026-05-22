---
name: rules-check
description: Сверить локальные настройки Claude (`~/.claude/`) и Codex (`~/.codex/`) с версионированной копией в `claude/` этой репы. Показать read-only саммари расхождений и интерактивно предложить применить правки только в глобал (репу не трогает).
---

# /rules-check

Эта репа — source of truth для глобальных настроек AI-ассистентов пользователя. Папка `claude/` содержит правила/агентов/скиллы/MCP/settings. Скилл сверяет, что у пользователя сейчас в `~/.claude/` и `~/.codex/` на машине с тем, что зафиксировано в репе, и помогает синхронизировать глобал.

## Карта файлов

**Source of truth — `claude/` в этой репе:**
- `claude/CLAUDE.md`
- `claude/agents/*.md`
- `claude/rules/**/*.md`
- `claude/skills/<name>/SKILL.md`
- `claude/settings/settings.json`
- `claude/mcp/**`

**Глобал Claude — `~/.claude/`:**
- `~/.claude/CLAUDE.md`
- `~/.claude/agents/*.md`
- `~/.claude/rules/**/*.md`
- `~/.claude/skills/<name>/SKILL.md`
- `~/.claude/settings.json`
- `~/.claude/mcp/`

**Глобал Codex — `~/.codex/`:**
- `~/.codex/skills/<name>/SKILL.md` (только не в `.system/` — там встроенные, не трогаем)
- `~/.codex/rules/default.rules` — bash-разрешения (НЕ markdown)
- `~/.codex/config.toml` — модель/плагины/MCP

## Маппинг Claude → Codex

Claude и Codex CLI устроены по-разному. Таблица как переводить:

| Claude (source) | Codex эквивалент | Заметки |
|---|---|---|
| `~/.claude/CLAUDE.md` | `~/.codex/AGENTS.md` (создать если нет) | Codex CLI читает `AGENTS.md`, не `CLAUDE.md`. Контент почти 1:1, убрать упоминания Task/subagents |
| `~/.claude/rules/**/*.md` | Секции в `~/.codex/AGENTS.md` | У Codex нет категоризированных rules. Склеить все markdown в AGENTS.md под заголовками-категориями |
| `~/.claude/agents/*.md` | — | Codex CLI не поддерживает subagents. При желании — описать как «роли» в AGENTS.md |
| `~/.claude/skills/<name>/SKILL.md` | `~/.codex/skills/<name>/SKILL.md` | Формат идентичен (frontmatter + body). 1:1 копия |
| `~/.claude/settings.json` `permissions.allow` | `~/.codex/rules/default.rules` `prefix_rule(...,"allow")` | Разный синтаксис. JSON → DSL `prefix_rule(pattern=[...], decision="allow")` |
| `~/.claude/mcp/` | `~/.codex/config.toml` `[mcp_servers.<name>]` | Разный формат. JSON-конфиг → TOML-секции |

**Прямых аналогов нет** для категоризированных rules и agents — это особенность Claude. При синке в Codex такие правила переносятся как обычные секции в `AGENTS.md`.

## Шаги работы скилла

### 1. Запуститься из корня репы

```bash
git rev-parse --show-toplevel
```

Проверить что есть `claude/`. Если нет — сообщить пользователю и остановиться.

### 2. Сверка Claude

Для каждого раздела (`CLAUDE.md`, `agents/`, `rules/`, `skills/`, `settings/`, `mcp/`):
- Перечислить все файлы в `~/.claude/<dir>/**` и `claude/<dir>/**`
- Группировать по относительному пути
- Для каждого пути:
  - есть только в `~/.claude/` → `only-global`
  - есть только в `claude/` → `only-repo`
  - есть в обоих, контент идентичен → `identical`
  - есть в обоих, контент разный → `divergent` (показать `diff -u`)

Один файл `CLAUDE.md`, `settings.json` — то же, но без рекурсии.

### 3. Сверка Codex

Скиллы: `~/.codex/skills/<name>/SKILL.md` (только не в `.system/`) ↔ `claude/skills/<name>/SKILL.md`. Тот же алгоритм.

Permissions: распарсить `~/.codex/rules/default.rules` (формат `prefix_rule(pattern=[...], decision="allow|deny")`), сравнить с `claude/settings/settings.json` `permissions.allow|deny`. Это не текстовый diff, а семантический: каждое правило отдельно.

AGENTS.md: посмотреть `~/.codex/AGENTS.md` если есть. Сверить с конкатенацией `claude/CLAUDE.md + claude/rules/**/*.md` под заголовками. Если AGENTS.md нет — это `only-repo` со всем содержимым (большой).

MCP: распарсить `~/.codex/config.toml` секции `[mcp_servers.*]`, сравнить с `claude/mcp/**/*.json` если они есть. Если форматов не парсится — пометить как «формат разный, ручная сверка».

### 4. Саммари

Вывести таблицей по разделам (Claude / Codex), статусы (only-global / only-repo / divergent / identical / missing-in-codex).

Для divergent — приложить diff (короткие — целиком, длинные — первые 30 строк + «still N lines diff»).

Read-only. Никаких правок до явного согласия пользователя.

### 5. Интерактив

Пройти по списку расхождений по одному. Для каждого спросить:

- **only-repo (claude):** «`<path>` есть в claude/, нет в `~/.claude/`. Скопировать в `~/.claude/`? [y/N]»
- **only-global (claude):** «`<path>` есть только локально. Это OK — будет в claude/ когда закоммитишь репу. Ничего не делаю.» (только сообщение)
- **divergent (claude):** «`<path>` различается. Действия: [r] перезаписать локальное из claude/, [k] оставить локальное, [n] пропустить»
- **only-repo (codex skill):** «Скопировать `<path>` в `~/.codex/skills/`? [y/N]»
- **codex AGENTS.md missing:** «Сгенерировать `~/.codex/AGENTS.md` из claude/CLAUDE.md + rules через таблицу трансформации? [y/N]»
- **codex permissions divergent:** показать какие prefix_rule добавить/убрать, спросить применить
- **codex mcp divergent:** показать секции TOML которые добавить/убрать, спросить применить

Каждая правка — отдельный prompt. Пользователь может выйти в любой момент.

## Что НЕ делать

- **Никогда не править `claude/` в репе.** Только глобал
- **Никогда не коммитить и не пушить.** Это локальная утилита
- Не трогать `~/.codex/skills/.system/` — это системные скиллы Codex
- Перед записью в `~/.claude/settings.json` или `~/.codex/config.toml` — показать diff целиком, потому что правки в этих файлах могут сломать другие настройки
- При генерации `~/.codex/AGENTS.md` — backup существующего файла (`AGENTS.md.bak`) если он есть
- При парсинге `.rules` / `.toml` — если не получается распарсить, не пытаться угадывать. Сообщить пользователю и предложить ручную сверку

## Опции вызова

- `/rules-check` — полная сверка
- `/rules-check claude` — только Claude
- `/rules-check codex` — только Codex
- `/rules-check --dry-run` — саммари без интерактива
