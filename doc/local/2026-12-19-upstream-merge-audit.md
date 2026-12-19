# Аудит слияния `master` → `personal` (2026-12-19)

Что из личных правок уже есть в апстриме, чего нет и что сломается при слиянии.
Описание каждого коммита: [personal-commits-capabilities.md](personal-commits-capabilities.md).
Общий порядок синхронизации: [UPSTREAM-SYNC.md](UPSTREAM-SYNC.md).

**Статус: только анализ.** Слияние не начато. Конфликты получены через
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
