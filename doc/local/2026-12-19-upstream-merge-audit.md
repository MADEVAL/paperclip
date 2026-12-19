# Аудит слияния `master` → `personal` (2026-12-19)

Что из личных правок уже есть в апстриме, чего нет и что сломается при слиянии.
Описание каждого коммита: [personal-commits-capabilities.md](personal-commits-capabilities.md).
Общий порядок синхронизации: [UPSTREAM-SYNC.md](UPSTREAM-SYNC.md).

**Статус: только анализ.** Разделы 1–7 — слияние, раздел 8 — перенос правок в плагины и адаптеры, раздел 9 — план перехода на чистый апстрим. Слияние не начато. Конфликты получены через
`git merge-tree`, рабочие файлы не менялись. Сборка, тесты и миграции слитого
кода не запускались.

## 1. Исходные данные

| Что | Значение |
|---|---|
| `personal` | `150dfb9e30` |
| `master` | `47c91b6266` |
| `upstream/master` | `1b5c696e42`, ещё 8 коммитов сверх `master` |
| Общий предок | `44a9a043b8` (2026-11-03) |
| Расхождение | 4088 коммитов в `master`, 112 в `personal` |
| Файлы | в `personal` изменено 314, из них 167 менял и апстрим |
| Конфликты | 92: 81 content, 6 modify/delete, 4 rename/rename, 1 add/add |

**Вывод:** влить можно, но только с ручным разбором. Файлы, слившиеся без
конфликта, тоже не считаются проверенными.

## 2. Правки, которые пересекаются с апстримом

### 2.1. Бесконечное пересоздание recovery-действия: похоже, решено
- Своё: `48c0de8bd6`. Решённое действие с fingerprint `legacy-execution:<runId>` считается окончательным.
- Апстрим: #17055 (`ea42a2e417`) сверяет тот же fingerprint, но дополнительно требует `cause`, `evidence.runId` и `replay = blocked`. #21621 (`45531b719e`) не пишет и не уведомляет, если решение уже записано.
- Решение: взять версию апстрима.
- Проверить: сценарий conversation-continuation fold. Условие апстрима уже нашего; если действие снова пересоздаётся, вернуть свою проверку в `findRecordedLegacyDecision`.

### 2.2. API-ключи провайдеров в OpenCode: частично
- Своё: `c7d93ebfdf`, `ec994ede98`, DeepSeek-часть `7e205b3f4d`.
- Апстрим: #23387 (`cfe5042378`) — прямые ключи через loopback-прокси раннера, API-key подключения для `opencode_local`, Google/Antigravity. #19977 (`05db5fdd9a`) — нанятый агент наследует ключ OpenRouter.
- Решение: основа апстрима, поверх неё DeepSeek.
- Проверить: DeepSeek проходит environment test и сохранение подключения. Его ключ лежит в `PAPERCLIP_AI_PROVIDER_KEY`, а не в `DEEPSEEK_API_KEY`.

### 2.3. Финальный ответ и ошибки OpenCode: смежное
- Своё: `5b1c5bf7db` (реальная ошибка вместо «exited with code 1»), `011d82128f` и `913528ad62` (восстановление после ненулевого exit).
- Апстрим: #22934 (`63b2d3282d`) помечает последний ответ как `finalResponse`, только при exit 0.
- Решение: объединить. Восстановленный запуск тоже должен отдавать `finalResponse`, иначе ответ может не попасть в задачу.

### 2.4. Адреса gateway: смежное
- Своё: `fbaf834fda` (plain HTTP в приватную LAN).
- Апстрим: #25420 (`d47214349b`) — общая защита адресов для OpenClaw и Hermes на managed-инстансе; на self-hosted ограничений не добавляет.
- Решение: подключить `opencode_gateway` к `server/src/adapters/gateway-network.ts`, сохранив доступ в LAN на self-hosted.

### 2.5. Проверка удалённого provider pack: переписана, но не решена
- Своё: `67808743a7`. Принимается любая квалифицированная версия OpenCode.
- Апстрим: логика вынесена в `provider-pack-compatibility.ts`, добавлены sealed packs (#22850 и др.). Набора версий V1/V2 нет.
- Решение: заново встроить допуск версий в новую структуру.

### 2.6. Конфигурация OpenCode для удалённых запусков: смежное
- Апстрим: #20045 (`f4159e25e4`) убрал guard `targetIsRemote`, #17209 (`797680a5ff`) сохраняет глобальные пути инструкций и скиллов.
- Своё: `6140f8c535`, `3d13283f1f` меняют тот же порядок подготовки: сначала версия CLI, затем конфиг.
- Решение: сохранить порядок «установка → определение версии → конфиг», добавив `useSourceGlobalPaths`, `sandboxToolOomPreference` и `privateRuntime` апстрима.

## 3. Правки, аналога которым в `master` не найдено

Сохранить полностью.

| Возможность | Основные коммиты | Замечание |
|---|---|---|
| OpenCode V2 (adapter и runner) | `3d13283f1f`, `1e9e898290`, `c5095c5dd2`, `df4928cec3`, `6151e75381` | Апстрим закреплён на 1.18.34 |
| Проверка версии CLI и `PAPERCLIP_OPENCODE_ALLOW_UNSUPPORTED_VERSION` | `ce9c3ecc4d`, `cc86cd0369`, `d99df972f5` | В образе агента апстрим ставит `opencode-ai@latest` |
| Адаптер `opencode_gateway` | `c4519f40bf`, `fbfcf8ce3f`, `51b77d62d1`, `38c300d971`, `7a81800cb4` | Вместе с run JWT и пробой моделей |
| Каталог бесплатных моделей | `14857a41ac`, `49b9c82562` | UI-часть переносится, см. 4.1 |
| Harness login без AI-подключения | `d0f803adca` | |
| DeepSeek | `7e205b3f4d`, `21f1932f33` | |
| Коннектор TypeSafe и `typesafe_ask` | `b6eee4db14`…`b70e5d1aca`, `f75b10e1a5` | Открытый PR #13713 |
| Прямой Jev как decision-провайдер | `b47b82efd5`, `b794feba1f` | В апстриме Jev только через OpenRouter |
| Decision-фичи и гейты | `03f7e63618`, `ed8eb854d7`, `e290fb9462`, `3d217701aa`, `ea3c9787a2` | Не потерять fail-closed |
| Префикс инструкций компании, CAVEMAN ULTRA | `5951080a0e`, `2b8a1eacaa` | |
| UTF-8 в Windows-шеллах | `18f28c8f7f`, `dfcf26cc46`, `d0463844f3`, `f46fec2890` | |
| Отказ от заголовков, превратившихся в «????» | `530772bfb9` | |
| UI по `http://LAN` | `a448961e83` | `createUuid` в апстриме есть, но используется не везде, см. 4.4 |
| LF в рабочем дереве | `144b7fb16e`, `a6f44b5280`, `a4a0b6a0f4` | |
| Импорт eval-бандлов на Windows | `34b155744b` | Все 5 скриптов в апстриме без исправления |

### Статус PR в апстриме

| PR | Тема | Статус |
|---|---|---|
| #15715 | OpenCode V2 | закрыт без слияния 2026-11-03 |
| #15585 | DeepSeek | закрыт без слияния 2026-11-03 |
| #15921 | UTF-8 на Windows | закрыт без слияния 2026-11-03 |
| #13713 | TypeSafe | открыт; ревью 2026-12-13 требует убрать дублирующую запись установок в `tool-access.ts`: её уже делает `finishGalleryAppConnection` |

Замечание ревью по #13713 учесть и здесь: код TypeSafe в `personal` основан на этом PR.

## 4. Главные риски

### 4.1. Мастер создания агента удалён
#24579 (`769d31d888`) удалил `ui/src/components/new-agent/NewAgentSetup.tsx` и
объединил вход к провайдерам в `ProviderAuthStep` и `ProviderApiKeyField`.
Вернуть старый файл недостаточно: его больше никто не импортирует. Перенести:
- поля `opencode_gateway` из схемы адаптера и пароль gateway;
- каталог harness-моделей, его обновление и показ ошибки обновления;
- отключение фильтра провайдера для harness login;
- DeepSeek в выборе провайдера.

### 4.2. Миграции БД
Номера `0423`–`0427` заняты апстримом, последний его номер — `0563`.

| Сейчас | Станет | Что делает |
|---|---|---|
| `0423_little_dragon_lord` | `0564_little_dragon_lord` | CHECK провайдеров: `deepseek`, `typesafe` |
| `0424_regular_hedge_knight` | `0565_regular_hedge_knight` | `companies.agent_instructions_prefix` |
| `0425_spicy_zemo` | `0566_spicy_zemo` | `companies.agent_instructions_enabled` |
| `0426_bent_roulette` | `0567_bent_roulette` | префикс CAVEMAN ULTRA по умолчанию |
| `0427_zippy_oracle` | `0568_zippy_oracle` | `company_decision_models.purposes` |

- Если `master` обновится раньше слияния, взять первые свободные номера заново.
- SQL не менять ни на байт, включая переводы строк: применённые миграции узнаются по sha256. Иначе `ADD COLUMN` выполнится повторно и упадёт.
- `4f3b553bec` уже менял SQL `0423` и `0426`. На базе, обновлённой до него, хэши этих двух файлов будут другими: проверить отдельно.
- `_journal.json` и snapshot'ы текстом не сливать, порядок пересборки в разделе 7 `UPSTREAM-SYNC.md`.

### 4.3. OpenCode runner
В `packages/paperclip-runner/src/drivers/opencode` апстрим добавил около 9400
строк, `personal` около 2400. Текстовых конфликтов мало, но поведение V2
проверять заново: MCP, повторное подключение, warm-сессии, остановка, учёт токенов.

### 4.4. Поломки без конфликта
`crypto.randomUUID()` без запасного варианта не работает по `http://LAN`. Новые места:
- `ui/src/components/AttentionInlineVerbs.tsx`
- `ui/src/components/TaskChatThread.tsx`
- `ui/src/components/mcp-app/McpAppView.tsx`
- `ui/src/components/responsibilities/DashboardChatComposer.tsx`
- `ui/src/hooks/useDurableSubmit.ts`
- `ui/src/pages/Inbox.tsx`

Заменить на `createUuid()`. Нарушения ловит `ui/src/lib/uuid.test.ts`, его сохранить.

### 4.5. Файлы, удалённые апстримом

| Файл | Причина | Решение |
|---|---|---|
| `doc/SPEC-implementation.md` | #20565, SPEC-документы удалены | Принять удаление, свои дополнения перенести в `doc/local/` |
| `NewAgentSetup.tsx` | #24579 | Перенести поведение, см. 4.1 |
| `NewAgent.test.tsx` | #22679, сокращение тестов | Переписать проверки под новый UI |
| `AiConnectionField.test.tsx` | #22834, сокращение тестов | Сохранить проверки личных правок |
| `DecisionHistory.test.tsx`, `DecisionModelSettings.test.tsx` | #22679, сокращение тестов | Сохранить проверки личных правок |

## 5. Порядок слияния

Один `merge`, а не `rebase`: конфликты разбираются один раз, а не по 112 коммитам.

1. Поставить новый тег на `personal` (`personal-backup-20261103` устарел) и сделать бэкап БД.
2. Обновить `master` до `upstream/master`, заново снять список конфликтов.
3. Создать отдельный worktree и ветку от `personal`, влить `master`.
4. Разбирать в порядке: БД и shared → OpenCode и runner → server → UI → документы.
5. Сгенерированные файлы (`app-definitions.generated.ts`, `catalog.json`, snapshot'ы) пересобрать, а не править вручную.
6. Прогнать миграции на копии рабочей БД и на пустой БД.
7. Выполнить `pnpm -r typecheck`, `pnpm test:run`, `pnpm build`, `pnpm check:token-gates`.
8. Пройти список из раздела 6 и только потом переносить результат в `personal`.

## 6. Приёмка после слияния

- [ ] OpenCode V1 и V2 выполняют задачу локально, ответ появляется в задаче
- [ ] V2 видит MCP-инструменты Paperclip, расход токенов учтён
- [ ] `opencode_gateway`: создание, список моделей, проба, запуск по LAN, отчёт в задачу
- [ ] DeepSeek: подключение, запуск, fast responses, стоимость
- [ ] TypeSafe: подключение, `typesafe_ask`, отказ при выключенном назначении
- [ ] `plans.gate` и `qa.acceptance` не обходятся
- [ ] Harness login работает без AI-подключения
- [ ] Префикс инструкций доходит до агента, новые компании получают CAVEMAN ULTRA
- [ ] Кириллица цела в выводе шелла Windows и в заголовках
- [ ] По `http://LAN` работают отправка сообщений, решения и Inbox
- [ ] Решённое recovery-действие не создаётся снова
- [ ] Миграции прошли на копии рабочей БД без повторов

## 7. Все конфликтные файлы

«Блоков» — число конфликтных участков. Коммиты — личные правки файла без merge-коммитов.

| Файл | Тип | Блоков | Коммиты `personal` |
|---|---|---|---|
| `AGENTS.md` | content | 1 | `5951080a0e` |
| `doc/SPEC-implementation.md` | modify/delete | — | `7e205b3f4d` |
| `doc/connections/AI-CONNECTIONS.md` | content | 1 | `7e205b3f4d` |
| `doc/connections/CONNECTOR-PLAYBOOK.md` | content | 1 | `41dd65ce0c` |
| `doc/connections/tool-method-permission-reviews.json` | content | 1 | `a7712f2eb5` `e3256f25a0` |
| `packages/adapters/opencode-local/src/server/execute.ts` | content | 6 | `6140f8c535` `f46fec2890` `6151e75381` `d0f803adca` `c4519f40bf` |
| `packages/adapters/opencode-local/src/server/models.ts` | content | 2 | `6140f8c535` `14857a41ac` `c4519f40bf` |
| `packages/adapters/opencode-local/src/server/runtime-config.test.ts` | content | 2 | `f46fec2890` `d0463844f3` `dfcf26cc46` `c4519f40bf` `18f28c8f7f` |
| `packages/adapters/opencode-local/src/server/runtime-config.ts` | content | 2 | `f46fec2890` `c4519f40bf` |
| `packages/adapters/opencode-local/src/server/test.ts` | content | 4 | `6140f8c535` `d0f803adca` `c4519f40bf` |
| `packages/db/src/migrations/meta/0426_bent_roulette_snapshot.json` | rename/rename | — | `4f3b553bec` |
| `packages/db/src/migrations/meta/0425_spicy_zemo_snapshot.json` | rename/rename | — | `4f3b553bec` |
| `packages/db/src/migrations/meta/0424_regular_hedge_knight_snapshot.json` | rename/rename | — | `4f3b553bec` |
| `packages/db/src/migrations/meta/0423_little_dragon_lord_snapshot.json` | rename/rename | — | `4f3b553bec` |
| `packages/db/src/migrations/meta/_journal.json` | content | — | `b794feba1f` `2b8a1eacaa` `8a75998eb3` |
| `packages/db/src/schema/companies.ts` | content | 1 | `2b8a1eacaa` `5951080a0e` |
| `packages/paperclip-runner/src/drivers/opencode/opencode-server-driver.test.ts` | content | 3 | `fa824e2a27` `dc092efb3f` `c5095c5dd2` |
| `packages/paperclip-runner/src/drivers/opencode/opencode-server-driver.ts` | content | 3 | `fa824e2a27` `e94b819cf3` `ce72f7c669` `df4928cec3` `c5095c5dd2` `c7d93ebfdf` |
| `packages/paperclip-runner/src/live/runnerd-codex-transport.test.ts` | content | 1 | `e94063cc11` `e08eb599eb` |
| `packages/paperclip-runner/src/live/runnerd-codex-transport.ts` | content | 1 | `e08eb599eb` `6cd6040302` `c7d93ebfdf` |
| `packages/paperclip-runner/test/fixtures/fake-opencode-server.mjs` | content | 1 | `c4519f40bf` |
| `packages/shared/src/ai-connection-usage.ts` | content | 1 | `7e205b3f4d` |
| `packages/shared/src/ai-provider-routing.ts` | content | 2 | `7e205b3f4d` |
| `packages/shared/src/app-definitions.generated.ts` | content | 2 | `e3256f25a0` `7e205b3f4d` |
| `packages/shared/src/app-definitions.test.ts` | content | 4 | `5f7b916a90` `b47b82efd5` `f75b10e1a5` `a7712f2eb5` `b6eee4db14` `7e205b3f4d` |
| `packages/shared/src/app-definitions.ts` | content | 1 | `b6eee4db14` `7e205b3f4d` |
| `packages/skills-catalog/generated/catalog.json` | content | 1 | `f75b10e1a5` `f83ad88e7c` `cb49483b0f` `5951080a0e` |
| `scripts/ingest-app-definitions.mjs` | content | 1 | `b47b82efd5` `f75b10e1a5` `a7712f2eb5` `261647934b` `b6eee4db14` `7e205b3f4d` |
| `server/src/__tests__/agent-skills-routes.test.ts` | content | 1 | `b70e5d1aca` |
| `server/src/__tests__/ai-connections.test.ts` | content | 1 | `f3e0163ac1` `7e205b3f4d` |
| `server/src/__tests__/ai-provider-routing.test.ts` | content | 1 | `7e205b3f4d` |
| `server/src/__tests__/openapi-routes.test.ts` | content | 1 | `b10bca71ff` |
| `server/src/adapters/registry.ts` | content | 1 | `51b77d62d1` `14857a41ac` `c4519f40bf` |
| `server/src/routes/agents.ts` | content | 4 | `7a81800cb4` `1c6735c350` `d0f803adca` `14857a41ac` |
| `server/src/routes/ai-connections.ts` | content | 1 | `7e205b3f4d` |
| `server/src/routes/decision-models.ts` | content | 1 | `03f7e63618` `b794feba1f` |
| `server/src/routes/issues.ts` | content | 4 | `ea3c9787a2` `3d217701aa` `e290fb9462` `530772bfb9` `03f7e63618` |
| `server/src/services/agent-environment-test.ts` | content | 1 | `b47b82efd5` `7e205b3f4d` |
| `server/src/services/agent-harness-verification.ts` | content | 1 | `d0f803adca` |
| `server/src/services/ai-auth-failure.test.ts` | content | 1 | `7e205b3f4d` |
| `server/src/services/ai-auth-failure.ts` | content | 1 | `7e205b3f4d` |
| `server/src/services/ai-connection-runtime.ts` | content | 3 | `7e205b3f4d` |
| `server/src/services/ai-connection-usage.test.ts` | content | 1 | `7e205b3f4d` |
| `server/src/services/ai-connection-usage.ts` | content | 3 | `b47b82efd5` `7e205b3f4d` |
| `server/src/services/ai-connections.ts` | content | 5 | `f3e0163ac1` `d0f803adca` `b47b82efd5` `7e205b3f4d` |
| `server/src/services/connector-runtime.ts` | content | 1 | `f75b10e1a5` `60b21f13a8` |
| `server/src/services/decision-models.ts` | content | 2 | `03f7e63618` `b794feba1f` `b47b82efd5` |
| `server/src/services/heartbeat.ts` | content | 1 | `d0f803adca` `03f7e63618` `5951080a0e` |
| `server/src/services/heartbeat/execution-configuration.ts` | content | 1 | `d0f803adca` |
| `server/src/services/heartbeat/runtime-execution.ts` | content | 1 | `5951080a0e` |
| `server/src/services/heartbeat/task-context.ts` | content | 3 | только merge |
| `server/src/services/index.ts` | content | 1 | `03f7e63618` `b794feba1f` |
| `server/src/services/issues.ts` | content | 3 | `e290fb9462` `03f7e63618` `b794feba1f` |
| `server/src/services/legacy-execution-recovery.ts` | content | 2 | `48c0de8bd6` |
| `server/src/services/native-runtime/remote-provider-pack-verification.ts` | content | 1 | `67808743a7` |
| `server/src/services/tool-access.ts` | content | 3 | `b7ce21244b` `0edf6d9537` `2621ce599a` `60b21f13a8` `9d76f7e7c1` |
| `server/src/services/tool-access/catalog/discovery.ts` | content | 4 | только merge |
| `server/src/services/tool-access/catalog/failures.ts` | content | 2 | только merge |
| `server/src/services/tool-access/catalog/health.ts` | content | 2 | только merge |
| `server/src/services/usage-receipts.ts` | content | 1 | `7e205b3f4d` |
| `ui/public/brands/apps/manifest.json` | content | 2 | `b6eee4db14` `7e205b3f4d` |
| `ui/src/components/AgentConfigForm.tsx` | content | 9 | `7a81800cb4` `de98a804c0` `c7241a807f` `d0f803adca` `14857a41ac` |
| `ui/src/components/DecisionResolver.tsx` | content | 2 | `a448961e83` |
| `ui/src/components/IssueChatThread.tsx` | content | 1 | `a448961e83` |
| `ui/src/components/ai-connections/AiConnectionCredentialStep.test.tsx` | add/add | 1 | `b794feba1f` |
| `ui/src/components/ai-connections/AiConnectionCredentialStep.tsx` | content | 1 | `b794feba1f` `7e205b3f4d` |
| `ui/src/components/ai-connections/AiConnectionField.test.tsx` | modify/delete | — | `7e205b3f4d` |
| `ui/src/components/ai-connections/AiConnectionField.tsx` | content | 12 | `d0f803adca` `7e205b3f4d` |
| `ui/src/components/ai-connections/AiConnectionPoolConnector.tsx` | content | 2 | `a448961e83` `7e205b3f4d` |
| `ui/src/components/ai-connections/AiConnectionSelect.tsx` | content | 5 | `d0f803adca` |
| `ui/src/components/ai-connections/AiProviderSetup.test.tsx` | content | 1 | `7e205b3f4d` |
| `ui/src/components/ai-connections/AiProviderSetup.tsx` | content | 2 | `b47b82efd5` `7e205b3f4d` |
| `ui/src/components/ai-connections/useConnectionModels.test.tsx` | content | 1 | `7e205b3f4d` |
| `ui/src/components/ai-connections/useConnectionModels.ts` | content | 6 | `d0f803adca` `7e205b3f4d` |
| `ui/src/components/decision-models/DecisionHistory.test.tsx` | modify/delete | — | `03f7e63618` |
| `ui/src/components/decision-models/DecisionHistory.tsx` | content | 1 | `03f7e63618` `b794feba1f` |
| `ui/src/components/decision-models/DecisionModelSettings.test.tsx` | modify/delete | — | `03f7e63618` |
| `ui/src/components/decision-models/DecisionModelSettings.tsx` | content | 3 | `03f7e63618` `b794feba1f` `6949404e8b` |
| `ui/src/components/new-agent/NewAgentSetup.tsx` | modify/delete | — | `49b9c82562` `14857a41ac` `7e205b3f4d` |
| `ui/src/components/onboarding/SavedProviderKeySelect.tsx` | content | 1 | `7e205b3f4d` |
| `ui/src/components/task-chat/TaskChatComposer.tsx` | content | 1 | `a448961e83` |
| `ui/src/features/connections/remote-mcp/RemoteMcpConnectionSetup.tsx` | content | 1 | `a448961e83` |
| `ui/src/pages/CompanySettings.tsx` | content | 4 | `f75b10e1a5` `5951080a0e` |
| `ui/src/pages/IssueDetail.tsx` | content | 1 | `a448961e83` |
| `ui/src/pages/NewAgent.test.tsx` | modify/delete | — | `7a81800cb4` `7e205b3f4d` |
| `ui/src/pages/apps/AppDetail.tsx` | content | 1 | `f75b10e1a5` |
| `ui/src/pages/apps/AppsConnect.test.tsx` | content | 2 | `e3256f25a0` `261647934b` |
| `ui/src/pages/apps/Browse.tsx` | content | 2 | `a448961e83` |
| `ui/src/pages/apps/app-connect-policy.test.ts` | content | 1 | `7e205b3f4d` |
| `ui/src/pages/apps/chat/EmailEndpointSetup.tsx` | content | 1 | `a448961e83` |
| `ui/src/pages/apps/chat/SlackTestMessageButton.tsx` | content | 2 | `a448961e83` |
| `ui/src/pages/apps/chat/slack/ManagedSlackSetup.tsx` | content | 1 | `a448961e83` |

## 8. Перенос личных правок из ядра в плагины и адаптеры

Вопрос: можно ли **все** правки `personal` вынести из кода ядра.

**Ответ: нет, все нельзя.** Вынести можно оба адаптера OpenCode, коннектор
TypeSafe и фоновые функции Jev. Это самая объёмная часть своего кода. В ядре
остаются автоматические гейты `plans.gate` и `qa.acceptance`, безусловный префикс
компании, Jev как прямой decision-провайдер, полноценный учёт DeepSeek, драйвер
OpenCode V2 в Runner и мелкие исправления.

Как проверялось: чтение кода `master` (`47c91b6266`) и `personal`. Номера строк
ниже относятся к `master`, если не сказано иное. Прототипов не было, сборка и
тесты не запускались. Что ещё не доказано, собрано в 8.10.

### 8.1. Какие механизмы есть

| Механизм | Где выполняется | Что умеет | Чего не умеет |
|---|---|---|---|
| **Внешний адаптер** | В процессе сервера, без изоляции | Полностью управляет запуском агента: промпт, процесс, env, MCP, сессии, расход. Может подменить встроенный тип | Менять роуты, базу, формы ядра; работать через native Runner |
| **Плагин** | Отдельный процесс (`fork`), вызовы через RPC | Коннекторы и инструменты, события, фоновые задачи, свои API-роуты, страницы UI, своя схема БД, управляемые агенты и скиллы | Менять промпт чужого запуска; запрещать действие ядра; писать в журнал расходов |
| **AI-провайдер в плагине** | Тот же процесс плагина | Выдаёт адрес, ключ и модель перед запуском | Объявить нового провайдера ядра; отдать больше одного протокола |
| **Настройка без кода** | Ядро | Gateway-подключение с любым HTTPS-адресом, инструкции подключения, политика исполнения задачи | Своя логика |

Подтверждение в коде:
- Загрузка адаптера: `server/src/adapters/plugin-loader.ts:155` требует экспорт `createServerAdapter()`; лимит загрузки 10 секунд (`:211`). Установка: `POST /api/adapters/install`, из npm или локальной папки.
- Реестр внешних адаптеров хранится в `~/.paperclip/adapter-plugins.json`, то есть вне репозитория.
- Возможности плагина: `PLUGIN_CAPABILITIES` в `packages/shared/src/constants.ts`. Из расходов есть только `costs.read`.
- Читать таблицы ядра через SQL плагин может только из списка `PLUGIN_DATABASE_CORE_READ_TABLES` (там же, `:1687`): 13 таблиц, среди них `issues`, `issue_documents`, `issue_comments`, `heartbeat_runs`, `cost_events`.
- Процесс плагина: `server/src/services/plugin-worker-manager.ts:3116`.
- Внешний код адаптеров запрещён на cloud-managed инстансе; на self-hosted разрешён.

### 8.2. Порядок выполнения: запуск агента

1. Пробуждение ставится в очередь; ядро проверяет блокеры и паузы (`server/src/services/heartbeat/queue.ts:4811`).
2. Перед стартом блокеры проверяются ещё раз (`queue.ts:1442`).
3. Собирается текст задачи (`heartbeat/task-context.ts`). **Здесь в `personal` вставляется префикс компании.**
4. Разрешаются секреты, AI-подключение и скиллы. Плагин AI-провайдера вызывается на этом шаге; после ответа ядро перепроверяет права на подключение (`ai-connection-runtime.ts`).
5. Добавляются инструкции подключений (`heartbeat/execution-configuration.ts:900`).
6. Выпускается токен запуска, если адаптер объявил `supportsLocalAgentJwt` (`heartbeat/runtime-execution.ts:331`).
7. Вызывается `adapter.execute()` (`runtime-execution.ts:1026`). **Внешний адаптер управляет только этим шагом, но полностью.**
8. Ядро записывает результат и расход (`heartbeat/run-completion.ts`). Цена берётся из ответа адаптера: `costUsd`, `costUsdExact`.

Выводы:
- У плагина нет точки между шагами 3 и 7, где можно изменить промпт.
- Адаптер получает весь контекст и может дописать свой текст, но только для своих запусков.
- Токен запуска не привязан к списку типов: внешнему `opencode_gateway` правка ядра для этого не нужна.
- Адаптер может сам посчитать цену запуска, например по тарифу DeepSeek.

### 8.3. Порядок выполнения: принятие плана

1. `POST /issues/:id/interactions/:interactionId/accept`: проверка доступа и права на ответ.
2. **В `personal` здесь вызывается `gatePlan`, до записи решения.**
3. `acceptInteraction` записывает решение (`server/src/routes/issues.ts:20016`).
4. Пишется активность. Действие `issue.thread_interaction_accepted` **не входит в события плагинов**. Если задача изменилась, уходит `issue.updated` с `source: request_confirmation_accept`.
5. Сразу после этого агента будят с новой сессией (`queueResolvedInteractionContinuationWakeup`).

Есть и второй вход: ответ пользователя в чате обрабатывает
`server/src/services/confirmation-comment-resolution.ts`. Гейт нужен в обоих.

События отправляются без ожидания (`server/src/services/activity-log.ts:64`).
Плагин узнаёт о принятии после записи и одновременно с пробуждением агента.

**Доставка событий не гарантирована.** Если процесс плагина не запущен, `notify`
просто выходит (`plugin-worker-manager.ts:3910`). Поэтому любой функции на
событиях нужна ещё и фоновая задача, которая находит пропущенное.

### 8.4. Можно ли заменить гейты

#### `plans.gate`

| Вариант | Результат |
|---|---|
| Плагин слушает `issue.updated` и останавливает задачу | Гонка: агент мог уже начать работу |
| Плагин при записи плана (`issue.document.created/updated`) проверяет его и пишет комментарий | Работает как предупреждение до принятия, но не запрещает |
| Плагин добавляет задачу-блокер до одобрения плана | **Не держит.** Если карточку создал сам агент, а ответил человек, ядро намеренно пропускает пробуждение сквозь блокер (`isVerifiedDependencyInteractionResponse`, `queue.ts:1464` и `:4839`). Агент стартует с пометкой `dependencyBlockedInteraction` |
| Проверка внутри `execute()` своего адаптера | Жёсткая остановка, но только для агентов на этом адаптере. Запуск уже создан и попадёт в историю |
| Вызов в ядре, как сейчас | Полный эквивалент |

**Решение: оставить в ядре.** Это небольшой вызов в двух местах. Логику вопроса к
Jev можно держать в отдельном файле, чтобы конфликт при слиянии был минимальным.

#### `qa.acceptance`

В `personal` гейт срабатывает узко: задача в `in_review`, этап проверки ждёт
именно этого агента, и агент пишет одобряющий комментарий. Одобрение человека
гейт не трогает.

| Вариант | Результат |
|---|---|
| Плагин после завершения возвращает задачу в работу | Гонка: зависимые задачи уже могли стартовать |
| Этап `review` в политике исполнения с отдельным агентом-проверяющим | Встроенный механизм ядра. Проверяет другой агент, а не автоматический вердикт Jev |
| `requiredQualityReview` в политике исполнения | Самый строгий вариант: ядро не даст перевести задачу в `done` (`server/src/services/issues.ts:13128`). Но одобрить может **только человек**, и нужен конкретный документ или вложение |
| Вызов в ядре, как сейчас | Полный эквивалент |

Плагин технически может поставить `requiredQualityReview`: `issues.update`
передаёт патч в сервис без фильтра полей
(`server/src/services/plugin-host-services.ts:2126`). Это особенность реализации,
а не обещанный контракт, поэтому строить на ней гейт рискованно.

**Решение:** нужен автоматический вердикт Jev — оставить в ядре. Если подходит
одобрение человеком, взять `requiredQualityReview` и удалить свой гейт.

### 8.5. Префикс компании и CAVEMAN

Сейчас префикс (до 20 000 символов) ставится **первым** в текст задачи для всех
адаптеров, включая native Runner, на новых и продолженных запусках.

Ближайшая замена — инструкции подключения (`agentInstructions`):
- доходят до обычных адаптеров через `renderPaperclipWakePrompt` (`packages/adapter-utils/src/server-utils.ts:2348`) и до native через `runtimeContext.connectionInstructions`;
- пересчитываются при каждом запуске;
- текущая директива CAVEMAN ULTRA укладывается в лимит 2000 символов.

Чем это хуже:
- Текст идёт в конце и под заголовком «The following instructions apply to your authorized connections». Модель может счесть его относящимся только к подключению.
- Получают его только агенты, которым доступен хотя бы один инструмент этого подключения (`tool-gateway.ts:7506`). Новому агенту доступ нужно выдать.
- Если подключение отключено, стиль молча пропадает.
- Адаптер, который не использует общий рендер промпта, инструкцию не покажет.

| Вариант | Охват | Оценка |
|---|---|---|
| Патч в `task-context.ts` | Все агенты | Единственный полный эквивалент |
| Инструкции подключения | Агенты с доступом к подключению | Без кода, но слабее |
| Вставка в своём внешнем адаптере | Только OpenCode | Надёжно в этих пределах |
| Управляемый скилл плагина | Все, кому назначен | Агент сам решает, загружать ли его |
| Запись в файлы инструкций каждого агента через API | Агенты с такими файлами | Нужна синхронизация, есть риск затереть ручные правки |

**Решение: оставить в ядре.** Нужны два поля компании, вставка в
`task-context.ts` и форма в настройках.

### 8.6. OpenCode: главный выбор

Подмена встроенного `opencode_local` внешним адаптером поддержана, но имеет цену:

- Native Runner для него отключается: `runnerAdaptersAvailable` требует `!hasActiveAdapterOverride(harness)` (`server/src/services/agent-runner-selection.ts:57`). Пропадают тёплые сессии и восстановление Runner.
- Уже существующие агенты `paperclip_runner` с провайдером `opencode` сами не переключатся, их нужно переводить.
- Если внешний пакет не загрузился, сервер **молча** вернётся к встроенному адаптеру. Он собирает запуск и конфиг для V1, поэтому с CLI V2 поведение непредсказуемо.

| Вариант | Runner | AI-подключения | Объём в ядре |
|---|---|---|---|
| A. Подменить `opencode_local` | Нет | Сохраняются | Около нуля |
| B. Новый тип, например `opencode_v2` | Остаётся у встроенного | Нет: список совместимых harness закрыт | Около нуля, но нет AI-подключений и части настроек |
| C. Оставить V2 в ядре вместе с драйвером Runner | Да | Да | ~2400 строк адаптера и ~2400 драйвера |
| D. Остаться на OpenCode V1 | Да | Да | Ноль |

**Рекомендация:** A, если Runner для OpenCode не нужен; иначе C. До решения
сравнить A и D на реальной задаче: возможно, V1 с новым Runner апстрима уже
закрывает потребность.

Под вариантом A драйвер V2 в `packages/paperclip-runner`, допуск версий provider
pack и пины V2 становятся не нужны.

### 8.7. Полная карта правок

Назначение: **А** — внешний адаптер, **П** — плагин, **Н** — настройка без кода,
**Я** — ядро, **PR** — предложить в апстрим, **×** — можно убрать.

| Правка | Объём | Куда | Что теряется или меняется |
|---|---|---|---|
| Адаптер `opencode_gateway` | 6141 строка | **А** | Пакет почти готов: есть `createServerAdapter()`, схема настроек с `meta.secret`, `ui-parser.cjs`; зависит только от `adapter-utils` и `picocolors`. В `createServerAdapter()` нужно добавить `runtimeToolDelivery: "invocation_context"`: сейчас это поле задано только в реестре ядра |
| Gateway: список моделей агента | роут + UI | **П** | `listModels()` вызывается без данных агента. Нужен свой API-роут и страница либо общий каталог |
| Gateway: проверка модели («Check model») | роут + UI | **А** / **П** | Перенести в тест окружения адаптера либо в роут плагина |
| Gateway: сброс AI-подключения при переключении | сервер + UI | **Я** / **×** | Для неизвестного типа поле AI-подключения показывается всё равно. Запуску не мешает, но путает |
| Gateway: вывод в CLI | 7 строк | **×** | CLI выведет сырой формат: внешних форматтеров нет |
| OpenCode V2 в `opencode_local`, изоляция, учёт сессий | 2364 строки | **А** | Native Runner, см. 8.6 |
| Windows UTF-8 для OpenCode | внутри адаптера | **А** | Ничего |
| Бесплатные модели, вывод реальной ошибки, восстановление после exit | внутри адаптера | **А** | Формы ядра увидят модели через `listModels()`. Для удалённого окружения список общий |
| OpenCode V2 в Runner | 2432 строки + тесты | **Я** / **×** | Плагин не может добавить драйвер Runner |
| Допуск версий в remote provider pack | ~20 строк | **Я** / **×** | Нужен только вместе с V2 в Runner |
| Harness login | ядро + UI | **×** после проверки | В `master` агент без управляемого подключения сохраняет свой вход. Отдельного режима `harness_login` нет |
| DeepSeek: запуск агентов | shared + сервер + UI | **Н** или **П** | См. 8.8 |
| DeepSeek: тариф | 110 строк | **А** частично | Свой адаптер OpenCode вернёт цену сам. Для Claude, Codex и Hermes тариф остаётся в ядре |
| DeepSeek: баланс, fast responses, усилие рассуждения | ~100 строк | **Я** | Плагинные подключения исключены из fast responses (`fast-responses.ts:640`) |
| Коннектор TypeSafe и `typesafe_ask` | ~650 строк | **П** | Права, согласование, секреты и аудит остаются у ядра. Имя инструмента получит пространство имён плагина, поэтому скиллы нужно поправить |
| Переключатели назначений Jev | shared + UI | **П** | Проверка внутри инструмента, страница настроек плагина |
| `typesafe ask` в CLI | 33 строки | **×** / **П** | Замена — API-роут плагина |
| Расход `typesafe_ask` в бюджете | сервер | **Я** | Записать расход плагин не может. Бюджет не увидит эти траты |
| Скиллы TypeSafe, caveman, правки triage, planning и QA | ~450 строк | **П** или скиллы компании | Изменённые встроенные скиллы лучше держать под своими именами, иначе обновления апстрима их перекроют или столкнутся |
| `issues.classify` | `decision-features.ts` | **П** | `issue.created` и `issues.update`. Пропущенные события добирает фоновая задача |
| `issues.dedupe` | там же | **П** | Таблицу `issues` читать можно. Доступность `similarity()` в песочнице SQL не проверена, запасной путь — сравнение в коде |
| `issues.triage` | там же | **П** | Сейчас вызывается из цикла восстановления. Станет периодической проверкой `blocked`-задач |
| Эскалация вопросом человеку | там же | **П** | Есть `issue.interactions.create` |
| Подсказка агентам про Jev | `task-context.ts` | **Н** | Подходит как инструкция подключения TypeSafe: это её прямое назначение |
| `plans.gate` | 2 места вызова | **Я** | См. 8.4 |
| `qa.acceptance` | 1 место вызова | **Я** или **Н** | См. 8.4 |
| Jev как прямой decision-провайдер | сервер + shared + UI | **Я** или **Н** | Список провайдеров закрыт. В `master` Jev 1.13 уже доступен через OpenRouter (`packages/shared/src/decision-models.ts`); прямой договор с TypeSafe так не использовать |
| Префикс компании и CAVEMAN | 2 миграции, сервер, UI | **Я** | См. 8.5 |
| Защита заголовка от «????» | ~25 строк | **PR** / **Я** | Плагин увидит уже испорченный заголовок |
| `createUuid` для HTTP в LAN | ~15 файлов UI | **PR** / **Я** | UI-плагин мог бы подменить `crypto.randomUUID`, но только после своей загрузки. HTTPS снимает проблему целиком |
| Поиск Python на Windows для Hermes | 32 строки | **PR** / **Я** | Подменять весь адаптер ради этого невыгодно |
| Дедупликация recovery | 9 строк | **×** после проверки | Похоже, решено апстримом, см. 2.1 |
| LF в `.gitattributes`, eval через file URL | единицы строк | **PR** / **Я** | Относится к репозиторию, а не к продукту |
| Личная документация | `doc/local`, `doc/plans` | Остаётся | С ядром не конфликтует |

### 8.8. DeepSeek подробнее

Ограничения плагина AI-провайдера (`packages/shared/src/ai-provider-plugin.ts`):
- один протокол на плагин: `chat` для OpenCode и Hermes, `messages` для Claude, `responses` для Codex;
- до 200 моделей, только HTTPS (HTTP допустим для loopback);
- в базе подключение числится за `openai` или `anthropic`, а не за `deepseek`;
- подготовка ограничена 15 секундами; если процесс плагина не работает, запуск не начнётся.

Для DeepSeek проще обычное gateway-подключение: свой адрес, ключ и протокол без
кода. На OpenCode и Claude нужны два подключения.

Теряются: название провайдера в отчётах, баланс, тариф, fast responses,
соответствие уровней рассуждения. Цена для запусков Claude на DeepSeek может
оказаться неверной: CLI не знает тарифа DeepSeek. Это нужно проверить до отказа
от своего `deepseek-pricing.ts`.

Для внешнего адаптера OpenCode V2 есть отдельная задача: ядро передаёт gateway в
форме конфига V1 с провайдером `paperclip` (`ai-provider-routing.ts:51`). Адаптер
должен переводить его в форму V2.

### 8.9. Данные, которые сломаются без миграции

Вынести код мало: в рабочей базе уже есть записи, рассчитанные на `personal`.

| Данные | Что случится на чистом ядре |
|---|---|
| Агенты `opencode_gateway` | Если адаптер не загружен, `getServerAdapter` вернёт `process` (`server/src/adapters/registry.ts:1237`), и запуск упадёт с «Process adapter missing command». Адаптер ставить **до** запуска агентов |
| Привязки `harness_login` | Чистая схема их не знает. Заменить на отсутствие привязки |
| Подключения и значения по умолчанию `deepseek`, `typesafe` | Не входят в список провайдеров и нарушат исходные CHECK. Пересоздать через плагин или gateway |
| `companies.agent_instructions_prefix`, `agent_instructions_enabled` | Поля останутся в базе, но перестанут действовать. Текст сохранить заранее |
| `company_decision_models.purposes` | Переключатели перенести в настройки плагина |
| История решений Jev | Плагин начнёт свою историю, старая останется в таблицах ядра |
| Секреты | Выбрать заново: перенос ссылок на секреты между подключениями не проверен |
| Миграции `personal` 0423–0427 | По коду не мешают: мигратор сверяет SQL по хэшу, а не по номеру, и незнакомые записи пропускает. Подробно в 9.2. На копии базы не проверено |

До любых действий нужна резервная копия базы и `~/.paperclip`.

### 8.10. Что не доказано

Проверить прототипом, прежде чем удалять что-либо из ядра:

1. Внешний пакет загружается на Windows из локальной папки и укладывается в 10 секунд.
2. Своя копия `adapter-utils` не ломает запуск. Список процессов общий через `globalThis`, но контекст удалённых команд и часть диагностики хранятся в модуле и с ядром не разделяются. Главный риск — удалённые окружения.
3. Кнопка Stop, таймаут и продолжение сессии работают.
4. Пароль gateway сохраняется как секрет и не попадает в логи.
5. Расход и использование токенов совпадают с текущим адаптером.
6. Инструменты Paperclip доходят до агента через внешний адаптер.
7. Обновление версии пакета не требует правок ядра. Совместимость `adapter-utils` между выпусками проверять при каждом обновлении.
8. Процесс плагина на Windows переживает перезапуск сервера, а фоновая задача добирает пропущенные события.
9. `similarity()` доступна плагину.
10. Агент OpenCode без AI-подключения работает в `master` так же, как с `harness_login`.

### 8.11. Целевая схема

```
ядро апстрима
  + небольшой слой personal:
      префикс компании, plans.gate, qa.acceptance,
      тариф DeepSeek (если нужен), мелкие исправления до принятия в апстрим
  + внешний адаптер opencode_gateway
  + внешний адаптер opencode_local (V2), если Runner не нужен
  + плагин TypeSafe/Jev: коннектор, инструмент, classify, dedupe, triage, настройки
  + gateway-подключения DeepSeek
```

Адаптеры и плагин лучше держать в отдельном репозитории: тогда они не участвуют
в слияниях с апстримом.

**Полностью убрать слой `personal` можно только ценой потерь:** отказаться от
автоматических гейтов, согласиться на более слабую доставку CAVEMAN и неполный
учёт расходов. Другой путь — добиться в апстриме двух точек расширения: хука до
принятия решения и общих инструкций компании.

### 8.12. Порядок, если будет решение переносить

1. **Решить:** нужен ли Runner для OpenCode, нужен ли точный учёт DeepSeek, подходит ли проверка человеком вместо `qa.acceptance`.
2. **`opencode_gateway`** как внешний адаптер на тестовом инстансе с копией базы. Пройти пункты 1–7 из 8.10. Это самый дешёвый способ проверить весь подход.
3. **Плагин TypeSafe:** сначала коннектор и инструмент, потом фоновые функции.
4. **OpenCode V2:** вариант A или C.
5. **DeepSeek** через gateway; сравнить расходы с текущими.
6. **Слияние с апстримом** с уже уменьшенным слоем правок.
7. **Удалять старый код** только после того, как замена отработала на реальных задачах. До этого откат — вернуть прежнюю ветку и копию базы.

Каждый шаг самостоятелен: можно остановиться после любого. Ничего из этого не
начато.

### 8.13. Развилки для решения

| Вопрос | Если да | Если нет |
|---|---|---|
| Нужны тёплые сессии Runner для OpenCode? | V2 остаётся в ядре | Внешний адаптер, минус ~4800 строк в слое |
| Нужен автоматический вердикт Jev перед завершением? | Патч ядра | `requiredQualityReview` с одобрением человеком |
| CAVEMAN обязателен для каждого агента? | Патч ядра | Инструкции подключения |
| Нужна точная стоимость DeepSeek? | Тариф остаётся в ядре | Gateway-подключение |
| Нужен прямой договор с TypeSafe для решений компании? | Патч ядра | Jev через OpenRouter |

## 9. План перехода на чистый апстрим

Другой путь, чем разделы 5–6: `master` **не вливается** в `personal`. Сервер
переходит на апстрим без своих правок ядра, а нужное ставится рядом.

### 9.1. Принятые решения

| Вопрос | Решение |
|---|---|
| Runner для OpenCode | Не нужен |
| Автоматический вердикт Jev перед завершением | Не нужен, где важно — одобрение человеком |
| CAVEMAN обязателен каждому агенту | Нет, инструкция подключения |
| Точная стоимость DeepSeek в ядре | Не нужна |
| Jev во встроенной настройке решений компании | Не нужен. Прямой Jev работает внутри плагина |
| `plans.gate` | **Предположение:** хватит предупреждения. Если нужен жёсткий запрет, чистый апстрим не подходит: останется патч ядра |

Что получится:

| Компонент | Где живёт |
|---|---|
| Ядро | Апстрим, закреплённый коммит |
| `opencode_gateway` | Внешний адаптер |
| OpenCode V2 вместо `opencode_local` | Внешний адаптер |
| Прямой Jev: `typesafe_ask`, приоритет, дубликаты, triage, предупреждение о плане | Плагин TypeSafe |
| DeepSeek | Штатные подключения Chat Completions API, Messages API, Responses API |
| CAVEMAN | Инструкция подключения TypeSafe |

Адаптеры и плагин держать в отдельном репозитории. `personal` не удалять: это
источник кода и путь отката.

### 9.2. Что будет с базой

Проверено по коду `packages/db/src/client.ts` в `master`:

- Мигратор ищет применённые миграции **по SHA-256 содержимого**, а не по номеру (`loadAppliedMigrations`).
- Файлы 0000–0422 в `personal` и `master` побайтно совпадают, поэтому будут узнаны.
- Пять личных миграций апстриму незнакомы и пропускаются. Совпадение их номеров с апстримом не мешает.
- К применению останется 141 миграция апстрима, 0423–0563.
- Личные столбцы останутся в базе без дела: у них есть значения по умолчанию или разрешён NULL.

Вывод: перевод существующей базы выглядит возможным, переносить компании в пустую
не нужно. **На копии это не запускалось.** Главный риск: если часть ранних
миграций когда-то применилась с Windows-переводами строк, их хэши не совпадут и
мигратор попробует выполнить их снова. Это видно заранее: в списке ожидающих
должны быть только 0423 и новее.

Обратной миграции нет. Откат — это старая версия **и** копия базы вместе.

### 9.3. Этап 0. Закрепить версии и снять копию

1. Выбрать коммит апстрима, например `47c91b6266`, и не менять его до конца перехода. Всё, что найдено в этом документе, проверено на нём.
2. Отметить тегом работающую версию `personal`.
3. Записать: список агентов с типами адаптеров, моделями и подключениями; тексты префикса компании; включённые назначения Jev; расход за последние недели для сравнения.
4. Поставить агентов на паузу и дождаться конца запусков.
5. Остановить сервер.
6. Скопировать целиком каталог данных `~/.paperclip` (или свой `--data-dir`). Внутри лежит `secrets/master.key`: без него сохранённые ключи не расшифровать. Для внешнего PostgreSQL дополнительно снять дамп.

**Готово, если** копия открывается на отдельном экземпляре и секреты читаются.

### 9.4. Этап 1. Отдельный тестовый экземпляр

1. Развернуть копию в другом каталоге данных и на другом порту. Убедиться, что адрес базы указывает на копию, а не на рабочую базу.
2. Запустить с `HEARTBEAT_SCHEDULER_ENABLED=false`, агентов держать на паузе. Эта настройка останавливает только планировщик агентов.
3. Отключить в копии боевые каналы и коннекторы: чаты, почту, GitHub. Копия содержит настоящие ключи и может написать настоящим людям.

**Готово, если** тестовый экземпляр никак не влияет на рабочий.

### 9.5. Этап 2. Внешние адаптеры

Адаптеры делаются и проверяются до смены ядра рабочего сервера.

**`opencode_gateway`**
1. Перенести пакет в отдельный репозиторий. Заменить `workspace:*` на конкретную версию `adapter-utils`, собирать в `dist`.
2. Направить `exports` на `dist`, сохранить `./ui-parser`.
3. Добавить в `createServerAdapter()` поле `runtimeToolDelivery: "invocation_context"`.
4. Проверку модели перенести в тест окружения.

**`opencode_local` (V2)**
1. Взять пакет из `personal`, добавить `createServerAdapter()` с типом `opencode_local`. Сейчас такого экспорта в пакете нет.
2. Перенести в него всё, что сейчас задано для него в `server/src/adapters/registry.ts`: модели, обновление списка, схему настроек, сессии, доставку инструментов, скиллы.
3. Сверить с версией апстрима и забрать её исправления: `finalResponse`, `useSourceGlobalPaths`, `privateRuntime` и другие из 2.3 и 2.6.
4. Добавить перевод gateway-подключения из формы V1 в форму V2.
5. Считать цену DeepSeek внутри адаптера и возвращать её как `costUsd`.
6. Добавить `ui-parser`.

Установка: `POST /api/adapters/install` с полями `packageName` (абсолютный путь)
и `isLocalPath: true`, от администратора экземпляра.

**Готово, если** на чистой тестовой базе с апстримом оба адаптера проходят пункты
1–7 из 8.10, а в настройках видно, что встроенный `opencode_local` подменён.

### 9.6. Этап 3. Плагин TypeSafe/Jev

1. Создать плагин вне репозитория: `paperclipai plugin init --template connector`.
2. Коннектор с ключом TypeSafe, прямые запросы в `api.typesafe.ai`, инструмент `typesafe_ask`. Перенести клиент, классификацию ошибок и проверку назначений.
3. Инструкция подключения: правила применения Jev и текст CAVEMAN, вместе до 2000 символов.
4. `issue.created`: приоритет и поиск дубликатов.
5. Периодическая задача: triage заблокированных задач и всё, что пропустили события.
6. `issue.document.created` и `issue.document.updated` для документа `plan`: проверить план и оставить комментарий до принятия.
7. Страница настроек: переключатели и расход Jev.
8. Скиллы triage, planning и QA выпустить под своими именами.

**Готово, если** инструмент работает у агента, отключённое назначение отклоняется,
а после остановки и запуска плагина пропущенные задачи обработаны.

### 9.7. Этап 4. Подготовить данные

Сначала на тестовой копии, **ещё на коде `personal`**, потому что апстрим не
сможет прочитать часть этих записей:

1. У агентов с `harness_login` убрать привязку. Апстрим разбирает её строгой схемой и выдаст ошибку.
2. У агентов с DeepSeek снять привязку к подключению `deepseek`.
3. Отключить подключения `deepseek` и `typesafe` вместе со значениями по умолчанию. Ключи сохранить в надёжном месте.
4. Выключить модель решений и быстрые ответы, если они настроены на DeepSeek или TypeSafe.
5. Агентов OpenCode на native Runner перевести на обычный запуск.
6. Проверить запросом к копии базы, что таких записей не осталось.

**Готово, если** проверка не находит `harness_login`, `deepseek` и `typesafe` в
действующих настройках. В истории они могут остаться.

### 9.8. Этап 5. Перевести тестовую копию

1. Собрать закреплённый коммит апстрима.
2. **До запуска** посмотреть список ожидающих миграций: `packages/db/src/migration-status.ts --json`. Ожидается ровно 141, от 0423 до 0563. Если есть более ранние — остановиться и разобраться.
3. Применить миграции: `pnpm db:migrate`.
4. Запустить сервер с агентами на паузе. Установить оба адаптера, затем плагин.
5. Подключить DeepSeek:

| Harness | Штатное подключение | Адрес |
|---|---|---|
| OpenCode, Hermes | Chat Completions API | `https://api.deepseek.com` |
| Claude | Messages API | `https://api.deepseek.com/anthropic` |
| Codex | Responses API | `https://api.deepseek.com` |

6. Указать модели `deepseek-flash`, `deepseek-v4-pro`, выбрать подключения у агентов.
7. Создать подключение TypeSafe и выдать его всем агентам: вместе с ним придёт CAVEMAN.
8. Где нужен контроль результата, включить в задачах `requiredQualityReview`.

### 9.9. Этап 6. Приёмка на копии

- [ ] Вход, компании, проекты, задачи, комментарии и файлы на месте.
- [ ] Старые секреты читаются.
- [ ] Список агентов совпадает с записанным на этапе 0.
- [ ] `opencode_gateway`: новая задача, продолжение, Stop, таймаут, ошибка модели.
- [ ] OpenCode V2: то же, плюс кириллица в файлах, оболочке и заголовке.
- [ ] Инструменты Paperclip доступны агенту, результат попадает в задачу.
- [ ] DeepSeek отвечает через OpenCode и Claude; Codex и Hermes, если используются.
- [ ] Цена запусков OpenCode на DeepSeek совпадает с тарифом.
- [ ] `typesafe_ask` работает, приоритет и дубликаты срабатывают.
- [ ] CAVEMAN заметен в ответах каждого агента.
- [ ] Предупреждение появляется у слабого плана.
- [ ] Перезапуск сервера: адаптеры и плагин поднялись сами, подмена `opencode_local` действует.
- [ ] Если адаптер намеренно сломать, это заметно до запуска агентов.

Переходить дальше, только если пройдено всё. Затем повторить этапы 4–6 на свежей
копии подряд: это репетиция, и по ней видно, сколько займёт остановка.

### 9.10. Этап 7. Перевод рабочего сервера

1. Предупредить пользователей, поставить агентов на паузу, дождаться конца запусков.
2. Подготовить данные по 9.7, пока работает старая версия.
3. Остановить сервер и снять **новую** полную копию. Копия этапа 0 уже устарела.
4. Установить апстрим: `paperclipai install --ref <коммит>`, без `--repo` на форк.
5. Проверить список миграций, применить их.
6. Запустить с `HEARTBEAT_SCHEDULER_ENABLED=false` и агентами на паузе.
7. Установить адаптеры и плагин, создать подключения.
8. Пройти короткую приёмку: один агент каждого типа.
9. Убрать `HEARTBEAT_SCHEDULER_ENABLED`, перезапустить, снимать агентов с паузы группами.

### 9.11. Откат

| Когда | Что делать |
|---|---|
| До применения миграций | Поставить прежний тег `personal`. Если данные уже готовили по 9.7, вернуть и копию |
| После миграций | Прежний тег `personal` **и** копия базы с шага 3. Одна старая версия на новой базе работать не должна |
| После начала работы агентов | То же, но всё, сделанное после перехода, потеряется |

`paperclipai update --rollback` возвращает программу, но не базу. Поэтому решение
об откате принимать до снятия агентов с паузы.

Копию и ветку `personal` хранить, пока новая схема не отработает обычный рабочий
цикл без замечаний.

### 9.12. Этап 8. Жизнь после перехода

1. Обновление: копия базы → тестовый экземпляр → новая версия апстрима → короткая приёмка → рабочий сервер.
2. После каждого обновления проверять, что внешний `opencode_local` загружен: при сбое сервер молча вернёт встроенный.
3. Исправления встроенного `opencode_local` апстрима переносить к себе вручную: свой адаптер их не получает.
4. Предложить в апстрим мелкие исправления из 9.13.

### 9.13. Итоговые потери

**Теряется полностью**

| Что | Последствие | Чем смягчить |
|---|---|---|
| Жёсткая остановка по слабому плану | Агент начнёт работу, если человек принял план вопреки предупреждению | Читать предупреждение до принятия |
| Автоматическая проверка результата через Jev | Агент-проверяющий может одобрить слабую работу | Одобрение человеком в важных задачах |
| OpenCode V2 в native Runner | Нет тёплых сессий и восстановления Runner | Обычное продолжение сессии |
| Jev в настройке решений компании | Функции ядра, которым нужна эта модель, с прямым Jev не работают | OpenAI или Jev через OpenRouter |
| Расход Jev в бюджете компании | Лимит бюджета не остановит эти траты | Лимит у TypeSafe, учёт на странице плагина |
| Защита заголовка от «????» | Из Windows PowerShell 5.1 кириллица снова может стереться. Свой адаптер закрывает это только для OpenCode | PR в апстрим |
| Работа всех кнопок UI по HTTP в локальной сети | Часть действий может падать без защищённого соединения | HTTPS |
| Поиск Python для Hermes на Windows | Ложное предупреждение в проверке окружения | PR в апстрим |
| `paperclipai typesafe ask` | Нет команды | API-роут плагина |
| LF и запуск eval на Windows | Только разработка: возможны ложные падения тестов | PR в апстрим |

**Работает, но хуже**

| Что | Разница |
|---|---|
| CAVEMAN | Не в начале промпта, до 2000 символов, только агентам с доступом к подключению |
| DeepSeek в отчётах | Числится как `openai` или `anthropic` |
| Стоимость DeepSeek | Точна только в своём адаптере OpenCode; для Claude, Codex и Hermes может быть неверной |
| Баланс DeepSeek | Только на сайте DeepSeek |
| Быстрые ответы через DeepSeek | Работа через штатное подключение не проверена |
| Уровни рассуждения DeepSeek | Автоматического соответствия для Claude и других harness нет |
| Модели gateway | Общий список вместо списка конкретного агента, нет кнопки «Check model» |
| Приоритет, дубликаты, triage | С задержкой и зависят от работы плагина |
| Вывод адаптеров в CLI | Сырой формат |

**Не теряется**

- Прямой Jev со своим ключом и инструмент `typesafe_ask`.
- Прямой DeepSeek со своим ключом.
- OpenCode V2, `opencode_gateway`, UTF-8, бесплатные модели, изоляция запусков.
- Компании, агенты, задачи, история и секреты, если перевод базы пройдёт так, как следует из кода.

**Что приобретается**

- Обновления апстрима без 92 конфликтов и без перенумерации миграций.
- Всё из ~4000 коммитов апстрима.

**Новая постоянная работа**

- Поддерживать два адаптера и плагин, проверять их при каждом обновлении.
- Самому переносить в адаптер OpenCode исправления апстрима.

### 9.14. Когда остановиться и выбрать слияние

Чистый апстрим не подходит, если выполняется хотя бы одно:
- `plans.gate` или `qa.acceptance` должны именно запрещать, а не предупреждать;
- CAVEMAN обязан дойти до каждого агента без исключений;
- бюджет компании должен учитывать расход Jev или точный DeepSeek;
- на копии базы в ожидающих оказались миграции раньше 0423, и причину не удалось устранить.

В первых трёх случаях план тот же, но поверх апстрима остаётся маленькая ветка
только с этими правками.
