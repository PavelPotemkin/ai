# Коммит-сообщения

## Формат
- Conventional commits: `type: краткая суть`
- `type`: `feat`, `fix`, `refactor`, `chore`, `docs`, `test`, `perf`, `style`, `ci`
- Title до 72 символов, в нижнем регистре, без точки в конце
- Императив: `add`, `use`, `bump`, `drop` — не `added`, `using`, `bumped`
- **Текст коммита/MR (title + body) — на русском**. Английский только для conventional-prefix и кодовых имён (типы, функции, файлы, пакеты)

## Тело
- По умолчанию тело не писать. Title достаточно в 90% случаев
- Писать тело ТОЛЬКО если надо объяснить WHY или зафиксировать нетривиальное последствие
- Максимум 3-5 коротких строк. Не простыни
- Один абзац = одна мысль. Без заголовков/списков на каждое мелкое изменение
- Пустая строка между title и телом

## Что НЕ писать
- Не перечислять все затронутые файлы/блоки — это видно в diff
- Не копировать описание тикета
- Не расписывать техническую подоплёку (пути импортов, сборочные детали, версии пакетов) — только если это KEY WHY
- Не писать "covered blocks:", "changes include:", "affected areas:" — пусть diff говорит
- Не добавлять Co-Authored-By, Generated-by и прочие маркеры AI
- Не упоминать себя / Claude

## Версии зависимостей
- Если в коммите bump — одной строкой: `bump X to ^Y, drop Z override`
- Не расписывать changelog каждой версии

## Ссылка на тикет
- `Closes EXP-XXXX` / `Refs EXP-XXXX` в конце тела, отдельной строкой через пустую

## Пример

Плохо:
```
feat: use core-avatar-ui UiAvatar for guide and organizer avatars

Replace ad-hoc avatar implementations (img/UiImage with IconPerson/IconAuthor
fallbacks, hand-rolled border-radius and sizing styles) with the UiAvatar
component from @experience/core-avatar-ui across the experience page.

Covered blocks:
- redesign experience header guide info (compact and CTA variants)
- redesign organizer block avatar
- ...
```

Хорошо:
```
feat: use UiAvatar for guide and organizer avatars

Bump core-avatar-ui to ^1.2.9, reviews-package to ^1.2.2, drop
the core-avatar-ui pnpm override.

Closes EXP-26534
```
