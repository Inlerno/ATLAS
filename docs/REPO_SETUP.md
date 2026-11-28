# GitHub repository setup

## Репозиторий

- Репозиторий ATLAS — `Inlerno/ATLAS`. Имя с завершающей точкой ломает пути на Windows и рабочий каталог Windows runner.
- На Windows используй короткий путь из ASCII-символов. Например, `git clone https://github.com/Inlerno/ATLAS.git C:\dev\atlas`.
- Используй существующие README и `.gitignore`. Порядок принятия и публикации лицензии определён в [лицензионной стратегии](LICENSING_STRATEGY.md).

## Подключение OpenAI Codex

1. Подключи к OpenAI Codex рабочую копию или предоставь доступ к `Inlerno/ATLAS` в доступном окружении. Ограничь доступ этим репозиторием и разрешённым режимом задачи.
2. Для чтения нужны доступ к содержимому и истории репозитория, связанным Issues и Pull Requests и результатам GitHub Actions. Для утверждённых действий с записью достаточно прав создать рабочую ветку и опубликовать коммиты в неё, создать Issue и открыть Draft PR. Административные права, доступ к секретам и право слияния агенту для этих действий не требуются.
3. Проверь доступность корневого [`AGENTS.md`](../AGENTS.md). Веди работу по [регламенту разработки](DEVELOPMENT_WORKFLOW.md) и [ADR-021](DECISIONS.md#adr-021--migration-from-claude-to-openai-codex). Используй отдельные ветки и Draft PR. Указывай участие OpenAI Codex в созданных агентом Issues, PR и комментариях.
4. Выполняй операции записи только в согласованном scope. Агенту запрещены прямые коммиты в `main`, merge, force push, обход проверок и изменение настроек репозитория, токенов, secrets, permissions, rulesets и branch protection. Merge выполняет только владелец.
5. Сохраняй [`CLAUDE.md`](../CLAUDE.md) и [исторические шаблоны Claude](CLAUDE_CHAT_PROMPTS.md), их структуру и атрибуцию. ADR-010 остаётся в реестре решений как историческая запись.

Рекомендуемые метки — `stage:foundation`, `type:feature`, `type:bug`, `type:chore`, `type:docs`, `priority:high`, `priority:medium`, `priority:low`, `needs-decision`.

До проверки desktop foundation и типизированного IPC на целевой машине Windows не начинай работу над голосом, Telegram, памятью и управлением ПК.
