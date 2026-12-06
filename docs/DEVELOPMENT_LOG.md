# Development log

Фиксирует точные версии окружения и команды, которыми каркас создавался и проверялся. Новые записи добавляются сверху.

---

## 2026-12-06 — CODEX-004: уточнение ручной приёмки MM-5B

Владелец слил этап E в `main` (`dcb9454`). В сценарии 5 сообщение `WM_ENDSESSION` теперь направляется в служебное окно Tao по PID тестовой копии ATLAS. [Issue #21](https://github.com/Inlerno/ATLAS/issues/21) · [PR #46](https://github.com/Inlerno/ATLAS/pull/46)

OpenAI Codex проверил пример на Windows 10 22H2 с изолированной release-сборкой `0259f1f` и `demo-modules`. Сообщение дошло, процесс завершился, журнал подтвердил остановку трёх модулей без ошибок и закрытие SQLite. После повторного запуска загрузились сохранённые настройки трёх модулей. Сценарий 4 и ручная приёмка владельцем остаются открытыми.

## 2026-11-28 — CODEX-004: MM-5B, этап E

Основа — `main` `e5aa3c77eba5ee633351d701197a4944e5ae09c2`. По аудиту CODEX-003 этапы A–D уже в `main`. Владелец утвердил этап E и отдельную панель `ConfigRecovery` для ввода JSON в критерии приёмки. [Issue #21](https://github.com/Inlerno/ATLAS/issues/21)

- Готовность SQLite учитывает момент публикации терминального состояния. Поздний `Ready` не снимает запрет на чтение и запись, даже если Tokio опросил результат открытия раньше таймера.
- Межпроцессный тест использует реальную пакетную запись `module_config`. Завершение после первой записи до `COMMIT` оставляет обе старые строки. После подтверждённого `COMMIT` сохраняются обе новые. Посторонняя запись остаётся прежней.
- Актуализированы README, архитектура и ADR-012/015/016. Зафиксированы результат отменённого ожидания `COMMIT`, принятый риск потерянного обновления при двух экземплярах и контракт восстановления через `ConfigRecovery`.

Локально на Windows с Rust 1.99.1 и Node.js 26.13.0 исходная версия провалила тест поздней публикации, исправленная прошла. Прошли `cargo fmt --check`, Clippy и `cargo test --locked` с обычной конфигурацией и `demo-modules`, а также `npm run build` и все 36 тестов Vitest. Статус Windows CI и доступной проверки Linux фиксируется в PR. Результат ручной приёмки пока не подтверждён.

### Ручная приёмка MM-5B на Windows

Проводить в отдельной тестовой учётной записи Windows или виртуальной машине с копией тестовых данных. ATLAS использует системный каталог `LocalApplicationData`. Временное изменение переменной окружения `LOCALAPPDATA` не переносит данные приложения. Для работы с тестовой базой нужна консоль `sqlite3.exe` с поддержкой JSON и таблиц `STRICT`.

Из корня ветки этапа E соберите автономный исполняемый файл. На время сценариев по возможности запускайте только эту сборку.

```powershell
npm ci
npm run build
cargo build --locked --release --manifest-path src-tauri/Cargo.toml --features demo-modules,tauri/custom-protocol
$atlasExe = (Resolve-Path -LiteralPath 'src-tauri/target/release/atlas.exe').Path
$testRoot = Join-Path ([Environment]::GetFolderPath('LocalApplicationData')) 'com.inlerno.atlas'
$testDb = Join-Path $testRoot 'data\atlas.db'
$testLogs = Join-Path $testRoot 'logs'
```

Зафиксируйте SHA сборки, версию Windows и PASS / FAIL / SKIPPED с наблюдениями для каждого пункта. Операции SQLite выполняйте только с указанной тестовой базой.

1. **Миграция.** В пустом тестовом профиле один раз запустите сборку Foundation из коммита `8157ad5` и закройте её. Для этой сборки в отдельной рабочей копии достаточно тех же команд сборки с `--features tauri/custom-protocol`. Запустите сборку MM-5B. В журнале найдите `database migrations applied` с `applied=1`, `latest=1` и `database opened` со `state=ready`. Запишите разницу времени между `ATLAS starting` и `database opened`. Она включает подготовку процесса до открытия SQLite. Повторный запуск должен показать `applied=0`.
2. **Сохранение.** Выполните `enable`, `disable`, `recover` и изменение настроек через панель модулей. Например, включите `demo.client` с зависимостями, сохраните для `demo.base` `{"fail_on_start":true}` и подтверждённым перезапуском вызовите отказ. Запишите `{"fail_on_start":false}` и выполните «Восстановить». Отключите один модуль и запишите, какие модули и настройки остались включены или сохранены. После запуска той же сборки сравните решения и JSON.
3. **Обычное закрытие.** Закройте окно работающего ATLAS. Дождитесь завершения процесса и проверьте `database closed` в журнале. Откройте приложение ещё раз и проверьте сохранённые настройки.
4. **Выход из сеанса и выключение.** В тестовой Windows с работающим ATLAS отдельно выполните выход из учётной записи и выключение. После каждого запуска проверьте журнал предыдущего сеанса, состояние базы и сохранённые настройки. Отметьте, успело ли приложение записать завершение модулей и `database closed`.
5. **`WM_ENDSESSION`.** В новом тестовом запуске используйте пример ниже. Он отправляет сообщение служебному окну `Tao Thread Event Target` проверяемого процесса. Запишите результат доставки, поведение процесса, строки выхода и состояние базы после повторного запуска.
6. **Нечитаемая запись.** Включите `demo.client` с зависимостями, закройте все тестовые экземпляры и выполните SQL ниже. После запуска ожидаются `ConfigUnavailable` для `demo.base` и блокировка зависимых. Откройте «Восстановить конфигурацию», проверьте пустое поле JSON и сначала отмените диалог. Затем введите `{}` и подтвердите замену. `demo.base` должен стать отключённым и остановленным. Зависимые остаются заблокированы до подтверждённого «Восстановить».
7. **Два экземпляра и занятость базы.** Запустите две копии до правки одного модуля. В первой сохраните новые настройки этого модуля, во второй переключите его `enabled` из ранее загруженного состояния. После перезапуска проверьте и запишите итог, включая возможную потерю первого изменения. Затем закройте обе копии, удерживайте `BEGIN IMMEDIATE;` в отдельной консоли SQLite и запустите ATLAS. Проверьте `database unavailable`, `ConfigUnavailable` и отказ замены с сообщением `Store`. После проверки завершите ATLAS и выполните `ROLLBACK;` в этой консоли.
8. **`ReadOnly`.** Закройте приложение и установите `(Get-Item -LiteralPath $testDb).IsReadOnly = $true`. Запустите ATLAS и проверьте чтение сохранённых настроек, строку `database opened read-only` и отказ в сохранении с нейтральной ошибкой. После завершения верните атрибут в `$false` и подтвердите, что конфигурация не изменилась.

SQL для пункта 6 изменяет только `demo.base` в тестовой базе. Ожидаемый вывод `changes()` — `1`. [SQLite PRAGMA](https://sqlite.org/pragma.html#pragma_ignore_check_constraints)

```powershell
if (-not (Test-Path -LiteralPath $testDb -PathType Leaf)) { throw 'Test database not found' }
sqlite3.exe -bail $testDb "PRAGMA ignore_check_constraints=ON; UPDATE module_config SET settings='not-json' WHERE module_id='demo.base'; SELECT changes();"
if ($LASTEXITCODE -ne 0) { throw 'SQLite fixture failed' }
```

В пункте 5 обработчик завершения работает в служебном окне Tao. Пример ищет ровно одно такое окно по PID запущенной тестовой копии. Он отправляет `WM_ENDSESSION` с `wParam=TRUE` и `lParam=0`, как при выключении или перезапуске. После доставки проверьте завершение процесса, `modules stopped for exit` и `database closed` в журнале. После следующего запуска проверьте сохранённую конфигурацию. Реальный выход из сеанса и выключение проверяются отдельно в пункте 4. [WM_ENDSESSION](https://learn.microsoft.com/en-us/windows/win32/shutdown/wm-endsession) · [SendMessageTimeoutW](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-sendmessagetimeoutw)

```powershell
$env:RUST_LOG = 'info'
$atlasTest = Start-Process -FilePath $atlasExe -PassThru
$null = Read-Host 'Wait for ATLAS to be ready, then press Enter'
$atlasTest.Refresh()
if ($atlasTest.HasExited -or $atlasTest.Path -ne $atlasExe) {
    throw 'Test ATLAS process not found'
}
Add-Type -TypeDefinition @'
using System;
using System.Collections.Generic;
using System.Runtime.InteropServices;
using System.Text;
public static class AtlasMm5bWindowsCheck {
    private delegate bool EnumWindowCallback(IntPtr window, IntPtr state);

    [DllImport("user32.dll")]
    private static extern bool EnumWindows(EnumWindowCallback callback, IntPtr state);

    [DllImport("user32.dll")]
    private static extern uint GetWindowThreadProcessId(IntPtr window, out uint processId);

    [DllImport("user32.dll", CharSet = CharSet.Unicode, ExactSpelling = true)]
    private static extern int GetClassNameW(IntPtr window, StringBuilder name, int capacity);

    [DllImport("user32.dll", ExactSpelling = true, SetLastError = true)]
    public static extern IntPtr SendMessageTimeoutW(
        IntPtr window, uint message, UIntPtr wParam, IntPtr lParam,
        uint flags, uint timeoutMilliseconds, out UIntPtr result);

    public static IntPtr[] FindEventTargets(uint expectedProcessId) {
        var targets = new List<IntPtr>();
        EnumWindows((window, state) => {
            uint processId;
            GetWindowThreadProcessId(window, out processId);
            if (processId == expectedProcessId) {
                var name = new StringBuilder(256);
                if (GetClassNameW(window, name, name.Capacity) != 0 &&
                    name.ToString() == "Tao Thread Event Target") {
                    targets.Add(window);
                }
            }
            return true;
        }, IntPtr.Zero);
        return targets.ToArray();
    }
}
'@
$eventTargets = @([AtlasMm5bWindowsCheck]::FindEventTargets([uint32]$atlasTest.Id))
if ($eventTargets.Count -ne 1) { throw 'Expected exactly one Tao event target for test ATLAS' }
$messageResult = [UIntPtr]::Zero
$sent = [AtlasMm5bWindowsCheck]::SendMessageTimeoutW(
    $eventTargets[0], 0x0016, [UIntPtr]::new([uint32]1), [IntPtr]::Zero,
    0x0002, 5000, [ref]$messageResult)
$exited = $atlasTest.WaitForExit(10000)
"Delivered=$($sent -ne [IntPtr]::Zero) MessageResult=$messageResult Exited=$exited Logs=$testLogs"
```

Вопрос `?-4` закрывается только после подтверждения владельцем пунктов 3–5 и успешного теста завершения процесса в Windows CI. Issue #21 закрывается после ручной приёмки всей функции и слияния последнего PR владельцем.

## 2026-11-28 — CODEX-002: переход на OpenAI Codex

Аудит CODEX-001 завершён с вердиктом GO. Проверенный baseline `main` — `e250a07beea046a551a9fc8cc6ca2fc0ff59d54e`. Владелец утвердил D1–D5 и новую редакцию `AGENTS.md` для CODEX-002. [Tracking Issue #44](https://github.com/Inlerno/ATLAS/issues/44).

- Добавлен утверждённый [`AGENTS.md`](../AGENTS.md). [ADR-021](DECISIONS.md#adr-021--migration-from-claude-to-openai-codex) фиксирует назначение OpenAI Codex, действующий регламент, фактическое авторство и участие агента.
- Обновлены [регламент разработки](DEVELOPMENT_WORKFLOW.md), [инструкции подключения](REPO_SETUP.md) и относящийся к агенту раздел [README](../README.md).
- Сохранены ADR-010, предыдущие записи журнала, материалы Claude и их атрибуция. Архитектура, код, тесты, зависимости, SQL-миграции, CI и лицензирование не менялись.

Проверены доступ к репозиторию, baseline, чистота локального рабочего дерева, открытые Issues и PR, отсутствие `AGENTS.md` и конфликта ADR-021 в `main`. Локально проверены список файлов, `git diff --check`, структура Markdown, внутренние ссылки, согласованность новых регламентов и сохранность прежних записей. Для baseline подтверждён успешный [Windows CI](https://github.com/Inlerno/ATLAS/actions/runs/44655960616).

Локальные тесты приложения и ручная приёмка Windows для этой документационной задачи не запускались. Результат Windows CI для CODEX-002 фиксируется в Draft PR. Ревью и решение о слиянии остаются за владельцем.

## 2026-11-18 — SQLite Foundation: ручная проверка актуальной версии на Windows; Issue #26 и #28 закрыты

Документационная запись; код не менялся. Запись от 2026-11-17 верна на свою дату: «ручная проверка актуальной версии не выполнялась» и «Issue #26 и #28 открыты» уточняются здесь.

### Ручная проверка (ПК владельца, не CI) — 17.11.2026
Окружение: Windows 10 19045, Windows PowerShell 5.1.19041.6456, SQLite 3.54.1. Программа собрана сценарием из исходников `main` = `8bc774f` (`-Build`, Release-сборка `src-tauri\target\release\atlas.exe`). Сценарий совпадает с `main`: SHA-256 `57AD5BD9B5A86F928CAF8C465F750D9E692ABE23EC13AF62D7C0C0EFF96307C4` (файл в рабочей копии Windows, с CRLF).

- `-SelfTest`, Windows PowerShell 5.1: 139 случаев, 1162 проверки, 0 провалов.
- `-SelfTest`, PowerShell 7: на ПК владельца не установлен. На Windows проверен только в CI: запуск на `8bc774f` (событие `push`) [44053780161](https://github.com/Inlerno/ATLAS/actions/runs/44053780161), все три job — успешно.
- Основной прогон `-Build -Source` (отчёт `atlas-sqlite-check-20261117-204507`, передан владельцем в сессии разработки, в репозитории не хранится): **13 из 13 PASS**, 0 FAIL. Каталог данных владельца возвращён, отпечаток после возврата совпал (имена, типы и размеры — не содержимое), manifest сохранён.

Время открытия базы по журналам приложения — от строки `ATLAS starting` до итога открытия (строка пишется в `setup`; запуск процесса до неё не входит):

| Условие | Итог | Время |
|---|---|---|
| сценарий 01, первый запуск (база создаётся) | `ready` | 6,1 мс |
| сценарий 02, повторный запуск | `ready` | 3,7 мс |
| сценарий 06, открытие после удаления посторонних файлов | `ready` | 2,4 мс |
| сценарий 09, атрибут «только чтение» | `ReadOnly` | 1,8 мс |
| сценарий 10, два экземпляра одновременно | оба `ready` | 4,8 и 3,9 мс |
| сценарий 13, после ручного сброса | `ready` | 6,2 мс |
| рабочий профиль владельца, 5 обычных запусков | `ready` | 3–4 мс |
| рабочий профиль, база занята чужой транзакцией записи, 5 запусков | `Unavailable`, `step=probe code=5` (`database is locked`) | 2–3 мс |

Последние две строки получены вспомогательным сценарием замера, который в репозиторий не входит. Занятость имитировалась блокировкой байта RESERVED файла `data\atlas.db` (`0x40000001`, как у процесса с транзакцией записи; файл не пишется). Для обычных запусков сценарий сообщил, что SHA-256 базы не изменился; для запусков с занятой базой эта строка вывода владельцем не передана.

**Почему при занятой базе проба не ждала.** Проба записи открывает транзакцию `BEGIN` в режиме `DEFERRED` (`sqlx-core 0.8.6`), проверяет режим журнала, читает `PRAGMA user_version` — после этого транзакция уже читает — и только затем пишет. Запись требует повысить транзакцию чтения до транзакции записи, а другое соединение уже держит блокировку записи. В этом случае SQLite не вызывает обработчик занятости и сразу возвращает `SQLITE_BUSY`, потому что ожидание могло бы закончиться взаимной блокировкой:
- документация [busy_handler](https://www.sqlite.org/c3ref/busy_handler.html): если вызов обработчика может привести к взаимной блокировке, SQLite возвращает `SQLITE_BUSY`, не вызывая его; её пример — один процесс повышает блокировку чтения до RESERVED, а другой держит RESERVED и ждёт EXCLUSIVE. Замер имитировал второго только удержанием RESERVED, но правило в исходнике безусловное (следующий пункт);
- документация [lang_transaction](https://www.sqlite.org/lang_transaction.html), раздел 2.1: если другое соединение уже меняет базу, повысить транзакцию чтения до записи нельзя, и оператор записи завершается `SQLITE_BUSY`;
- исходник `sqlite3.c` 3.54.1: `sqlite3PagerSetBusyHandler` — переход SHARED → RESERVED обработчик не вызывает; `sqlite3BtreeBeginTrans` повторяет попытку с обработчиком только при `pBt->inTransaction==TRANS_NONE`.

Хранилище при этом — `Unavailable`, как записано в ADR-016; результат замера: `SQLITE_BUSY`, 2–3 мс.

**Это не значит, что `busy_timeout` никогда не даёт ожидания.** По исходнику (`sqlite3PagerSetBusyHandler`, `sqlite3BtreeBeginTrans`) SQLite вызывает обработчик, когда транзакция без блокировок получает блокировку чтения (другой процесс в это время фиксирует запись), когда запись начинается без предварительного чтения (в том числе `BEGIN IMMEDIATE`), и при `COMMIT`, пока у других соединений открыто чтение. Ни один из этих случаев на ATLAS не измерялся.

**`BEGIN IMMEDIATE`** берёт блокировку записи сразу, до любого чтения ([lang_transaction](https://www.sqlite.org/lang_transaction.html), раздел 2.2), поэтому при занятой базе ведёт себя иначе: по исходнику он ждёт до `busy_timeout` и только затем возвращает `SQLITE_BUSY`. Хранилище его не использует. Ожидание через `BEGIN IMMEDIATE` на ATLAS **не проверялось**, и не доказано, что такая транзакция не меняет файлы WAL до проверки режима журнала (мера 4 ADR-016). Это открытый вопрос для MM-5B.

Миграций пока нет (`MIGRATIONS = &[]`), запуск с миграцией не измерялся.

**Вручную по-прежнему не проверялись**: списки доступа (ACL), антивирус и индексатор, завершение сеанса Windows, `-SelfTest` в PowerShell 7 на ПК владельца.

### Issues
- [#28](https://github.com/Inlerno/ATLAS/issues/28) закрыт 2026-11-18 ([комментарий](https://github.com/Inlerno/ATLAS/issues/28#issuecomment-6982562867)).
- [#26](https://github.com/Inlerno/ATLAS/issues/26) закрыт 2026-11-18 ([комментарий](https://github.com/Inlerno/ATLAS/issues/26#issuecomment-6982563976)).
- Linux, облачное окружение разработки (не Windows): `cargo test --locked` на `8bc774f` — 277 passed, 0 failed, 3 ignored (два вспомогательных процесса, запускаемых другими тестами, и тест, которому нужен заполненный диск).

## 2026-11-17 — SQLite Foundation: состояние после PR #33 (Issue #28 открыт)

Сводная запись. Ранее сделанные записи не переписываются: каждая верна на дату создания, а этой записью уточняется то, что изменилось потом. Документационное изменение; код не менялся.

### История PR
| PR | Содержание | Слит | Merge-коммит |
|---|---|---|---|
| [#25](https://github.com/Inlerno/ATLAS/pull/25) | первоначальная SQLite Foundation | 2026-11-15 | `05803042bc64d6f2849385c7298d1ddbda09c493` |
| [#27](https://github.com/Inlerno/ATLAS/pull/27) | Issue #26: проверка режима журнала внутри транзакций открытия, атомарный запуск миграций, первая версия сценария ручной проверки | 2026-11-15 | `5d6ede8ffe9ad6b958ec49432ede6615c6d77da8` |
| [#29](https://github.com/Inlerno/ATLAS/pull/29) | Issue #28: идентификатор запуска, manifest, отметки `touched`/`done`, проверка процессов, сверка резервной копии до и после возврата | 2026-11-16 | `41b2f5f478d4aea0fe358d4d521e603eb1f61c69` |
| [#30](https://github.com/Inlerno/ATLAS/pull/30) | строгий формат и атомарная запись `done`; отдельный CI job для тестов сценария в Windows PowerShell 5.1 и PowerShell 7 | 2026-11-16 | `36f4bb0ded7b46eedf0ef9f83c1137dafe3a581b` |
| [#31](https://github.com/Inlerno/ATLAS/pull/31) | сценарий в одном файле со встроенными тестами (`-SelfTest`), поиск программы без привязки к репозиторию, отказ до изменений без программы, хеш сценария в отчёте | 2026-11-16 | `d6330dd1ade11c6bcd2f7a9a1148de0b7c4b79b5` |
| [#32](https://github.com/Inlerno/ATLAS/pull/32) | строгая проверка `-Source`; полная рекурсивная запись профиля в `-SelfTest` (размер и SHA-256 каждого файла) | 2026-11-16 | `bef87a764c1e54629a4b60e4244ec8743d4f510c` |
| [#33](https://github.com/Inlerno/ATLAS/pull/33) | `-SelfTest` останавливается и при WebView2 с неизвестной принадлежностью | 2026-11-17 | `4277280e6ffcf5ba4203d5ec4047c75dcfc67639` |

После PR #27 менялись только `tools/windows/sqlite-foundation-check.ps1`, удалённый в PR #31 `tools/windows/sqlite-foundation-check.tests.ps1` и `.github/workflows/ci.yml`; код приложения и архитектура ADR-016 — нет. Даты слияния — UTC. Issue #26 и #28 открыты.

### Текущее поведение `-SelfTest` (после PR #33)
- `Get-Blocking` возвращает три группы: `App` (ATLAS), `WebView` (WebView2 ATLAS), `Unknown` (WebView2 с нечитаемой командной строкой). Любая непустая группа, как и недоступный список процессов, останавливает `-SelfTest` с кодом 2 — до исходной записи профиля и до тестовых случаев. Процессы не завершаются. Неизвестная принадлежность WebView2 считается препятствием.
- Профиль (`com.inlerno.atlas*` в `%LOCALAPPDATA%`) записывается до и после тестов: тип и относительный путь каждого объекта, размер и SHA-256 каждого файла; ссылки записываются без обхода. Ошибка исходной записи — код 2; ошибка итоговой записи или различие — проваленная проверка.

### Windows CI (runner GitHub, не ПК владельца)
Запуски на последнем коммите каждого PR, событие `pull_request`. Тесты сценария работают во временных каталогах и не запускают ATLAS; основной job собирает и тестирует приложение.

| PR | Запуск | Windows PowerShell 5.1 | PowerShell 7 | Основной job |
|---|---|---|---|---|
| #27 | [43765200342](https://github.com/Inlerno/ATLAS/actions/runs/43765200342) | — (job ещё не было) | — | успешно |
| #29 | [43806736903](https://github.com/Inlerno/ATLAS/actions/runs/43806736903) | — (job ещё не было) | — | успешно |
| #30 | [43829982071](https://github.com/Inlerno/ATLAS/actions/runs/43829982071) | 76 случаев, 756 проверок, 0 ошибок | 76 / 756 / 0 | успешно |
| #31 | [43934051547](https://github.com/Inlerno/ATLAS/actions/runs/43934051547) | 91 / 824 / 0 | 91 / 824 / 0 | успешно |
| #32 | [43960290107](https://github.com/Inlerno/ATLAS/actions/runs/43960290107) | 136 / 1092 / 0 | 136 / 1092 / 0 | успешно |
| #33 | [44027188103](https://github.com/Inlerno/ATLAS/actions/runs/44027188103) | 139 / 1163 / 0 | 139 / 1163 / 0 | успешно |

Для PR #33 в облачном окружении разработки (Linux, PowerShell 7.4.6, не Windows): 139 случаев, 1162 проверки, 0 ошибок; на Windows на одну проверку больше — в GitHub Actions дополнительно сверяется рабочий каталог CI.

Запуски на merge-коммитах в `main` (событие `push`): #27 [43765375247](https://github.com/Inlerno/ATLAS/actions/runs/43765375247), #29 [43806767851](https://github.com/Inlerno/ATLAS/actions/runs/43806767851), #30 [43832132940](https://github.com/Inlerno/ATLAS/actions/runs/43832132940), #31 [43942846091](https://github.com/Inlerno/ATLAS/actions/runs/43942846091), #32 [43960903431](https://github.com/Inlerno/ATLAS/actions/runs/43960903431) — успешно. #33: [44033902947](https://github.com/Inlerno/ATLAS/actions/runs/44033902947) — успешно, все три job.

PR #27, #29 и #32 были слиты до завершения CI на своём последнем коммите (по времени `merged_at` и окончания запуска в GitHub API); их результаты получены уже после слияния. PR #25, #30, #31 и #33 слиты после успешного CI.

### Ручная проверка на Windows (ПК владельца, не CI)
**Статус: выполнена частично; проверка актуальной версии сценария отложена решением владельца.**

16.11.2026, Windows 10 19045, Windows PowerShell 5.1.19041, SQLite 3.54.1, Python для сценариев 11–12 найден.

Владелец передал в сессии разработки два архива отчётов сценария; в репозитории ни один не хранится.
- `Cineris.zip` (16.11, 20:16) — два ранних запуска: 20:08:45 остановлен до изменений, 20:09:07 — 13 FAIL. Сведения из него к успешному запуску не относятся.
- `atlas-sqlite-check-20261116-204147.zip` (16.11, 20:45) — успешный запуск 20:41:47: `summary.txt`, `run.txt`, `runs.txt`, журналы сценариев, журнал приложения, `manifest-copy.txt`, `outcome.txt`. Результаты ниже взяты из этих файлов.

| Сценарий | Результат |
|---|---|
| 01 первый запуск | PASS: база создана, SQLite 3.54.1 |
| 02 повторный запуск и выход | PASS: штатный выход, код 0 |
| 03–05 посторонние `-wal`, `-shm`, оба | PASS: `Unavailable`, база и подложенные файлы не изменились |
| 06 открытие после удаления файлов | PASS: `ready`, база не изменилась |
| 07 нет базы | PASS: `Unavailable`, новая база не создана |
| 08 мусор вместо базы | PASS: `Unavailable` (код 26), файл не тронут |
| 09 атрибут «только чтение» | PASS: `ReadOnly` (код 8), база не изменилась |
| 10 два экземпляра | PASS: оба открыли базу и вышли штатно |
| 11 настоящий WAL | PASS: `Unavailable`, база и WAL не изменились, содержимое WAL в базу не попало |
| 12 база в режиме WAL | PASS: `Unavailable`, режим не переключён, база не изменилась; SQLite оставила `atlas.db-wal` (0 байт) и `atlas.db-shm` |
| 13 ручной сброс | PASS: создана новая база |

Итого 13 из 13 PASS. 15 запусков приложения, 7 открытий базы (6 `ready`, 1 `ReadOnly`) и 7 закрытий, время штатного выхода 24–52 мс, все коды выхода 0.

**Каталог данных владельца**: 446 записей переименованы в резервный каталог, после сценариев возвращены; отпечаток после возврата совпал, итог `original path restored: yes`, ручных действий не потребовалось, резервных каталогов не осталось.

**Ограничения этого результата:**
- проверялась **Debug-сборка** `src-tauri\target\debug\atlas.exe`; Release-сборка вручную не проверялась; коммит, из которого собрана программа, не записан (известны её SHA-256 и время сборки);
- запускалась **промежуточная однофайловая версия сценария** до правок PR #31 (хеш сценария в отчёте), PR #32 и PR #33; её хеш не записан, поэтому соответствие конкретной версии не подтверждено. Ручной проверки версии из `main` после PR #31–#33 не было;
- отпечаток каталога данных сравнивает имена, типы и размеры, **не содержимое** файлов;
- `-SelfTest` на ПК владельца не запускался;
- двум предыдущим запускам того же дня успеха не было: первый остановился до изменений, второй (с изменённой копией сценария, без пути к программе) дал 13 FAIL, каталог данных при этом возвращён.

### Что остаётся по Issue #28
Issue открыт. Не выполнено: ручная проверка актуальной версии сценария на Windows (включая `-SelfTest`) и проверка Release-сборки; ветка `Get-CimInstance` и вид командной строки WebView2 проверены только через подменённый список процессов. Вручную не проверялись также списки доступа, антивирус и индексатор, завершение сеанса Windows.

## 2026-11-15 — Issue #26: гонка WAL при открытии хранилища (TOCTOU)

> Дополнение 2026-11-17: PR #27 слит в `main` 2026-11-15 (`5d6ede8`). Утверждения ниже о том, что исправление «в `main` пока не слито» и что ручной проверки не было, верны на дату записи; актуальное состояние — запись от 2026-11-17.

Отдельная работа: [Issue #26](https://github.com/Inlerno/ATLAS/issues/26). PR #25 добавил первоначальную SQLite Foundation и слит в `main` 2026-11-15 (`0580304`) **без** этого исправления: гонка обнаружена после его слияния. Исправление опубликовано отдельным [PR #27](https://github.com/Inlerno/ATLAS/pull/27) из той же ветки `feature/sqlite-foundation` (новая ветка не создавалась — решение пользователя) и в `main` пока не слито. Независимое ревью нашло окно между проверкой режима журнала и записью: файл `atlas.db-wal`, появившийся после проверки, подхватывался следующим оператором, и проба записи или миграции писали в чужой WAL (воспроизведено: WAL 12 392 → 32 992 байта, файл базы без изменений). Решения утверждены пользователем; запись — ADR-016.

### Что сделано
- **Проверка режима внутри транзакции.** Проба записи и миграции: `BEGIN` → чтение файла → `PRAGMA journal_mode` → работа только при `delete`, иначе `ROLLBACK` и `Unavailable` (`step=probe-journal-mode`, `step=migrations-journal-mode`). Так же — читающая проверка миграций ветки `ReadOnly`. Прежние проверки (после первого чтения и итоговая) сохранены.
- **Миграции одного запуска атомарны.** Одна внешняя транзакция: проверка режима → `Migrator::run_direct` без изменений → `COMMIT` после успеха всего набора; ошибка миграции — `ROLLBACK` набора; ошибка `COMMIT` — `Unavailable` (`step=migrations-commit`). **Изменение поведения:** раньше при ошибке второй миграции первая оставалась применённой; теперь не остаётся ничего. Тест `failed_migration_leaves_no_trace` заменён на `failed_migration_rolls_back_the_whole_run` — ожидание изменено по утверждённому решению, а не ослаблено.
- **Совместимость `run_direct` с внешней транзакцией** — по исходному коду `sqlx 0.8.6`: `Migrate::apply` (`vendor/sqlx-sqlite/src/migrate.rs`) вызывает `self.begin()` и `tx.commit()`; поток соединения (`src/connection/worker.rs`) по счётчику глубины выполняет на глубине 0 `BEGIN`, глубже — `SAVEPOINT _sqlx_savepoint_N`, а при фиксации — `COMMIT` только на глубине 1, иначе `RELEASE SAVEPOINT` (`sqlx-core/src/transaction.rs`: `begin_ansi_transaction_sql`, `commit_ansi_transaction_sql`, `rollback_ansi_transaction_sql`). Внутри внешней транзакции мигратор внешний `COMMIT` не выполняет; при ошибке миграции её транзакция уничтожается (откат к точке сохранения), ошибка возвращается вызывающему. Блокировки мигратора для SQLite — пустые операции.
- **Сценарий ручной проверки** `tools/windows/sqlite-foundation-check.ps1` (PowerShell 5.1 и 7, только ASCII): 13 сценариев, отчёт в `$HOME\atlas-sqlite-check-<время>`. Существующий каталог `%LOCALAPPDATA%\com.inlerno.atlas` переименовывается в `com.inlerno.atlas.sqlite-check-backup-<время>` с проверкой, на его месте создаётся пустой каталог с файлом-меткой, перед каждым разрушающим шагом метка проверяется, в `finally` тестовый каталог уносится в отчёт, а резервный возвращается. Резервный каталог не удаляется и не перезаписывается; режим `-RestoreOnly` — для прерванного запуска.
- Документация: ADR-016, `ARCHITECTURE.md`, `README.md`.

### Новые тесты и что они ловят
| Тест | Какой дефект предотвращает | Linux |
|---|---|---|
| `wal_slipped_in_before_the_write_probe_is_refused_inside_its_transaction` | проба записи пишет в WAL, появившийся после первой проверки | пройден: `step=probe-journal-mode mode=wal`, база и WAL побайтно те же |
| `wal_slipped_in_before_the_migrations_is_refused_and_nothing_is_migrated` | миграции уходят в чужой WAL | пройден: `step=migrations-journal-mode mode=wal`, миграций нет, база и WAL те же |
| `known_limit_wal_appearing_inside_the_migration_transaction` | фиксирует остаточное ограничение, чтобы оно не изменилось незаметно | пройден: транзакция завершается в журнале отката, WAL побайтно тот же, база изменена миграцией, итог `step=journal-mode-final mode=wal`, появился `-shm` |
| `several_migrations_are_committed_together_and_the_storage_is_ready` | внешняя транзакция ломает обычный путь | пройден |
| `failed_migration_rolls_back_the_whole_run` | после ошибки остаётся часть набора; повторный запуск не применяет набор заново | пройден |
| `commit_that_fails_applies_nothing_and_the_storage_is_not_ready` | `Ready` без успешного `COMMIT` | пройден: читатель держит блокировку, `step=migrations-commit code=5` |
| `read_only_branch_checks_the_journal_mode_inside_its_transactions` | ветка `ReadOnly` обходит проверку режима или пишет | пройден |

Чувствительность: при выключенной проверке внутри транзакции падают 4 теста (первые три и последний). **Не воспроизведено:** ошибка `ROLLBACK` — детерминированного способа нет; покрыта только классификация (`classify_probe`).

### Проверки в облачном окружении Claude (Linux, НЕ Windows)
Ubuntu 24.04 x86_64, rustc 1.97.0, SQLite 3.54.1; `cargo` с `--offline` (реестр в окружении недоступен, `Cargo.lock` не менялся).

| Команда | Результат |
|---|---|
| `npm run build`; `cargo fmt --check`; `git diff --check` | OK |
| `cargo clippy --locked --all-targets -- -D warnings` (также `--features demo-modules`, `--all-features`) | OK |
| `cargo test --locked` / `--release` | unit: 277 пройдено, 0 провалено, 3 пропущены; интеграционные 1 + 1 + 1 |
| `cargo test --locked --features demo-modules` / `--release` | unit: 286 пройдено, 3 пропущены; интеграционные 1 + 1 + 1 |
| `cargo doc --locked --no-deps` (и с `-D warnings --document-private-items`); `cargo build --locked` (обе конфигурации) | OK |
| Тесты `storage` под непривилегированным пользователем | 71 пройден, 3 пропущены |
| Тесты `storage`, 5 прогонов подряд | 71 пройден в каждом |
| `full_disk_is_unavailable_not_read_only` на заполненном tmpfs | пройден (`step=probe code=13`) |
| `cargo tree -i libsqlite3-sys`; `cargo tree --all-features -e all -i rsa` (Linux и `x86_64-pc-windows-msvc`) | одна `0.40.0`; `rsa` в графе нет |
| `cargo audit` | код выхода 1, как и раньше: `rsa` только в `Cargo.lock`, 2 прежних предупреждения |
| `cargo +1.90.0 build --locked` | в облаке **не выполнено** (toolchain недоступен); выполняет Windows CI |
| Сценарий `.ps1`: разбор PowerShell 7.4.6 | 0 ошибок; в Windows PowerShell 5.1 **не запускался** |
| Сценарий `.ps1` на Linux-сборке под Xvfb (PowerShell 7, непривилегированный пользователь) — проверка самого сценария, **не Windows** | 13 из 13 сценариев PASS; подготовленный «чужой» каталог данных после запуска побайтно тот же. Ветки восстановления: каталога нет; ATLAS запущен (отказ до изменений); сценарий убит посреди работы → новый запуск отказывает, `-RestoreOnly` возвращает каталог; каталог занят чем-то без метки → ничего не тронуто, код 3, инструкция. Ветка «тестовый каталог не переносится в отчёт → переименование на месте» **не выполнялась** |

### Остаточные ограничения
- WAL, появившийся во время уже открытой транзакции, ею не замечается (ADR-016); ATLAS в него не пишет, база остаётся недоступной до удаления файла.
- Защита относится к действиям ATLAS при открытии и закрытии; SQLite по-прежнему может прочитать подложенный файл, создать `-shm`, удалить `-wal` у пустой базы.
- После открытия через соединение ничего не выполняется; MM-5B обязан проверять режим внутри каждой своей транзакции.

### Windows
Результаты Windows CI на конечном коммите — в описании PR #27: запись в этот файл изменила бы проверяемый коммит. **Вручную на Windows по-прежнему не проверялось ничего**; сценарий подготовлен, запускает пользователь. Ручная проверка перед слиянием PR #27 — **не выполнена**, решение о слиянии принимает пользователь.

## 2026-11-14 — SQLite foundation (между MM-7 и MM-5B; Issue не создан)

Самостоятельная задача по решению ?-11 (вариант A): core-сервис хранения. Решения — ADR-016. Issue для неё не создавался: отдельного разрешения не было. Ветка `feature/sqlite-foundation` от `main` `ca334aa`.

### Что сделано
- Зависимость `sqlx =0.8.6` (`runtime-tokio`, `sqlite`, `migrate`, без `default-features`); `Cargo.lock`: 414 → 488 пакетов, версии прежних 414 не изменились.
- **Временный форк `vendor/sqlx-sqlite`:** пакет `sqlx-sqlite 0.8.6` с crates.io с двумя изменениями. (1) Одна строка `Cargo.toml` — `libsqlite3-sys` `0.30.1` → `0.40.0`: в сборке SQLite 3.54.1 вместо 3.46.0 (RUSTSEC-2026-0459). (2) `src/connection/establish.rs` — сразу после `sqlite3_open_v2` включается `SQLITE_DBCONFIG_NO_CKPT_ON_CLOSE`, результат проверяется. Подключён через `[patch.crates-io]`. Не официальный выпуск `sqlx`; удаляется, когда официальный выпуск допустит `libsqlite3-sys ≥ 0.39.0` (`vendor/sqlx-sqlite/ATLAS_FORK.md`). В `Cargo.lock` относительно первого варианта задачи изменены только запись `libsqlite3-sys`, строки `source`/`checksum` у `sqlx-sqlite` и список зависимостей `atlas` (dev-зависимость `libsqlite3-sys =0.40.0` для тестов — тот же пакет, новых нет).
- **Файлы WAL (N-1):** база не открывается, если рядом есть `atlas.db-wal` или `atlas.db-shm`; режим журнала должен быть `delete` — проверяется после первого чтения и перед объявлением хранилища открытым; `wal_autocheckpoint = 0`. Благодаря флагу форка закрытие соединения в любой ветке не переносит чужой WAL в файл базы и не удаляет его. До этого исправления ветка ошибки сама закрывала соединение, и SQLite при закрытии переносила подложенный WAL в базу (найдено аудитом, воспроизведено). Ограничения — ADR-016: подложенный файл SQLite может прочитать, `-shm` она создаёт или перезаписывает, при первом запуске удаляет `-wal` сама, WAL посреди сеанса подхватывается следующим чтением (требование к MM-5B).
- **Закрытие:** срок ожидания один на сеанс — после его истечения запасной путь выхода второй раз не ждёт; открытие, пережившее срок, само закрывает своё соединение.
- `src-tauri/src/storage/`: `Storage` (создание, фоновое открытие, один итог на сеанс, закрытие), правило первого запуска с маркером `storage.initialized`, замок `storage.lock` на время первого запуска, проба записи и состояния `Ready` / `ReadOnly` / `Unavailable`, встроенные миграции с собственными проверками. Список миграций продукта пуст: создаётся только `_sqlx_migrations`.
- `lib.rs`: `Storage` — отдельное управляемое состояние; закрытие базы в обоих путях выхода, после модулей и до шины. `AppState`, `modules/*`, IPC, DTO, события, фронтенд и `capabilities` не менялись; Module Manager по-прежнему на `InMemoryConfigStore`.
- CI: отдельный шаг сборки на Rust `1.90.0` (`cargo build --locked`, обе конфигурации); шаги на `stable` не менялись.
- `.gitattributes`: `*.sql text eol=lf`.
- Документация: ADR-016, `ARCHITECTURE.md`, `README.md`, `FIRST_STAGE.md`.

### Проверки в облачном окружении Claude (Linux, НЕ Windows)
Окружение: Ubuntu 24.04 x86_64, rustc 1.97.0, встроенная SQLite 3.54.1 (`libsqlite3-sys 0.40.0`). Результаты — после всех изменений задачи, включая исправление N-1, 2026-11-15.

| Команда | Результат |
|---|---|
| `npm run build` | OK |
| `cargo fmt --check`, `git diff --check` | OK |
| `cargo clippy --locked --all-targets -- -D warnings` (и с `--features demo-modules`) | OK |
| `cargo test --locked` | unit-тесты библиотеки: 271 пройден, 0 провалено, 3 пропущены (`#[ignore]`); отдельно три интеграционных файла: 1 + 1 + 1 |
| `cargo test --locked --features demo-modules` | unit: 280 пройдено, 3 пропущены; интеграционные 1 + 1 + 1 |
| `cargo test --locked --release` (обе конфигурации) | unit: 271 / 280, 3 пропущены; интеграционные 1 + 1 + 1 |
| `cargo build --locked` (обе конфигурации) | OK |
| `cargo doc --locked --no-deps` (и с `-D warnings --document-private-items`) | OK |
| Тесты `storage` под непривилегированным пользователем (запуск вручную) | 65 пройдено: права файлов действуют, коды 8 и 1544 получены на настоящих правах |
| `full_disk_is_unavailable_not_read_only` на заполненном tmpfs (запуск вручную) | пройден: `SQLITE_FULL` (13) → `Unavailable` |
| Тесты двух процессов (замок первого запуска) и тесты файлов WAL, 5 прогонов подряд | пройдены |
| Проверка тестов N-1 на чувствительность: флаг в форке временно выключен | 7 тестов `storage` падают; с флагом — проходят |
| `cargo tree -i libsqlite3-sys` | одна версия, `0.40.0`, через `sqlx-sqlite v0.8.6 (vendor/sqlx-sqlite)` |
| `cargo build --locked --release --features tauri/custom-protocol`, запуск под Xvfb вне каталога исходников (вручную) | первый запуск, повторный, пропавший файл базы, пропавший каталог `data`, ручной сброс, файл-мусор (не изменён), два экземпляра одновременно, подложенный `atlas.db-wal` (база и файл не изменены), база, переведённая в WAL другой программой (`step=journal-mode mode=wal`, файл базы не изменён, остаются пустой `-wal` и `-shm`; следующий запуск останавливается на этих файлах) — поведение по ADR-016, `sqlite_version=3.54.1`, код выхода 0 |
| `cargo audit` | код выхода 1: RUSTSEC-2026-0459 больше нет; остаются 1 запись (`rsa`, только в `Cargo.lock`) и 2 предупреждения — ниже |
| `cargo +1.90.0 build --locked` | в облаке **не выполнено**: toolchain 1.90.0 недоступен (нет доступа к `static.rust-lang.org`); выполняется шагом Windows CI |

Пропущенные тесты (`#[ignore]`): два вспомогательных дочерних процесса тестов замка (их запускают сами тесты) и тест заполненного диска (нужна файловая система без места; выполнен вручную, строка выше). Под пользователем root тест прав файлов завершается, ничего не проверив, — поэтому он отдельно запущен под непривилегированным пользователем.

### `cargo audit`
- **RUSTSEC-2026-0459** — устранена: в графе `libsqlite3-sys 0.40.0` (SQLite 3.54.1).
- **RUSTSEC-2023-0071** (`rsa 0.9.10`) — запись `Cargo.lock`: зависимость необязательного `sqlx-mysql`, который включается только feature `mysql` у `sqlx`; ATLAS её не включает. В сборку не попадает ни в одной конфигурации (`cargo tree --all-features -e all -i rsa` пуст для Linux и для `x86_64-pc-windows-msvc`). `cargo audit` проверяет все записи `Cargo.lock`, а не граф сборки, поэтому продолжает её показывать и завершается с кодом 1. Зависимости ради этого не менялись; в CI `cargo audit` не запускается.
- Предупреждения `proc-macro-error` (unmaintained) и `glib` (unsound) — из дерева Tauri, были и до этой задачи.

### Windows
Автоматическая проверка — шаги Windows CI на реальном Windows-раннере GitHub (`windows-latest`, MSVC): `npm run build`, `cargo fmt --check`, `cargo clippy` и `cargo test` в обеих конфигурациях, `cargo doc`, `cargo test --release` в обеих конфигурациях, сборка на Rust 1.90.0. Шаги `cargo doc` и `cargo test --release` добавлены в этой задаче. Результаты для PR #25:

| Запуск | Коммит ветки | Итог |
|---|---|---|
| [43730071909](https://github.com/Inlerno/ATLAS/actions/runs/43730071909) | `790a3bb` | **не прошёл:** 1 тест из 273 — `database_path_that_cannot_be_opened_is_unavailable`. На Windows открытие каталога вместо файла даёт расширенный код `SQLITE_CANTOPEN_ISDIR` (526), на Linux — 14. Хранилище в обоих случаях `Unavailable`; исправлено ожидание теста (сравнение по основному коду) |
| [43730748410](https://github.com/Inlerno/ATLAS/actions/runs/43730748410) | `0050736` | **успешно**, все шаги |

Запуск 43730748410 (образ `windows-2025-vs2026`, rustc 1.100.0, MSVC):

| Шаг | Результат |
|---|---|
| `npm run build`, `cargo fmt --check` | OK |
| `cargo clippy --locked --all-targets -- -D warnings` (и с `demo-modules`) | OK |
| `cargo test --locked` | unit: 270 пройдено, 0 провалено, 3 пропущены; интеграционные 1 + 1 + 1 |
| `cargo test --locked --features demo-modules` | unit: 279 пройдено, 3 пропущены |
| `cargo doc --locked --no-deps` | OK |
| `cargo test --locked --release` | unit: 270 пройдено, 3 пропущены |
| `cargo test --locked --release --features demo-modules` | unit: 279 пройдено, 3 пропущены |
| `cargo +1.90.0 build --locked` (обе конфигурации), rustc 1.90.0 | OK — **первая фактическая сборка на Rust 1.90**, включая `libsqlite3-sys 0.40.0` и форк `sqlx-sqlite` |

На Windows на один unit-тест меньше, чем на Linux (270 против 271): тест прав файлов `write_protected_file_and_directory_give_read_only` существует только под `cfg(unix)`. Межпроцессные тесты замка первого запуска, тесты файлов WAL (включая побайтное сравнение базы и WAL после закрытия, уничтожения соединения, выхода и принудительного завершения процесса), тест флага `SQLITE_DBCONFIG_NO_CKPT_ON_CLOSE` и тест версии SQLite прошли во всех четырёх запусках тестов. Три пропущенных теста — те же, что на Linux.

CI собирает и проверяет merge-коммит PR, а не голову ветки. Установщик и запуск самого приложения в CI не выполняются.

**Вручную на Windows не проверялось ничего** (ПК разработчика недоступен):
- фактический путь `%LOCALAPPDATA%\com.inlerno.atlas`, профиль с именем не на латинице;
- коды SQLite для атрибута «только чтение» и списков доступа; антивирус и индексатор;
- время закрытия базы (значение `STORAGE_CLOSE_TIMEOUT` временное) и завершение сеанса Windows;
- запуск самого приложения и установщик;
- локальная копия крейтов на ПК пользователя (S-12): без пополнения сборка там не пройдёт.

### Ручная проверка на Windows — заполняет разработчик
> **Статус: не выполнена.**
> Большую часть пунктов автоматизирует `tools\windows\sqlite-foundation-check.ps1` (запись от 2026-11-15); отчёт сценария прикладывается к PR.
> Дополнение 2026-11-17: 16.11.2026 выполнена частичная ручная проверка промежуточной версией сценария на Debug-сборке — результаты и ограничения в записи от 2026-11-17. Отметки ниже не проставлены, потому что эта проверка не покрывает список целиком (сборка и `cargo test` на ПК, Release, завершение сеанса).

- [ ] `rustc --version`; сборка и `cargo test --locked` в `src-tauri` — OK
- [ ] Первый запуск: появились `data\atlas.db` и `storage.initialized`; в журнале `database opened … created=true state="ready"`
- [ ] Повторный запуск: `created=false`, `applied=0`
- [ ] После выхода рядом с базой нет `atlas.db-journal`; в журнале `database closed`
- [ ] Удалён только `data\atlas.db`: `database unavailable … database file missing`, приложение работает, база не создана
- [ ] Ручной сброс (каталог `data` и `storage.initialized`): база создаётся заново
- [ ] Файл базы с атрибутом «только чтение»: какая строка в журнале и какой код
- [ ] В журнале `sqlite_version=3.54.1`
- [ ] Пустой файл `data\atlas.db-wal` при закрытом ATLAS: `database unavailable … unexpected WAL files`, файл не удалён

## 2026-11-14 — Issue #12 (MM-7): панель модулей, диалог подтверждения, демо-модули

Объём — текст #12. Новых зависимостей нет: `Cargo.lock`, `package.json`, `package-lock.json` и `capabilities/default.json` не менялись; в `Cargo.toml` добавлена только секция `[features]` с `demo-modules = []`. ADR не менялись: публикация модулями и `EventSource::Module` предусмотрены ADR-013 для #12.

### Что сделано
- Фронтенд, `src/features/modules/` (новый): `ModulesPanel.tsx`, `ConfirmChangeDialog.tsx`, `SettingsEditor.tsx`, `useModules.ts` (состояние по событиям и `resync`, без опроса), `labels.ts`, `modules.css`. `App.tsx` и `App.css` — панель вместо строки состояния; шаблонные `public/vite.svg`, `public/tauri.svg` и ссылка на favicon удалены.
- `modules/demo.rs` (новый, только с feature `demo-modules`): `demo.base` ← `demo.service` ← `demo.client`; настройки `fail_on_start`, `panic_after_secs`, `tick_interval_secs`.
- `events/types.rs`, `events/bus.rs`, `modules/context.rs` (всё — только с feature): `AppEvent::Demo(DemoEvent::Tick { n })`, `EventSource::Module(id)`, `PublishError`, `ModuleContext::publish`. Источник ставит ядро; событие жизненного цикла от модуля отклоняется.
- `modules/mod.rs`: `catalog()` с feature возвращает демо-модули, без неё — пуст.
- `dto/modules.rs`: демо-события в UI не пересылаются; уточнён комментарий о `seq` (пропуск номера — не признак потери событий; о потере сообщает `modules://resync`). То же — в `src/types/modules.ts`. Других изменений MM-6 нет.
- CI: дополнительно `cargo clippy` и `cargo test` с `--features demo-modules`.
- Документация: `README.md` (запуск с демо-модулями), `ARCHITECTURE.md`, эта запись.

### Отступления от текста #12
- Тестов фронтенда нет: в проекте нет тестовой среды для него, а добавлять зависимости в этом этапе не согласовано. Поведение панели проверяется ручными сценариями; правила, от которых оно зависит (планы, подтверждения, настройки), покрыты тестами Rust.
- В обычной сборке на API для модулей остаются точечные `allow(dead_code)`: его единственные потребители — демо-модули, которых в обычной сборке нет. С feature `demo-modules` и в тестах эти разрешения не действуют (кроме вариантов `Health::Degraded` / `Unhealthy`: демо-модули сообщают только `Healthy`).

### Проверки в облачном Linux
- Обычная сборка: `cargo fmt --check`, `cargo clippy --locked --all-targets -- -D warnings`, `cargo test --locked` (206 юнит-тестов + 3 интеграционных), `RUSTDOCFLAGS="-D warnings" cargo doc --no-deps --locked`, `npm run build` — без ошибок и предупреждений.
- С `--features demo-modules`: `cargo clippy --locked --all-targets -- -D warnings`, `cargo test --locked` (215 юнит-тестов + 3 интеграционных), `cargo doc` — без ошибок и предупреждений. 9 новых тестов (`modules::demo::tests`): порядок запуска и остановки цепочки, `Tick` с источником `demo.service` в шине и в журнале клиента, сбой по `panic_after_secs` с безопасным текстом и блокировкой клиента, отсутствие каких-либо событий и перезапусков за 2 минуты после сбоя, `recover`, `fail_on_start`, проверка настроек, «нужен перезапуск», отказ модулю в публикации события жизненного цикла, остановка при выходе в обратном порядке.
- Запуск под Xvfb сборки со встроенным фронтендом (`--features demo-modules,tauri/custom-protocol`), действия мышью и клавиатурой через `xdotool`, результат — по снимкам экрана и журналу: три DEMO-модуля; включение `demo.client` — диалог с `demo.base` и `demo.service`, после подтверждения все три «Работает»; «Проверить» — «исправен»; неверные настройки и некорректный JSON — понятные ошибки; новые настройки — «нужен перезапуск», модуль не перезапущен; перезапуск сервиса — диалог с `demo.client`; сбой по `panic_after_secs` — сервис «Сбой», клиент «Заблокирован», `demo.base` работает; `recover` клиента — объяснение с `demo.service`; `recover` сервиса — диалог; отключение `demo.base` — диалог, «Отмена» ничего не меняет; в журнале — `demo tick received … source=demo.service`; закрытие окна — остановка модулей, код выхода 0. Сборка без feature под Xvfb показывает «Модули не зарегистрированы».

### Проверка на Windows
**Не выполнена.** Сценарий и чек-лист ручных проверок — в PR. Результат вносит пользователь.

## 2026-11-13 — Issue #11 (MM-6): IPC и мост событий

Объём — текст #11. Новых зависимостей нет; `Cargo.toml`, `Cargo.lock`, `package.json` и `capabilities/default.json` не менялись.

### Что сделано
- `dto/{mod,modules}.rs` (новые): `ErrorDto` и DTO модулей, планов, результатов применения, настроек и событий (camelCase).
- `commands/{mod,modules}.rs` (новые): семь команд менеджера модулей; логика — в функциях, принимающих handle (тестируются без webview).
- `events/ui_bridge.rs` (новый): мост шины в webview (`modules://event`, `modules://resync`), отправитель подменяется в тестах.
- `modules/manager.rs`: последний результат health добавлен в снимок (только чтение); `modules()` и `module()` у handle. Событий, состояний и команд менеджера не добавлялось.
- `lib.rs`: регистрация команд, запуск моста до менеджера, шаблонная команда `greet` удалена, временные `allow(dead_code)` сняты.
- Фронтенд: `src/types/modules.ts`, `src/lib/ipc.ts`; `App.tsx` — вместо шаблона строка состояния менеджера (панель модулей — #12).

### Отступление от текста #11
«Оставшийся неиспользуемый код удалить» выполнено не полностью. Код, нужный только тестам (`expected_statuses`, `InMemoryConfigStore::records`, `is_ready`), собирается только в тестах. API для модулей из ADR-014 (`ModuleContext::spawn` / `subscribe` / `cancellation_token` / `settings`, `Health`, отчёт о сбое фоновой задачи) не удалён: его первые потребители — демо-модули #12. На этих элементах стоят точечные `allow(dead_code)` вне тестовой сборки с пометкой «#12»; в `lib.rs` их нет.

### Проверки в облачном Linux
- `cargo fmt --check`, `cargo clippy --locked --all-targets -- -D warnings`, `cargo test --locked` (206 юнит-тестов + 3 интеграционных), `RUSTDOCFLAGS="-D warnings" cargo doc --no-deps --locked`, `npm run build` — без ошибок и предупреждений.
- Запуск под Xvfb сборки со встроенным фронтендом (`--features tauri/custom-protocol`): фронтенд после `module manager ready` вызвал `list_modules`, в журнале — `ipc command ok command="list_modules"`, код выхода 0.

### Проверка на Windows
**Выполнена пользователем 2026-11-13: OVERALL PASS** на commit `0c69ec8` (`0c69ec8ea51ba39ef1edb0ad18c05944e3d137ec`), сценарий `check-mm6.ps1` (отпечаток `9c361a85…7c7b`): 12/12 пунктов, 209/209 тестов; интерфейс один раз вызвал `list_modules` через IPC после `module manager ready` и получил ответ без ошибки; 13 контрольных строк журнала по одному разу в правильном порядке, без WARN и ERROR; окно закрыто штатно, код выхода 0. Windows CI на этом commit — success. Первый прогон на том же commit завершился FAIL из-за ошибки сценария проверки, не кода: после `cargo test` исполняемый файл пересобирался без `tauri/custom-protocol`; исправленный сценарий повторно собирает приложение со встроенным frontend перед запуском. Последующий коммит меняет только эту запись; повторная ручная проверка на нём не проводилась.

## 2026-11-12 — Issue #10 (MM-5A): настройки, `enabled`, автозапуск, готовность, недоступная конфигурация

Объём — текст #10 (только MM-5A; MM-5B — #21). Решения — ADR-015 (новый) и дополнение ADR-012. ADR-014 — только согласованная минимальная правка (решение пользователя, коммит `66aef06`): строка «Автозапуска модулей при старте пока нет — это #10» заменена указанием, что автозапуск реализован в MM-5A (#10) и описан в ADR-015; другие положения ADR-014 не менялись. Новых зависимостей и features нет, `Cargo.toml` и `Cargo.lock` не менялись (`serde_json = "1"` уже объявлен).

### Что сделано
- `modules/config.rs` (новый): `ModuleConfig`, `StoreError`, трейт `ModuleConfigStore` (`load`, атомарный `save_batch`), `InMemoryConfigStore`; общие проверки настроек (глубина, объект, размер, ключи-секреты).
- `modules/contract.rs`: `ModuleStatus.enabled: Option<bool>`, `ModuleState::ConfigUnavailable`, `FailurePhase::Settings`, `BlockReason::DependencyConfigUnavailable`, расширенный инвариант; методы фабрики `default_settings` / `validate_settings`; `ModuleError::InvalidSettings`.
- `modules/plan.rs`: правила для неизвестного решения (`None`).
- `modules/context.rs`: настройки экземпляра (`ModuleContext::settings()`).
- `modules/manager.rs`: снимок `ModulesSnapshot` (`ready`, статусы, настройки, `restart_required`), `is_ready`, `NotReady`, `ManagerReady`; загрузка конфигурации и автозапуск; реакция на ошибку `load`; запись решений планов одним пакетом; `get_settings` / `update_settings`; изоляция методов фабрики; выход по сигналу раньше очереди, режим выхода во время подготовки, точки проверки в каскаде сбоя, `debug_assert` «в режиме выхода статусы меняет только `shutdown_all`». Исправления PR #20 (D1, D2, L1) сохранены.
- `events/types.rs`: `SettingsChanged { id, restart_required }`, `ManagerReady`.
- `lib.rs`: менеджер создаётся с `InMemoryConfigStore`.
- Тесты: `modules/settings_tests.rs` (новый), общий harness и тестовое хранилище с отказами — в `modules/testing.rs`; тест MM-4 «при старте ни один модуль не запускается» заменён тестом автозапуска.
- Документация: ADR-015, ADR-012, `ARCHITECTURE.md`, эта запись.

### Проверки в облачном Linux
- `cargo fmt --check`, `cargo clippy --locked --all-targets -- -D warnings`, `cargo test --locked` (181 юнит-тест + 3 интеграционных), `RUSTDOCFLAGS="-D warnings" cargo doc --no-deps --locked` — без ошибок и предупреждений; прогоны повторялись без сбоев.
- Мутационная проверка — 17 мутаций, результат в описании PR.

### Проверка на Windows
**Выполнена пользователем 2026-11-13: OVERALL PASS** на commit `c026b0e` (`c026b0eaf6aeeb102522622335142a122f81a28b`), сценарий `check-mm5a.ps1` (отпечаток `b5aeaf22…8699`): все 12 пунктов, 190/190 тестов, 13 контрольных строк журнала по одному разу в правильном порядке, без WARN и ERROR, код выхода 0. Windows CI на этом commit — success. Последующий коммит меняет только эту запись; повторная ручная проверка на нём не проводилась.

## 2026-11-10 — Issue #9 (PR #20): исправления D1, D2, L1 до слияния

Исправления обязательны до слияния PR #20 (решение пользователя 2026-11-10). Технический план согласован пользователем: `claude/PR20_FIX_PLAN.md`, редакция 3 (документ проекта Claude, не репозитория). Архитектурные контракты, публичный API, статусы, тексты, таблица сроков ADR-014 и семантика прерывания `initialize` / `start` не менялись. Новых зависимостей и features нет.

### Что исправлено
- **D1 — паника или зависание `Drop` в задаче менеджера** (`manager.rs`). Раньше экземпляр удалялся в задаче менеджера в четырёх местах: после `stop`, после ошибки вызова, при принудительном завершении и в конце цикла. Паника `Drop` раскручивала менеджер, зависание останавливало его. Теперь:
  - экземпляр удаляется на пуле блокирующих потоков (`spawn_blocking`); ожидание — остаток того же `STOP_TIMEOUT`, что и у `stop` (после ошибки `initialize` / `start` — `STOP_TIMEOUT`), не позже общего срока выхода;
  - паника или срок удаления после успешного `stop` → `Failed { Stop }` с прежними текстами; причину различает журнал (`call = "drop"`); в статусе остаётся первая ошибка: `stop`, удаление, прерванные задачи;
  - при ошибке `initialize` / `start` — порядок решения 7: `Failed { phase }` → отмена токена → удаление → ожидание задач; зависший `Drop` не задерживает `Failed`. В первой версии PR #20 экземпляр на этом пути удалялся раньше `Failed` (уточнение к решению 7 записи #9 ниже);
  - удаления, которые менеджер не дождался, не прерываются (это невозможно), их результат не читается; ещё не завершившиеся к концу `shutdown_all` перечисляются в журнале (`warn`) до ответа на выход.
- **D2 — сбои фоновых задач после запроса выхода** (`manager.rs`, `context.rs`). Раньше отчёт, прочитанный после запроса выхода, запускал `Failed { Run }`, остановку и каскад, а отчёты, пришедшие во время остановки модулей, удалялись вместе с очередью. Теперь:
  - после запроса выхода отчёт только пишется в журнал: `warn` — экземпляр работал на момент выхода, `debug` — уже остановлен; текст ошибки сохраняется; статус не меняется, итог даёт остановка в `shutdown_all`;
  - после остановки модулей менеджер разбирает очередь (порядок — L1 ниже): отчёты — в журнал, команды — `ShutDown`, `HealthCheckEnded` — без действий и без записи, повторный запрос выхода — `ShutDown` после строки о завершении, до ответа;
  - отчёт, который уже нельзя отправить менеджеру, супервизор пишет в журнал сам (`warn`).
- **L1 — `module manager stopped` после ответа** (`manager.rs`). Строка пишется до ответа на `Shutdown`; после ответа менеджер ничего не пишет, не публикует и не выполняет. Для теста — точка перехвата `#[cfg(test)]` сразу после ответа (как в `events::bus`).
- **Порядок завершения менеджера — вариант B** (ревью реализации, решение пользователя 2026-11-10): разбор очереди без закрытия (`try_recv`) → `module manager stopped` → `close()` и разбор остатка (`recv` до `None`) → освобождение повторных запросов выхода → ответ. Причина: запрос, нашедший очередь закрытой, сразу получает `ShutDown`. В первом варианте исправления очередь закрывалась до строки о завершении, и запасной путь `RunEvent::Exit` (`restart` из другого потока или завершение сеанса Windows во время начатой остановки) мог получить `ShutDown`, вызвать `flush_logs()` и потерять строку. Теперь закрытие идёт после строки.
- **Тестовая заглушка** (`testing.rs`): поведение `Drop` (обычное, паника, блокировка до сигнала теста, не дольше 30 с), счётчик завершённых удалений, число живых фоновых задач в момент удаления.
- **Документация:** ADR-014 (изоляция удаления, примечание к таблице сроков, порядок остановки и ошибок запуска, исключение для режима выхода, разбор очереди, пределы удаления; расхождения Н2–Н5 устранены), `ARCHITECTURE.md`, doc-комментарии `Module`, `ModuleContext::spawn`, менеджера. Н1 (фраза о прерванной `health_check`) не менялась — отдельное решение.

### Тесты
14 новых тестов менеджера (49 вместо 35); все 35 тестов MM-4 проходят без изменения ожиданий (проверено по именам из исходной версии). Тест порядка выхода MM-4 дополнен проверкой журнала (его тело обёрнуто в перехват журнала, ожидания прежние). Перехват журнала в тестах теперь включает уровень `debug`.

| Критерий | Тест |
|---|---|
| паника `Drop` после `stop` → `Failed { Stop }`, менеджер работает, выход доводится | `a_panicking_drop_after_stop_fails_the_stop_and_the_manager_keeps_working` |
| ошибка `initialize` / `stop` + паника `Drop`: в статусе первопричина | `a_panicking_drop_after_a_failed_initialize_keeps_the_root_cause` |
| зависший `Drop` не задерживает `Failed { Initialize }` (решение 7) | `a_blocked_drop_after_a_failed_initialize_does_not_delay_the_failed_status` |
| паника `Drop` принудительно завершённого модуля не мешает выходу | `a_panicking_drop_of_a_terminated_module_does_not_stop_the_exit` |
| паника `Drop` в прерванном вызове (MM-4) | `a_panicking_drop_of_an_aborted_call_does_not_affect_the_manager` |
| `Drop` не завершился в срок: `Failed { Stop, TIMED_OUT }`, выход идёт дальше (реальное время) | `a_drop_that_does_not_return_in_time_fails_the_stop_and_the_exit_goes_on` |
| фактический порядок MM-4: удаление до ожидания задач | `the_instance_is_dropped_before_its_tasks_are_waited_for` |
| отчёт в очереди после запроса выхода — только `warn` | `a_queued_failure_report_is_not_handled_after_the_exit_request` |
| отчёт остановленного экземпляра — `debug` с текстом | `a_report_of_a_stopped_instance_is_logged_by_its_level` |
| сообщения во время `shutdown_all` ничего не запускают | `messages_arriving_during_shutdown_all_start_nothing` |
| недоставленный отчёт пишет супервизор | `a_failure_that_cannot_be_reported_is_logged` |
| повторный выход: строка о завершении → освобождение → ответ; `shutdown_all` один раз | `a_repeated_shutdown_is_released_after_the_end_is_logged` |
| запрос после закрытия очереди — `ShutDown` после строки о завершении (вариант B) | `a_request_that_finds_the_queue_closed_fails_after_the_end_is_logged` |
| строка о завершении — до ответа, после ответа ничего | `the_manager_logs_its_end_before_replying` |

**Проверка, что тесты ловят дефекты.** На коде до исправлений падают тесты D1 (5 из 7; тесты порядка MM-4 и прерванного вызова — регрессионные и проходят на обеих версиях) и D2 (3 из 3). Мутации обработчика выхода:

| Мутация | Ловит |
|---|---|
| строка о завершении после ответа | `the_manager_logs_its_end_before_replying` |
| без разбора очереди | `messages_arriving_during_shutdown_all_start_nothing`, `the_manager_logs_its_end_before_replying`, дополненный тест порядка выхода MM-4 |
| повторный запрос отпущен во время разбора (до строки) | `a_repeated_shutdown_is_released_after_the_end_is_logged` |
| повторный запрос отпущен после ответа | `a_repeated_shutdown_is_released_after_the_end_is_logged` |
| прежний порядок «закрыть → разобрать через `recv` → строка» | `a_request_that_finds_the_queue_closed_fails_after_the_end_is_logged` |
| отчёт после запроса выхода пишется уровнем `ERROR` | `a_queued_failure_report_is_not_handled_after_the_exit_request` |

Как наблюдается порядок на однопоточном runtime:
- запросы выхода в тесте повторного выхода опрашиваются вручную с waker'ом (`std::task::Wake`), который пишет метку в журнал: отправка или удаление `oneshot::Sender` будит получателя сразу, в потоке менеджера;
- в тесте варианта B 200 команд в очереди заставляют прежний разбор через `recv` уступить управление по бюджету tokio (128), а поздний запрос будится последним `StatusChanged`;
- новых зависимостей и features нет.

Не различается однопоточным тестом: вариант «закрыть раньше строки, но разбирать через `try_recv`» (без уступки управления); порядок обеспечен кодом.

**Найдено при ревью и исправлено в тестах.**
- В тесте отчёта в очереди после запроса выхода проверка `!logs.contains("background task failed\"")` была пустой: такой подстроки в журнале не бывает. Теперь тест проверяет, что нет строки уровня `ERROR` с `background task failed`; мутация «`ERROR` вместо `WARN`» ловится.
- Прежний тест повторного выхода порядок освобождения не различал; заменён тестом с маркирующими waker'ами.

**Найдено и исправлено в тестах.** На одном ядре тест отчёта остановленного экземпляра падал: рестарт теперь ждёт удаления старого экземпляра на пуле блокирующих потоков, а `wait_until` уступал управление быстрее, чем ОС давала время потоку пула. Для этого теста добавлено ожидание, дающее потокам пула реальное время.

**Стабильность** (облачный Linux, все unit-тесты, итоговая версия): 30 прогонов параллельно, 10 в один поток, 10 на одном ядре, 10 на двух ядрах — без сбоев.

### Проверки в облачном Linux
| Проверка | Результат |
|---|---|
| `cargo fmt --check` | OK |
| `cargo clippy --locked --all-targets -- -D warnings` | OK |
| `cargo test --locked` | 127 тестов OK (124 unit, 3 интеграционных) |
| `cargo doc --no-deps --document-private-items` с `-D warnings` | OK |
| `npm run build` | OK |
| Smoke-тест под Xvfb + openbox (Linux, **не Windows**) | окно закрыто штатно (`wmctrl -c`), код выхода 0. Лог: `file logging enabled` → `ATLAS starting` → `module manager started modules=0` → `exit requested: stopping modules` → `stopping modules: the application is exiting modules=0` → `modules stopped for exit stopped=0 failed=0` → `module manager stopped` → `exit requested` → `ATLAS exiting` → `event bus closed` |

### Проверка на Windows
**Не выполнена.** Windows CI на новом HEAD, сценарий проверки v3 и ручная проверка пользователем — после отдельного разрешения; до них слияние PR #20 невозможно.

### Ограничения
- Зависший `Drop` срок не прерывает: поток пула занят до конца `Drop` или до выхода процесса; освобождение ресурсов к ответу на выход не гарантируется.
- Если `stop` израсходовал почти весь срок, даже быстрый `Drop` получит `TIMED_OUT`; после общего срока выхода удаление не ждётся (`SHUTDOWN_DEADLINE`).
- Вариант B: отчёт о сбое, пришедший около момента закрытия очереди (между разбором без закрытия и `close()`), пишется после `module manager stopped`, но до ответа. Если запасной путь `RunEvent::Exit` в этот момент уже получил `ShutDown` на запрос, отправленный после закрытия, и сбрасывает журнал, эта строка может потеряться. Строка о завершении и всё, что пришло до неё, не теряются.
- `restart` из главного потока (Tauri `process::restart`) не даёт `RunEvent` и обходит остановку модулей — существующий пробел MM-4, вне D1–L1; в коде приложения `restart` не вызывается.
- Строки супервизора и panic hook после `flush_logs()` теряются (ограничение журнала MM-1).

---

## 2026-11-09 — Issue #9: MM-4 — жизненный цикл модулей, изоляция сбоев, выход

Менеджер жизненного цикла: `src-tauri/src/modules/{contract,context,manager}.rs`. Решение — ADR-014; описание — раздел «Module Manager» и «Завершение приложения» в `ARCHITECTURE.md`.

### Что сделано
- `contract.rs`:
  - трейты `Module` (`initialize` / `start` / `stop` / `health_check`) и `ModuleFactory`;
  - `Health`, `ModuleFailure`;
  - `ModuleStatus::is_consistent()` — проверка инварианта (решение 23).
- `context.rs`: `ModuleContext` — подписка на шину, токен отмены, фоновые задачи под надзором (`TaskTracker` + `CancellationToken`).
- `manager.rs`:
  - actor с командами по `mpsc` и ответами по `oneshot`, снимок статусов в `watch` (только чтение);
  - выполнение планов, изоляция вызовов, каскад `Blocked`, health по запросу;
  - выход с общим таймаутом, таймауты как именованные константы, тексты для пользователя.
- `events/types.rs`: событие `ModuleEvent::HealthChanged`.
- `app/state.rs`, `lib.rs`: менеджер создаётся в `setup` (модули не запускаются). Выход идёт в порядке решения 28: первый `ExitRequested` откладывает выход и останавливает модули, повторный проходит, затем на `Exit` вызываются `close_events()` и `flush_logs()`.
- Прочее: `clock.rs` (общий `unix_time_ms` для шины и менеджера), `ModuleGraph: Default` (пустой граф для некорректного каталога), `modules::catalog()` (пока пуст).
- CI: шаг, запрещающий `panic = "abort"` в `src-tauri/Cargo.toml`. Проверен локально: чистый файл — успех, `panic = "abort"` и `panic='abort'` — ошибка.

### Решения, которых нет в тексте #9 (приняты пользователем 2026-11-09 по ревью PR #20)
Записаны в ADR-014 («Принятые решения») и как решение 29 в #13. Нумерация совпадает с описанием PR.
1. **`async-trait` не добавлен**: используются ручные `Pin<Box<dyn Future + Send>>` — вариант, предусмотренный #9.
2. **`macros` не подключён** (решение 27): вместо `select!` используется `CancellationToken::run_until_cancelled`.
3. **`Module: Send + Sync`**: future от `health_check(&self)` должен быть `Send`.
4. **Проверка health без ответа держит экземпляр.** Экземпляр остаётся у проверки и не теряется, состояние не меняется. Новая проверка не запускается. Поздний ответ возвращает экземпляр, поздняя паника → `Failed { HealthCheck }` с каскадом. При остановке менеджер ждёт проверку в пределах таймаута `stop`; если ответа нет — модуль останавливается без вызова `stop` (`Failed { Stop }`).
5. **`HealthChanged`** публикуется только при изменении значения.
6. **`stop` не вызывается** после неудачных `initialize` / `start`: экземпляр не запускался. Его фоновые задачи отменяются и прерываются менеджером.
   - **Уточнение пользователя:** модуль сам освобождает частично выделенные ресурсы до возврата ошибки, а удаление экземпляра не должно оставлять ресурсов. Это записано в контракте `Module` (`contract.rs`) и в ADR-014.
7. **`Failed` выставляется сразу** при обнаружении сбоя, освобождение ресурсов идёт после. Для сбоев во время работы это порядок из #9; для остальных сбоев — тот же. *Уточнение 2026-11-10:* при ошибке `initialize` / `start` экземпляр в этой версии удалялся раньше `Failed`; исправлено в D1 (запись выше).
8. **Запрос выхода** прерывает идущие `initialize` / `start` / `health` сразу. Оставшиеся шаги плана пропускаются (`interrupted`). После запроса `apply` и `check_health` возвращают `ShutDown`.
9. **Двухфазный выход**: `ExitRequested` + `prevent_exit` + повторный `exit()`; запасной путь в `RunEvent::Exit`.
10. **Тексты для пользователя** написаны по-русски, как «проверка не ответила» в #9, и собраны в `manager::text`. Ошибка, которую вернул сам модуль, показывается как есть: контракт `ModuleFailure` требует, чтобы текст был безопасным для показа.
11. **Некорректный каталог**: приложение работает без модулей. Встроенный каталог проверяется тестом.
    - **Уточнение пользователя:** ошибка обязательно пишется в лог на уровне `error` вместе с причиной, молчаливого игнорирования нет. Это проверяет тест `an_invalid_catalog_is_logged_and_leaves_the_manager_without_modules`. Мутационная проверка: без записи в лог и с уровнем `warn` тест падает.
12. **Значения таймаутов** и их обоснование — в ADR-014.

Ограничение таймаутов записано явно — в контракте `Module`, в ADR-014 и в `ARCHITECTURE.md`. Асинхронный таймаут прерывает вызов только там, где тот уступает управление. Блокирующий нативный код так прервать нельзя, поэтому модуль выносит его в отдельный поток.

### Зависимости
| Крейт | Версия | Features | Лицензия | Зачем |
|---|---|---|---|---|
| `tokio` | 1.54.1 | добавлены `rt`, `time`; в `[dev-dependencies]` — `rt`, `time`, `test-util` | MIT | задача на каждый вызов модуля, таймауты; замороженное время в тестах |
| `tokio-util` | 0.7.20 (уже в `Cargo.lock`) | `rt` | MIT | `CancellationToken`, `TaskTracker` |

Новых пакетов в `Cargo.lock` нет. Изменились только связи: у `atlas` появился `tokio-util`, у `tokio-util` — `futures-util`, который уже был в `Cargo.lock`. `async-trait` и `tokio-macros` не добавлены.

### Тесты
35 тестов менеджера на `FakeModule` (`testing.rs`): поведение каждой фазы задаётся сценарием, счётчики ведутся для экземпляров и вызовов.
- **Время.** Тесты идут на однопоточном runtime с замороженным временем: таймауты истекают мгновенно и детерминированно, независимо от скорости машины.
- **Проверка каждого события.** Каждое событие проверяется на инвариант и на непрерывность: `previous` должен совпадать с прошлым `current` того же модуля. Снимок проверяется на совпадение с опубликованными событиями.

| Требование пользователя | Тесты |
|---|---|
| Одновременные команды | `concurrent_commands_are_handled_one_after_another`, `a_failure_report_waits_for_the_command_in_progress` |
| Отключение модуля с зависимыми | `disable_with_dependents_stops_them_in_reverse_order_and_disables_them` |
| Сбой при запуске | `initialize_and_start_failures_fail_the_module_with_the_phase` (ошибка, паника, таймаут × 2 фазы), `a_failure_in_the_middle_of_a_plan_blocks_the_rest_without_retries` |
| Сбой при остановке | `a_failed_stop_does_not_prevent_stopping_the_others`, `a_module_whose_stop_fails_during_restart_is_not_started_again`, `background_tasks_that_ignore_cancellation_are_aborted` |
| Восстановление после ошибки | `recover_is_confirmed_even_alone_and_restarts_blocked_dependents_in_order`, `nothing_restarts_on_its_own` |
| Зависший модуль при выходе | `shutdown_stops_modules_in_reverse_order_within_the_overall_timeout`, `at_the_exit_deadline_the_modules_left_are_terminated`, `exit_interrupts_an_initialize_in_progress`, `exit_skips_the_rest_of_a_plan_in_progress` |
| Нет событий после `close_events()` | `exit_order_stops_modules_before_the_bus_closes_and_nothing_follows` |
| Инвариант после каждого перехода | проверка в каждом тесте, `the_status_invariant_holds_through_a_long_scenario`, `status_consistency_invariant` |

**Мутационная проверка.** 17 намеренных поломок менеджера и контекста, все 17 обнаружены. Среди них:
- снимок не обновляется;
- зависимые останавливаются в прямом порядке;
- нет каскада после сбоя;
- повторный запуск упавшего модуля;
- не ответившая проверка health теряет экземпляр;
- остановка не ограничена сроком выхода;
- модули не завершаются принудительно по сроку;
- менеджер работает после команды выхода;
- принимаются отчёты остановленного экземпляра;
- нет отмены после неудачного запуска;
- `disable` скрывает `Failed { Stop }`;
- нет прерывания `initialize` или плана при выходе;
- нет `abort` у задач;
- заблокированный модуль выключается (нарушение инварианта).

Две поломки сначала выжили: повторный запуск после неудачной остановки при `restart` и выполнение плана после запроса выхода. Для них добавлены тесты.

**Найдено при самопроверке и исправлено в коде.** При `restart` Tauri не позволяет отложить выход, и модули останавливает запасной путь в `RunEvent::Exit`. Фоновая остановка, закончив, запрашивала бы выход ещё раз. На уже завершающемся цикле событий Tauri обрабатывает такой запрос через `std::process::exit`, и процесс мог закончиться раньше сброса логов. Теперь у выхода есть фаза `Exiting`: после начала `Exit` фоновая остановка выход не запрашивает (тест `an_exit_that_could_not_wait_stops_the_modules_itself`).

**Найдено и исправлено в тестах.** Тест «детали паники — только в лог» иногда не видел записей лога при параллельном запуске. Причина — кеш интереса `tracing` к местам логирования. Он общий для процесса: пока зарегистрирован один подписчик, интерес нового места вычисляется по подписчику того потока, который первым до него дошёл. Параллельный тест без подписчика кешировал «не интересно», и подписчик теста, заданный для его потока (`set_default`), этих записей не получал. Теперь в бинаре unit-тестов один глобальный подписчик с буфером на поток.

**Стабильность** (облачный Linux): без сбоев прошли 100 прогонов тестов модулей, 50 прогонов всех unit-тестов, 30 — на одном ядре, 20 — в один поток.

### Временное разрешение неиспользуемого кода
`#[cfg_attr(not(test), allow(dead_code))]` на `mod modules;` и `mod events;` остаётся до #11 (решение 22). В тестовой сборке разрешение не действует.

### Проверки в облачном Linux
| Проверка | Результат |
|---|---|
| `cargo fmt --check` | OK |
| `cargo clippy --locked --all-targets -- -D warnings` | OK (в том числе тестовая сборка) |
| `cargo test --locked` | 113 тестов OK; 40 новых: 35 в `modules::manager_tests`, 2 в `contract`, 3 в `app::state`. Тест каталога после ревью дополнен проверкой лога |
| `cargo doc --no-deps --document-private-items` с `-D warnings` | OK |
| `npm run build` | OK |
| Smoke-тест под Xvfb (Linux, **не Windows**) | окно открывается и закрывается, код выхода 0. Лог в порядке решения 28: `module manager started modules=0` → `exit requested: stopping modules` → `modules stopped for exit stopped=0 failed=0` → `module manager stopped` → `exit requested` → `ATLAS exiting` → `event bus closed` |

### Проверка на Windows
Критерий #9: «приложение запускается и закрывается; в логе есть старт и остановка менеджера (модулей пока нет)». По решению пользователя ручная проверка на Windows **обязательна до слияния PR #20**. Она ещё **не выполнена**; Claude не может её провести. Сценарий проверки (PowerShell) приложен к PR #20.

Что проверить:
- в `%LOCALAPPDATA%\com.inlerno.atlas\logs` есть строка `module manager started modules=0`;
- после закрытия окна — строки `exit requested: stopping modules`, `modules stopped for exit stopped=0 failed=0`, `module manager stopped`, `exit requested`, `ATLAS exiting`, `event bus closed`;
- процесс завершается без задержки.

## 2026-11-09 — Issue #8: MM-3 — центральная шина событий

Центральная типизированная шина уведомлений: `src-tauri/src/events/{mod,types,bus}.rs`. Решение — ADR-013 (включает решения 24 и 25 из #13); описание — раздел «Event Bus» в `ARCHITECTURE.md`.

### Что сделано
- `types.rs`: `EventEnvelope { seq, at_unix_ms, source, event }`, `EventSource::Core`, `AppEvent::Module(ModuleEvent::StatusChanged { id, previous, current })`.
- `bus.rs`:
  - `EventBus` — клонируемый handle: `new(capacity)`, `publish(event) -> Result<seq, BusClosed>`, `subscribe()`, `close()`;
  - `Subscriber::recv()` → `Received::Event` / `Lagged { missed }` / `Closed`.
- `AppState` хранит шину. На `RunEvent::Exit` шина закрывается (`close_events`), затем сбрасывается лог — строка `event bus closed` попадает в файл.

### Уточнения в рамках #8 (приняты пользователем 2026-11-09 по ревью PR #17)
Зафиксированы в ADR-013 и в решении 27 в #13.

- **`EventSource::Module(ModuleId)` не добавлен.** Его отправитель — публикация модулями, а она вне скоупа #8 (впервые в #12). Без отправителя вариант не создаётся нигде, и тестовая сборка не проходит `clippy -D warnings`. Обойти это можно только искусственным тестом или точечным `allow`. Поэтому вариант добавляется вместе с отправителем — по тому же правилу, что и варианты событий (решение 5 в #13). Поле `source` и правило «источник проставляет ядро» действуют уже сейчас.
- **Явное закрытие `close()`.** `App::run` завершает процесс через `std::process::exit`, поэтому handle шины в `AppState` никогда не удаляется. Без явного закрытия подписчики не получили бы `Closed`.
- **Ёмкость — только степень двойки до 4096.** `tokio` 1.54.1 округляет ёмкость вверх до степени двойки (так сказано в его документации). Поэтому другие значения отклоняются, а не округляются молча. Неверное значение — ошибка в коде и вызывает панику при создании. Для `DEFAULT_CAPACITY` корректность проверяется при компиляции, поэтому `setup` паниковать не может.
- **`macros` не подключён:** зависимости не добавляются только ради удобства тестов. Тесты запускают futures на `tokio::runtime::Builder::new_current_thread()` (feature `rt`), поэтому `tokio-macros` в `Cargo.lock` не появился.
- В однопоточных тестах сообщение уже должно ждать подписчика: тест опрашивает `recv` один раз и падает, а не зависает.

### Детерминированная проверка порядка (по ревью PR #17)
Первая версия проверяла одновременную публикацию только стресс-тестом и ловила нарушение порядка не в каждом запуске (27–29 из 30). По запросу пользователя добавлены тесты, которые воспроизводят нужное чередование потоков синхронизацией, а не ждут случайной гонки. Архитектура шины не менялась.
- **Точки перехвата** — модуль `test_hooks` в `bus.rs`, компилируется только в тестовой сборке (`#[cfg(test)]`); в приложении их нет. Хуки задаются для отдельного потока (`thread_local!`), поэтому параллельные тесты друг другу не мешают:
  - `BEFORE_SEND` — вызывается в `publish`, когда у события уже есть `seq`, но оно ещё не отправлено (блокировка шины удерживается). Тест останавливает в этой точке публикующий поток;
  - `BEFORE_WAIT` — вызывается, когда поток собирается ждать блокировку шины, занятую другим потоком. Так тест точно знает, что поток ждёт, и не угадывает это по времени.
- **Тесты:**
  - `overlapping_publications_are_delivered_in_seq_order` — A получил `seq` 1 и остановлен перед отправкой; B и C начинают публикацию и оба обязаны ждать; после продолжения A три подписчика получают события строго в порядке `seq`, и `seq` каждого события совпадает с числом, которое вернул его `publish`;
  - `close_waits_for_a_publication_in_progress` — `close` во время публикации ждёт её; событие доставляется до `Closed`;
  - `subscription_during_a_publication_starts_after_it` — `subscribe` во время публикации ждёт её; новый подписчик получает только следующие события.
- Стресс-тесты (8 потоков × 400 событий; закрытие при гонке) сохранены как дополнительная проверка случайных чередований.
- В документацию API (`bus.rs`, ADR-013, `ARCHITECTURE.md`) добавлено **требование к использованию**: waker задачи, ожидающей `recv`, не должен синхронно вызывать шину — подписчики пробуждаются под блокировкой шины.

### Зависимости
| Крейт | Версия | Features | Лицензия |
|---|---|---|---|
| `tokio` | 1.54.1 — та же, что уже в `Cargo.lock` через Tauri | `sync`; в `[dev-dependencies]` — `rt` | MIT |

Новых пакетов в `Cargo.lock` нет: в список зависимостей пакета `atlas` добавилась одна строка `"tokio"`.

### Временное разрешение неиспользуемого кода
`#[cfg_attr(not(test), allow(dead_code))]` на `mod events;` с `TODO(#11)` — по решению 22 в #13. В тестовой сборке разрешение не действует, и все типы, варианты и поля используются тестами. Снимается в #11.

### Мутационная проверка тестов (облачный Linux)
Каждую мутацию вносили во временную копию `bus.rs`, после проверки исходный файл восстанавливался.

| Мутация | Результат |
|---|---|
| Событие отправляется после снятия блокировки (`seq` под блокировкой) | **обнаружена детерминированно**: каждый из трёх детерминированных тестов падал в 30 из 30 запусков — и на 2 ядрах, и на одном ядре (`taskset -c 0`). Стресс-тесты на 2 ядрах ловили её не в каждом запуске (26 и 20 из 30 у двух стресс-тестов), на одном ядре — ни разу |
| `close()` отклоняет публикацию, но не закрывает канал | обнаружена четырьмя тестами, без зависания |
| `Lagged { missed + 1 }` | обнаружена двумя тестами |
| Принимается любая ненулевая ёмкость | обнаружена |
| Отравленная блокировка не восстанавливается | обнаружена |
| У шины есть собственный получатель (события без подписчиков хранятся в буфере) | не обнаружена: через API поведение то же — поздний подписчик их не получает, объём буфера ограничен |

Без мутаций — без сбоев: 200 прогонов тестов шины, 30 прогонов всех unit-тестов, 30 прогонов в один поток (`--test-threads=1`), 50 прогонов на одном ядре.

### Проверки в облачном Linux
| Проверка | Результат |
|---|---|
| `cargo fmt --check` | OK |
| `cargo clippy --locked --all-targets -- -D warnings` | OK (в том числе тестовая сборка) |
| `cargo test --locked` | 73 теста OK; новых 16: 15 в `events::bus` (из них 3 детерминированных теста порядка), 1 в `app::state` |
| `cargo doc --no-deps --document-private-items` с `-D warnings` | OK |
| `npm run build` | OK |
| Smoke-тест под Xvfb (Linux, **не Windows**) | окно открывается и закрывается, код выхода 0; в файле лога: `exit requested` → `ATLAS exiting` → `event bus closed last_seq=0 subscribers=0` |

Windows: по критериям #8 достаточно зелёного CI. Видимое изменение поведения одно — строка `event bus closed` в логе при выходе.

## 2026-11-09 — Issue #7: MM-2 — статусы, граф зависимостей, планы изменений

Чистая логика без async и без runtime: `src-tauri/src/modules/{mod,contract,graph,plan}.rs`. Решения — ADR-011, ADR-012; описание — раздел «Module Manager» в `ARCHITECTURE.md`. Новых зависимостей нет.

### Что сделано
- `contract.rs`:
  - `ModuleId` с проверкой формата `domain.name`;
  - `ModuleDescriptor`;
  - `ModuleStatus { enabled, state }`;
  - `ModuleState`, `FailurePhase`, `BlockReason`;
  - `ModuleError`.
  - `Module`, `ModuleFactory` и `Health` не определены — это #9.
- `graph.rs`: проверка каталога (повторяющиеся ID, неизвестная зависимость, зависимость от себя, цикл с путём), детерминированный топологический порядок запуска и строго обратный порядок остановки, транзитивные зависимости и зависимые.
- `plan.rs`:
  - `enable` / `disable` / `recover` / `restart` → `ChangePlan { action, target, affected, steps, requires_confirmation, blockers }`;
  - `verify` → `Approved` / `NotApplicable` / `ConfirmationRequired` / `ImpactChanged`;
  - `expected_statuses` — итоговые статусы при успешном выполнении плана.

### Уточнения в рамках #7
- `recover` запускает заблокированных зависимых, у которых `by` входит в восстанавливаемые **этим планом** модули: цель и включаемые ею зависимости. Для основного случая (упала сама цель) это ровно формулировка #7. Расширение нужно, потому что `by` — первопричина: при `recover` модуля, заблокированного выключенной зависимостью X, его зависимые с `Blocked { by: X }` тоже разблокируются. Подтверждение обязательно, автоматики нет.
- Зависимость в переходном состоянии (`Initializing`, `Starting`, `Stopping`) блокирует план так же, как `Failed`/`Blocked`.
- `recover` модуля с `enabled = false` (отключение, при котором остановка не удалась: `Failed { phase: Stop }`) включает его заново.
- У неприменимого плана `steps` и `affected` пусты, чтобы его нельзя было выполнить по ошибке. `verify` проверяет в порядке: `NotApplicable` → `ConfirmationRequired` → `ImpactChanged` → `Approved`.
- Действие, неприменимое к текущему статусу цели (например, `enable` включённого модуля), — ошибка `ActionNotApplicable`, а не план.

### Временное разрешение неиспользуемого кода
`#[cfg_attr(not(test), allow(dead_code))]` на `mod modules;` с `TODO(#11)` — по согласованному плану (решение 22 в #13): у кода пока нет потребителей вне тестов. В тестовой сборке разрешение не действует, поэтому все варианты и методы покрыты тестами. Снимается в #11.

### Проверки в облачном Linux
| Проверка | Результат |
|---|---|
| `cargo fmt --check` | OK |
| `cargo clippy --locked --all-targets -- -D warnings` | OK (в том числе тестовая сборка) |
| `cargo test --locked` | 57 тестов OK, из них 43 новых в `modules` |
| `npm run build` | OK |

Windows: поведение приложения не меняется (модули нигде не используются), достаточно зелёного CI — по критериям #7.

## 2026-11-09 — Issue #6: ядро — модель ошибок, логирование, состояние приложения

### Решения (согласованы пользователем)
- **Fallback логирования.** Если файловый лог недоступен, приложение пишет только в stdout с предупреждением и продолжает работать. Сбой файлового логирования не останавливает приложение; `setup` никогда не возвращает ошибку (иначе Tauri паникует).
- **Ротация.** Новый файл раз в сутки, хранятся последние **7** файлов (`MAX_LOG_FILES`, включая текущий); старые удаляются автоматически.
  - Удаление выполняет `tracing-appender` 0.2.5: при создании appender'а (старт приложения) и при каждой смене дня. Удаляются только обычные файлы с префиксом `atlas` и суффиксом `log`, самые старые по времени создания.
  - Это не только заявлено: тест `rolling_appender_keeps_at_most_max_log_files` (10 старых файлов → ровно 7, посторонние файлы не тронуты) **падает**, если убрать `.max_log_files(...)` (проверено мутацией: `left: 11, right: 7`).
- **Путь к логам на Windows:** `%LOCALAPPDATA%\com.inlerno.atlas\logs\atlas.YYYY-MM-DD.log`. Дата в имени и момент ротации — по **UTC** (`tracing-appender`), для Калининграда это 02:00.
- **Сброс буфера при выходе.** `tauri::App::run` завершает процесс через `std::process::exit`, деструкторы управляемого состояния не вызываются. Поэтому guard логов хранится в `AppState` и явно сбрасывается в `flush_logs()` на `RunEvent::Exit`. `flush_logs()` идемпотентен, переживает отравленный мьютекс и одновременные вызовы.
- **Фильтр уровня:** `RUST_LOG`, иначе `info`. Значение передаётся в чистую функцию; тесты не меняют окружение процесса (`std::env::set_var` — `unsafe` в Rust 2024).
- Сообщения крейта `log` (в том числе от Tauri) перенаправляются в `tracing` (feature `tracing-log`).
- Panic hook пишет панику в лог (`target: panic`) и вызывает предыдущий hook — стандартное поведение сохраняется.

### Зависимости
Прямые (features объявлены явно):

| Крейт | Версия | Лицензия |
|---|---|---|
| `thiserror` (`std`) | 2.0.21 | MIT OR Apache-2.0 |
| `tracing` (`std`, `default-features = false`) | 0.1.44 | MIT |
| `tracing-subscriber` (`std`, `registry`, `fmt`, `ansi`, `env-filter`, `tracing-log`) | 0.3.23 | MIT |
| `tracing-appender` | 0.2.5 | MIT |

Новые транзитивные пакеты в `Cargo.lock` (только добавления, версии существующих не менялись): `lazy_static` 1.5.1, `matchers` 0.2.0, `nu-ansi-term` 0.50.3, `sharded-slab` 0.1.7, `symlink` 0.1.0, `thread_local` 1.1.10, `tracing-log` 0.2.0, `valuable` 0.1.1 — все MIT или MIT/Apache-2.0.

- `tracing` объявлен с `default-features = false`: feature `attributes` (`#[instrument]`) в коде не используется. Поэтому proc-macro `tracing-attributes` 0.1.31 больше не входит в `Cargo.lock`. Других потребителей у него нет: `softbuffer` (Windows) подключает `tracing` с `default-features = false`.
- `valuable` 0.1.1 есть в `Cargo.lock`, но **не компилируется** ни для одной целевой платформы. Это опциональная зависимость `tracing-core`, которая включается только флагом `--cfg tracing_unstable`, а lockfile перечисляет все такие варианты. Лицензия MIT указана в метаданных; файла лицензии в опубликованном пакете нет.

### Проверки в облачном Linux
| Проверка | Результат |
|---|---|
| `cargo fmt --check` | OK |
| `cargo clippy --locked --all-targets -- -D warnings` | OK, без `allow(dead_code)` |
| `cargo test --locked` | 14 тестов OK: 11 unit + 3 интеграционных бинарника по одному тесту |
| `npm run build` | OK |

Изоляция тестов: глобальный panic hook и глобальный подписчик проверяются в отдельных интеграционных бинарниках (`tests/panic_hook.rs`, `tests/logging_init_file.rs`, `tests/logging_init_fallback.rs`). Cargo запускает каждый отдельным процессом, в каждом ровно один тест, поэтому параллельные unit-тесты на них не влияют.

**Smoke-тест бинарника под Xvfb + openbox (Linux, НЕ Windows):** окно ATLAS появилось; закрытие через `wmctrl -c` (`WM_DELETE_WINDOW`, как кнопка закрытия) → код выхода 0. В файле лога все записи: `file logging enabled` → `ATLAS starting` → `exit requested` → `ATLAS exiting`; ANSI-последовательностей нет.
Наблюдение: окно из конфигурации создаётся раньше, чем выполняется `setup`, поэтому сообщения, появившиеся до `setup`, в файл не попадают.

### Ограничения
- При принудительном завершении процесса (`taskkill /F`, сбой нативного кода) последние буферизованные записи могут потеряться — `RunEvent::Exit` не наступает. Окно потерь мало: рабочий поток пишет непрерывно (эксперимент: очередь в 50 000 строк сброшена за 7,6 мс).
- Сообщения, появившиеся до `setup`, в файл не попадают.
- **Fallback не виден в Windows Release.** Release-сборка использует `windows_subsystem = "windows"`, консоли нет. Поэтому в режиме fallback (только stdout) предупреждение и сами логи пользователю не видны. Показ состояния логирования в UI — задача будущей диагностики.
- **Новый файл не удалось создать после смены дня.** `tracing-appender` пишет `Couldn't create writer for logs` в stderr и продолжает писать в прежний файл; приложение не падает. Если папку логов удалили во время работы, она создаётся заново при следующем открытии файла. Старые файлы удаляются до создания нового, поэтому лимит 7 сохраняется.
- **Паника внутри форматирования лог-сообщения.** Например, паника в `Debug`-реализации значения, переданного в событие. Взаимоблокировки нет: `tracing-core` при повторном входе направляет вложенное событие в пустой диспетчер. Но наш panic hook такую панику в лог **не** записывает — её выводит в stderr предыдущий (стандартный) hook. Проверено экспериментом.
- **Сбой моста `log` → `tracing`.** `try_init()` сначала ставит глобальный подписчик, затем `LogTracer`. Если до `setup` уже установлен другой `log`-логгер, `init` вернёт ошибку уже после установки подписчика: guard файлового лога удалится, и запись в файл молча прекратится (stdout продолжит работать). В ATLAS такого логгера нет (`tauri-plugin-log` не используется), поэтому случай сейчас недостижим. Решение пользователя: в коде не исправлять, только задокументировать.
- Записи после `flush_logs()` и сверх буфера в 128 000 строк отбрасываются без паники (режим `lossy` неблокирующего writer'а). Сброс при выходе ограничен ≈1,1 с (таймауты `WorkerGuard::drop`), поэтому выход не зависает.

### Ручная проверка на Windows — ОТЛОЖЕНА
> **Статус: ОТЛОЖЕНА** — решение пользователя от 2026-11-09 (нет доступа к Windows-машине; допускается `CLAUDE.md` / ADR-010).
> Сборка, `clippy` и тесты на Windows выполняет CI (`windows-latest`). Отложены:
> - [ ] `npm run tauri dev` — окно ATLAS открывается;
> - [ ] в `%LOCALAPPDATA%\com.inlerno.atlas\logs` создан `atlas.YYYY-MM-DD.log` со строками `file logging enabled` и `ATLAS starting`;
> - [ ] после закрытия окна в файле есть `exit requested` и `ATLAS exiting`, приложение закрывается без зависания;
> - [ ] `$env:RUST_LOG="debug"; npm run tauri dev` — в логе появляются записи уровня DEBUG.

---

## 2026-11-09 — Issue #5: Windows CI

Workflow: `.github/workflows/ci.yml`, job `windows` на `windows-latest`, `timeout-minutes: 45`, `permissions: contents: read`.

Триггеры:
- `push` в `main` и в `chore/5-windows-ci` (гарантирует первый запуск, даже если в базовой ветке PR ещё нет workflow);
- `pull_request`.

| Action | Версия | SHA | Лицензия |
|---|---|---|---|
| `actions/checkout` | v7.0.1 | `3d3c42e5aac5ba805825da76410c181273ba90b1` | MIT |
| `actions/setup-node` | v7.1.0 | `949feb2413d6458794dcd2491c4babbbce0c15c1` | MIT |
| `actions/cache` | v6.1.0 | `55cc8345863c7cc4c66a329aec7e433d2d1c52a9` | MIT |

Версии взяты из тегов репозиториев actions (`git ls-remote`); SHA проверены как коммиты с `action.yml` (`runs.using: node24`). Сторонние actions не используются; Rust ставится через предустановленный `rustup`.

Шаги: `npm ci` → `npm run build` → `cargo fmt --check` → `cargo clippy --locked --all-targets -- -D warnings` → `cargo test --locked`.

Проверка в облачном Linux: `actionlint` — OK.

### Результаты прогонов (GitHub Actions, `windows-latest`)
На каждый push в `chore/5-windows-ci` запускаются два прогона: по `push` и по `pull_request` (PR #14).

| Коммит | Что проверялось | Результат | Время | Прогоны |
|---|---|---|---|---|
| `cacf089` | первый запуск (репозиторий ещё `Inlerno/A.T.L.A.S.`) | ❌ job не стартовал: `Directory 'D:\a\A.T.L.A.S.\A.T.L.A.S.' does not exist` | 4 с / 6 с | [42530799004](https://github.com/Inlerno/ATLAS/actions/runs/42530799004/job/128884320728) + PR-прогон |
| `9d5f205` | после переименования в `Inlerno/ATLAS`; холодный кэш | ✅ success | 5:01 / 4:26 | [42532858253](https://github.com/Inlerno/ATLAS/actions/runs/42532858253/job/128890704475), [42532861682](https://github.com/Inlerno/ATLAS/actions/runs/42532861682/job/128890715471) |
| `e9f321c` | временное нарушение `rustfmt` | ❌ failure (ожидаемо), `exit code 1` | 0:49 / 0:50 | [42533321819](https://github.com/Inlerno/ATLAS/actions/runs/42533321819/job/128892096671), [42533326255](https://github.com/Inlerno/ATLAS/actions/runs/42533326255/job/128892110083) |
| `904c900` | revert нарушения; тёплый кэш | ✅ success | 1:36 / 1:43 | [42533441876](https://github.com/Inlerno/ATLAS/actions/runs/42533441876/job/128892450110), [42533447296](https://github.com/Inlerno/ATLAS/actions/runs/42533447296/job/128892465759) |

Выводы:
- Проверяемые коммиты содержат head PR #2 (`85f81e6`) целиком и меняют поверх него только файлы CI и документации (GitHub compare API), то есть **код PR #2 собран, проверен `clippy` и протестирован на Windows**.
- `cargo fmt --check` на Windows-раннере проходит: `.gitattributes` с `eol=lf` работает.
- Кэш ускоряет прогон примерно в 3 раза (≈5 мин → ≈1,5 мин).
- Причина первого сбоя — точка в конце имени репозитория. Репозиторий переименован пользователем в `Inlerno/ATLAS` (2026-11-09).

Ограничение: логи шагов Actions недоступны Claude (API Actions закрыт прокси сессии); видны только итог, время и аннотации. Шаг, на котором упал прогон `e9f321c`, определён по содержанию изменения и времени (до компиляции Rust дело не дошло), а не по логу.

---

## 2026-11-08 — Issue #1: Tauri 2 + React + TypeScript scaffold

### Решения
| Параметр | Значение |
|---|---|
| `productName` / заголовок окна | `ATLAS` |
| `identifier` | `com.inlerno.atlas` (определяет `%APPDATA%\com.inlerno.atlas`; менять после первого релиза нельзя без миграции данных) |
| npm-пакет / Cargo-крейт | `atlas` / lib `atlas_lib` |
| Пакетный менеджер | npm (`package-lock.json` коммитится) |
| Целевые платформы | Windows 11 x64 — основная; Windows 10 22H2 x64 — best-effort |

### Генерация шаблона
Флаги взяты из `create-tauri-app --help` (npm-пакет `create-tauri-app@4.7.5`; сам CLI сообщил версию 4.8.0):

```powershell
npm create tauri-app@latest -- atlas --manager npm --template react-ts --identifier com.inlerno.atlas --tauri-version 2 --yes
```

Шаблон сгенерирован во временной папке и перенесён в репозиторий без `README.md` и корневого `.gitignore` (последний слит вручную).

### Отклонения от шаблона
- `productName` и заголовок окна: `atlas` → `ATLAS`.
- `Cargo.toml`: заполнены `description` и `authors`.
- `[profile.release] panic = "abort"` **удалён**: при abort паника в задаче опционального модуля завершает весь процесс, что противоречит требованию «сбой необязательного модуля не завершает приложение».
- `.gitignore`: `.vscode/` заменён на `.vscode/*` + `!.vscode/extensions.json`; добавлены `dist-ssr/`, `*.local`.
- Добавлены `.gitattributes` (LF) и `.editorconfig`.
- `Cargo.toml`: `rust-version = "1.90"` — минимальная версия Rust для графа зависимостей Tauri 2.12 (`tauri-utils`, `tauri-runtime-wry`, `tray-icon`).
- **`tauri-plugin-opener` удалён** (Rust-крейт, npm-пакет `@tauri-apps/plugin-opener`, `.plugin(...)` в `lib.rs`, разрешение `opener:default`) по итогам ревью PR #2: плагин выдавал неиспользуемое право `reveal_item_in_dir`, а JS-пакет нигде не импортировался. Плагин неявно обслуживал ссылки `target="_blank"` в демо-UI, поэтому логотипы в `App.tsx` оставлены без ссылок — иначе клик уводил бы webview на внешний сайт. Из `Cargo.lock` ушли 42 пакета его поддерева; версии остальных не менялись.
- `index.html`: заголовок `ATLAS`.

Сохранено из шаблона без изменений (кандидаты на пересмотр в следующих issue):
- демо-команда `greet` и демо-UI (удаляются в #12);
- `"csp": null` — CSP нужно задать до появления сетевых функций.

### Версии (из `npm run tauri info`)
| Пакет | Версия |
|---|---|
| tauri | 2.12.5 |
| tauri-build | 2.7.4 |
| wry / tao | 0.57.1 / 0.37.2 |
| @tauri-apps/api | 2.12.4 |
| @tauri-apps/cli | 2.12.4 |
| react / react-dom | 19.3.1 |
| vite | 8.3.6 |
| @vitejs/plugin-react | 6.2.1 |
| typescript | 6.0.3 |

Версии npm-пакетов — фактические из `package-lock.json`. Минимальные требования: Node.js `^20.19.0 || >=22.12.0` (Vite 8), Rust 1.90+.

### Проверки в облачном окружении Claude (Linux, НЕ Windows)
Окружение: Ubuntu 24.04 x86_64, rustc 1.97.0, cargo 1.97.0, node 22.23.4, npm 10.9.9.

| Команда | Результат |
|---|---|
| `npm install` | OK, 0 vulnerabilities |
| `npm run build` (`tsc && vite build`) | OK |
| `cargo fmt --check` | OK |
| `cargo clippy --all-targets -- -D warnings` | OK |
| `cargo test` | OK (0 тестов) |

Эти проверки подтверждают только, что код компилируется. Запуск окна (`npm run tauri dev`) там не выполнялся.

Повторно после правок по ревью (2026-11-09, та же среда): `npm ci`, `npm run build`, `npm audit` (0), `cargo fmt --check`, `cargo clippy --locked --all-targets -- -D warnings`, `cargo test --locked` — OK; `npm run tauri info` — раздел Plugins пуст; capability `default` содержит только `core:default` и проходит проверку `tauri-build`. Компиляция под `x86_64-pc-windows-msvc` из облака невозможна (сетевая политика окружения не даёт скачать rust-std для этого таргета) — её закроет CI в #5.

### Ручная проверка на Windows — заполняет разработчик
> **Статус: ОТЛОЖЕНА** — решение пользователя от 2026-11-09 (допускается правилами `CLAUDE.md` / ADR-010).
> Причина: сейчас нет доступа к Windows-машине.
> Проверка будет выполнена в два этапа:
> 1. компиляция, линковка и тесты под `x86_64-pc-windows-msvc` — CI на `windows-latest` (#5);
> 2. запуск окна и все пункты ниже — на реальной Windows-машине, когда появится доступ.
>
> До выполнения обоих этапов нельзя утверждать, что приложение собирается и работает на Windows. После каждого этапа этот статус обновляется.
>
> **Этап 1 — выполнен (2026-11-09):** Windows CI на `windows-latest` собрал фронтенд, прошёл `cargo fmt --check`, `cargo clippy --locked --all-targets -- -D warnings` и `cargo test --locked` на коде PR #2 — прогоны на `9d5f205` и `904c900` (см. запись Issue #5 выше).
> **Этап 2 — отложен:** запуск окна и пункты ниже на реальной Windows-машине.

- [ ] Windows: редакция / версия / сборка:
- [ ] `git --version`:
- [ ] `node --version` / `npm --version`:
- [ ] `rustup show` (toolchain должен быть `*-x86_64-pc-windows-msvc`):
- [ ] Вывод `npm run tauri info` (WebView2, MSVC Build Tools):
- [ ] `npm ci` — OK
- [ ] `npm run tauri dev` — окно «ATLAS» открывается (скриншот в PR)
- [ ] `npm run build` — OK
- [ ] `cargo fmt --check` / `cargo clippy --all-targets -- -D warnings` / `cargo test` в `src-tauri` — OK
