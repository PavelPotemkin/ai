# Settings

Конфигурация для `~/.claude/settings.json` или `.claude/settings.json` в проекте.

## Env переменные

```json
{
  "env": {
    "ENABLE_TOOL_SEARCH": "true",
    "CLAUDE_CODE_DISABLE_AUTO_MEMORY": "1"
  }
}
```

- `ENABLE_TOOL_SEARCH=true` — грузит схемы тулов по запросу, а не все сразу. Экономия ~25k токенов/turn.
- `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` — отключает авто-память. Часто запоминает устаревшее — лучше класть в CLAUDE.md вручную.
- **НЕ ставить** `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` и `DISABLE_TELEMETRY=1` — из-за бага ломают 1-часовой prompt cache, кэш падает до 5 минут. Вернуть когда починят.

## PostToolUse — после каждого Edit/Write

Используют скрипты проекта — не важно Biome, ESLint+Prettier или что-то ещё.
Проект сам определяет что стоит за `format`, `lint`, `typecheck`.

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "command": "pnpm format \"$FILE_PATH\"",
        "description": "Format edited files"
      },
      {
        "matcher": "Write|Edit",
        "command": "pnpm lint --fix \"$FILE_PATH\"",
        "description": "Lint edited files"
      },
      {
        "matcher": "Write|Edit",
        "command": "pnpm typecheck",
        "description": "Type-check after edits"
      }
    ]
  }
}
```

## PreToolUse — блокировка больших файлов

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write",
        "command": "node -e \"let d='';process.stdin.on('data',c=>d+=c);process.stdin.on('end',()=>{const i=JSON.parse(d);const c=i.tool_input?.content||'';const lines=c.split('\\n').length;if(lines>800){console.error('[Hook] BLOCKED: File exceeds 800 lines ('+lines+')');process.exit(2)}})\"",
        "description": "Block writes exceeding 800 lines"
      }
    ]
  }
}
```

## Порядок
1. format
2. lint
3. typecheck
