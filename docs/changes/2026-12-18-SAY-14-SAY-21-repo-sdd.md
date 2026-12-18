---
id: SAY-14
type: change-record
status: done
updated: 2026-12-18
source: yougile:SAY-14,SAY-21
---

# Фиксация результата: структура репозитория и AI-first методология (SAY-14, SAY-21)

## 1. Основание и цель
- **Основание:** [ADR-0001](../architecture/adr/ADR-0001-repo-structure-and-sdd.md), требования к организации разработки (`SAY-14`, `SAY-21` из [Readme.md](../../Readme.md)).
- **Достигнутая цель:** создан минимальный кросс-инструментальный каркас AI-first / Spec-Driven разработки без преждевременного создания директорий под код (до выбора стека в `SAY-16`).

## 2. Что фактически сделано
- [AGENTS.md](../../AGENTS.md) — добавлен раздел `AI-First & Spec-Driven Workflow` с деревом проекта, правилами гейтов, обязательностью `Goal-Driven` + `User Story` / `User Path`, границей SSOT «YouGile vs Git» и языковой политикой.
- [Readme.md](../../Readme.md) — добавлена навигационная ссылка на [docs/INDEX.md](../INDEX.md) и [AGENTS.md](../../AGENTS.md).
- [.gitignore](../../.gitignore) — добавлена базовая защита от коммита `.env*` (включая будущие ключи вроде `YOUGILE_API_KEY`) и системного мусора.
- [docs/methodology.md](../methodology.md) — описаны роли `SAY-21`, гейты согласования с человеком, минимальный frontmatter, трассируемость и правила работы с документацией.
- [docs/INDEX.md](../INDEX.md) — создана карта документации, реестр прорабатываемых задач, список ADR, шаблонов и журнал результатов.
- [docs/templates/business-req.md](../templates/business-req.md), [spec.md](../templates/spec.md), [adr.md](../templates/adr.md), [change-record.md](../templates/change-record.md) — созданы компактные шаблоны.
- [docs/specs/.gitkeep](../specs/.gitkeep) — зарезервирована директория под будущие спецификации.
- [docs/architecture/adr/ADR-0001-repo-structure-and-sdd.md](../architecture/adr/ADR-0001-repo-structure-and-sdd.md) — зафиксировано решение по структуре и методологии.
- [docs/requirements/business/SAY-2-catalog.md](../requirements/business/SAY-2-catalog.md) — добавлен YAML frontmatter (`status: approved`) без изменения текста требований.

## 3. Отклонения и уточнения (Delta)
- По итогам самовалидации на этапе планирования упрощён YAML frontmatter (оставлены 4 обязательных поля: `id`, `type`, `status`, `updated` + опциональный `source`; убраны избыточные `owner_role` и `links`).
- Отказались от отдельной таблицы-матрицы трассируемости в `spec.md` в пользу inline-ссылок `[BR-*]` в задачах и тестах.
- Полный бэклог идей не переносится в `docs/INDEX.md`, чтобы не дублировать YouGile.
- В утверждённом ранее [SAY-2-catalog.md](../requirements/business/SAY-2-catalog.md) секции `User Stories` и `User Paths` отсутствуют; текст документа сознательно не переписывался — они будут добавлены при создании спеки `docs/specs/SAY-2-catalog.md`.

## 4. Честная верификация
Выполнены автоматические PowerShell-проверки в корне репозитория (`h:\Projects\book-club-website`):
- Наличие всех 13 целевых файлов (`AGENTS.md`, `Readme.md`, `.gitignore`, `docs/INDEX.md`, `docs/methodology.md`, `SAY-2-catalog.md`, `docs/specs/.gitkeep`, `ADR-0001`, данный `change-record` и 4 шаблона) → `CHECK 1: OK: all 13 files exist`
- Проверка относительных Markdown-ссылок во всех `*.md` файлах (вне backtick-примеров в шаблонах) → `CHECK 2: OK: no broken relative links`
- Валидация YAML frontmatter (`id`, `type`, `status`, `updated` + допустимые статусы по типу) в `docs/requirements/`, `docs/architecture/`, `docs/changes/`, `docs/templates/` → `CHECK 3: OK: all frontmatter valid`
- Полнота [docs/INDEX.md](../INDEX.md) (каждый `.md` файл в `docs/` упомянут) → `CHECK 4: OK: all docs indexed`
- `git status -sb` и `git diff` → ветка `init`, изменения не закоммичены (для ручного просмотра перед коммитом); в `Readme.md` добавлено `+2` строки, в `SAY-2-catalog.md` добавлен только frontmatter (`+8` строк).

## 5. Обновлённая документация
- Инициализирован [docs/INDEX.md](../INDEX.md) со ссылками на все документы `docs/`.

## 6. Следующий шаг
- Просмотреть `git diff` в ветке `init` и закоммитить каркас.
- Подключить YouGile MCP локально и выбрать стек/архитектуру (`SAY-16` → `ADR-0002`) или перейти к техспеке `SAY-2`.
