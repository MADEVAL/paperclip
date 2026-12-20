# Проверка перехода `personal` → стоковый upstream (2026-12-20)

Проверка кодом и read-only проверками живого стенда. Рабочее дерево, база и
работающий сервер не изменялись. Это обновление и проверка
[2026-12-19-upstream-merge-audit.md](2026-12-19-upstream-merge-audit.md).

## 0. Короткий ответ

**Да, почти все ваши доработки переносятся на стоковый Paperclip в виде
внешних адаптеров, плагина-коннектора и настроек. Нет, «чистый сток + плагины
без единой правки ядра» не сохранит всё до последней строки.**

Причины, проверенные кодом:

1. Сейчас в рабочей базе **все 9 агентов — OpenCode**: 4 `opencode_gateway` и
   5 `opencode_local`. В стоке нет `opencode_gateway`, а встроенный
   `opencode_local` поддерживает только OpenCode 1.x, тогда как на машине стоит
   CLI `2.6.6`. Значит, оба адаптера должны стать внешними пакетами.
2. Жёсткие гейты `plans.gate` / `qa.acceptance`, прямой Jev как
   company Decision model, общий для всех агентов префикс инструкций,
   глобальный русский UI и полный LAN-HTTP без core-правки не реализуются
   возможностями плагинов стока. Для части из них нужна тонкая ветка правок
   ядра, для части — изменить требование или принять потерю.
3. У стока уже есть хорошая база для расширений: внешние адаптеры,
   `connectors.provide`, плагинные инструменты, фоновые jobs, события,
   `agentInstructions` у коннектора, секреты, UI-страницы и даже
   generic managed AI harness для провайдеров. Это позволяет убрать из форка
   основную массу кода.

**Рекомендуемая схема:** закреплённый `upstream/master` + отдельный репозиторий
расширений (2 адаптера + плагин TypeSafe/Jev + при необходимости
DeepSeek-провайдер) + **тонкий набор core-патчей** только для того, что
физически не имеет точки расширения. Если нужен буквально нулевой core-патч —
работает вариант «чистый сток + расширения», но с перечисленными в разделах
3.2, 3.4, 3.7 и 4 потерями.

## 1. Проверенная база

| Что | Значение / результат |
|---|---|
| `personal` | `bd391b12e70ca9ff72ce814f5f1e9f3384b57695` |
| `master` локальный | `47c91b6266ce2c7a8f6524fb3c6218e74b0e6d95` (устарел) |
| `upstream/master` (проверено) | `e4889f98810b3e76f874b64570a9edce6e8f3754`, 2026-12-20 |
| Опережение `personal` апстримом | 4244 коммита; после прошлого аудита апстрим ушёл ещё на 156 коммитов |
| Конфликты `personal` ↔ `upstream/master` | **93**: 82 content, 6 modify/delete, 4 rename/rename, 1 add/add (через `git merge-tree`) |
| Миграции | В БД 429 записей; все файлы `0000`–`0422` побайтно совпадают с апстримом; файлы `0423`–`0427` `personal` все есть в БД; файлов `personal`, отсутствующих в БД, нет |
| Ожидающие миграции стока по SHA-256 | **147 файлов**, первый `0423_agent_config_read_defaults.sql`, последний `0569_thankful_roxanne_simpson.sql`; раньше `0423` — ноль |
| Живой Paperclip | Порт 3100, `/api/health` отвечает `commit=bd391b12e7...`, режим `authenticated/private` |
| Живая БД | 9 агентов: `opencode_gateway` 4, `opencode_local` 5; 78 задач; компания `GLOBUS.studio` с включённым префиксом инструкций длиной 732 символа |
| Живые запуски за 7 дней | gateway: 8 succeeded / 1 cancelled; local: 4 succeeded / 1 cancelled |
| OpenCode на DEVELOP | CLI `opencode v2.6.6`; процесс `opencode serve --hostname 0.0.0.0 --port 4096` слушает (401 без пароля) |
| Gateway-узлы 115–119 | Порт 4096 слушает на всех; без пароля отвечают 401 (доступность есть, авторизация обязательна) |
| Тест пакета gateway `personal` | `pnpm --filter @paperclipai/adapter-opencode-gateway test`: **14 файлов, 95 тестов пройдено** |
| PR в апстриме | #13713 TypeSafe — открыт, обновлён 2026-12-13 (design hold); #15715 OpenCode V2, #15585 DeepSeek, #15921 UTF-8 Windows — закрыты без слияния 2026-11-03 |

Ограничение проверки: живая миграция 147 файлов на копии БД и прототип запуска
внешних адаптеров на чистом стоковом инстансе **не выполнялись**. Для миграции
проверены список ожидающих файлов и хэши по живой БД; это не заменяет прогон на
копии.

## 2. Что устарело или уточнено в прошлом аудите

| Прошлый аудит (19.12) | Проверено сейчас |
|---|---|
| `upstream/master` `1b5c696e42` / `master` `47c91b6266` | Апстрим уже `e4889f9881`, +156 коммитов; расхождение 4244 коммита |
| Конфликтов 92 | 93 |
| К миграции 141 файл (`0423`–`0563`) | 147 файлов (`0423`–`0569`) |
| `runtimeToolDelivery` у gateway надо добавить, иначе риск | В стоке `runtimeToolDelivery ?? "invocation_context"` (`heartbeat/runtime-execution.ts`), а пакет gateway читает `ctx.runtimeTools`. Поле желательно указать явно, но это уже не блокер |
| DeepSeek можно только через gateway-подключение | В новом апстриме появились `ai.providers.provide` и generic `managedHarness` для плагинов (#25592, #25886). Они добавляют плагинный путь DeepSeek, но не дают полного паритета (см. 4) |
| В стоке нет локализации | В стоке есть только каркас i18n: `i18next` + 40 JSON-файлов локалей (39 неанглийских), но переведены **3 строки** онбординга; язык жёстко `en`, переключателя нет |
| В стоке `createUuid` есть местами | Хелпер есть, но сырых `crypto.randomUUID()` в не-тестовых файлах UI всё ещё **26 файлов** (список ниже), а `personal` сам сейчас не проходит собственный запрет: **8 файлов** |
| Recovery-дедуп «похоже, решён» | В апстриме есть более строгая ветка с `cause`/`evidence.runId`/`replay=blocked`; в `personal` остался более широкий матч только по `fingerprint`. Это 1–2 строки core-патча, пока сценарий не проверен на апстриме |
| Ветка `personal` в порядке по LAN | Её собственный `ui/src/lib/uuid.test.ts` **падает**: 8 файлов с сырым `crypto.randomUUID()` |

## 3. Ответы на 8 требований

### 3.1. OpenCode Gateway

**Да, переносится полностью как внешний адаптер, без core-кода.**

Пакет `packages/adapters/opencode-gateway` уже экспортирует
`createServerAdapter()` с нужными полями: `execute`, `testEnvironment`,
`sessionCodec`, `sessionManagement`, `models`, `listModels`, `refreshModels`,
`supportsLocalAgentJwt: true`, `getConfigSchema`, `agentConfigurationDoc`.
Пакет версионно-зависимый (V1/V2), поддерживает basic auth, SSE, переподключение,
таймаут, частичный вывод, редактирование секретов, plain HTTP в приватный LAN.
Его 95 тестов проходят.

Что нужно сделать при выносе:

- собрать `dist` и перевести `exports` на `dist` (сейчас exports указывают на
  `./src/*.ts`, а `publishConfig.exports` — на `dist`);
- заменить `@paperclipai/adapter-utils: "workspace:*"` на реальную зависимость;
  при установке из локальной папки сток **не запускает `npm install`** —
  зависимости надо забандлить или положить в `node_modules` пакета;
- установить пакет через `POST /api/adapters/install`
  (`packageName` = абсолютный путь, `isLocalPath: true`) до запуска агентов;
- для `version: "auto"` на узлах 2.1.2 нужен пин `version: "v2"` (в живой БД
  он уже стоит у всех 4 gateway-агентов) или env-bypass; пин снимает guard
  версии и в тесте, и в запуске;
- поле `runtimeToolDelivery: "invocation_context"` можно добавить явно, но
  дефолт ядра уже такой.

### 3.2. Jev в автономном режиме, прямой API без вас

**Частично: автономные фоновые вызовы Jev — да, плагином; жёсткие гейты и
встроенная модель решений компании — нет, нужна правка ядра или смена процесса.**

Что проверено в стоке:

- Плагин может объявить коннектор (`connectors.provide`, app с
  `transport: "plugin"`), инструмент `typesafe_ask`, `http.outbound`,
  `secrets.read-ref`, `jobs.schedule`, `events.subscribe`,
  `issue.comments.create`, `issue.interactions.create`, `issues.update`.
- В `executeTool` хост сам передаёт разрешённый credential коннектора в
  `runContext.connection.credential`; фоновые jobs могут взять ключ из
  `secret_ref` в конфиге плагина и вызвать `ctx.secrets.resolve()`.
- Фоновые задачи плагина и события покрывают `issues.classify`,
  `issues.dedupe`, `issues.triage` и эскалации (события + периодический job
  добирает пропущенное; доставка событий плагину не гарантирована при
  остановленном worker).
- В коннекторе плагина можно хранить настройки назначений (per-connection
  `settingsSchema`) и показывать страницу настроек/расходов через UI-слоты
  плагина.

Чего плагин не может:

- **запретить** принятие плана до записи решения или **остановить**
  автозавершение QA: у плагина нет pre-commit hook; события приходят после
  записи и одновременно с пробуждением агента, гонку не убрать;
- быть **company Decision model**: у стока закрытый список провайдеров решений
  — только `openai` и `openrouter` (`typesafe/jev-1.13` через OpenRouter);
  прямой TypeSafe туда не добавить без правки ядра;
- писать расход `typesafe_ask` в журнал/бюджет: в возможностях плагина есть
  только `costs.read`, записи расхода нет;
- гарантировать жёсткий fail-closed гейт: доступен warning-комментарий,
  `issue.interactions.create` и человеческий `requiredQualityReview`
  (проверено: одобрить может только человек, `requiredQualityReview`/
  `human_only`).

Итог по требованию 2:

- если «Jev автономно» = фоновые классификация, дубликаты, triage, вопросы
  борду, инструмент агента — **плагин закрывает**;
- если нужны именно текущие `plans.gate` и `qa.acceptance` как блокирующие
  автоматические вердикты Jev и прямой Jev в настройке решений компании —
  **нужна core-правка** (файл `decision-features.ts` в `personal` около 399
  строк + точки вызова в `routes/issues.ts`,
  `confirmation-comment-resolution.ts`, `heartbeat.ts`, `task-context.ts`,
  `decision-models.ts`, `routes/decision-models.ts` и UI-переключатели), либо
  надо принять замену на предупреждение/одобрение человеком.

### 3.3. Gateway с выбором модели, free-моделями и обновлением списка

**Выбор free-моделей и список из публичного каталога работают с внешним
адаптером. Кнопка Refresh в форме агента и живой список конкретного gateway —
нет, это маленькая core-правка UI/роута.**

Проверено:

- Пакет gateway содержит `free-models.ts`: тянет каталоги OpenCode Zen и
  OpenCode Go + `models.dev`, помечает `(free)`, кэш 30 минут, есть
  `refreshOpenCodeGatewayCatalogModels()`.
- `getConfigSchema()` отдаёт `combobox` с опциями моделей, `listModels` и
  `refreshModels` экспортируются.
- Серверный маршрут стока
  `GET /api/companies/:companyId/adapters/:type/models` умеет `?refresh=1` и
  вызывает `listModels`/`refreshModels` для любого зарегистрированного
  адаптера, включая внешний.
- Но в `ui/src/components/AgentConfigForm.tsx` функция
  `supportsAdapterModelRefresh(adapterType)` **жёстко перечисляет только**
  `claude_local`, `codex_local`, `paperclip_runner`, `opencode_local`.
  `opencode_gateway` в списке нет, поэтому кнопка Refresh для него скрыта.
  В `personal` туда добавлен `opencode_gateway`.
- `personal` дополнительно добавил в роут `agents.ts` ветку для
  `opencode_gateway` с `agentId`: запрос живого каталога
  `GET /api/model` у конкретного gateway и `model-probe` («Check model»).
  В стоке этой ветки нет: роут вернёт публичный Zen/Go-каталог, а не модели
  конкретного gateway-хоста. Сам код `agent-models.ts` в пакете gateway уже
  есть, но сток его не вызывает.

Минимум для требования 3: core-патч на 1–2 места в UI/роуте (добавить
`opencode_gateway` в refreshable или брать
`adapter.modelCatalogRefreshable` из API и прокинуть `agentId`/`model-probe`
для live-каталога). Либо плагин добавляет отдельную страницу каталога, но
встроенный выбор модели в форме агента останется без кнопки Refresh.

### 3.4. Идеальный русский язык везде

**В `personal` этого сейчас тоже нет.** Вписать общий системный промпт в
настройки организации (`Company Settings`) на стоке нельзя: такого поля у
компании нет (и в `personal` общий префикс — отдельная самодельная колонка,
которую сток не читает). Проверено:

- Интерфейс Paperclip по умолчанию английский: `ui/src/i18n/index.ts` жёстко
  инициализирует `lng: DEFAULT_LOCALE` (`"en"`), нет детектора языка и
  переключателя. `ru.json` содержит только 3 строки страницы «нет компаний»
  (`title`, `description`, `newCompany`). `useTranslation` используется только
  в `App.tsx`. Такой же каркас лежит и в `personal`.
- Плагин не может переопределить тексты ядра; UI-плагин исполняется
  same-origin JS, но DOM-подмена всех строк — не контракт и не надёжное
  решение.
- Русский язык **ответов агентов** достижим инструкциями: в `personal`
  действует `CAVEMAN ULTRA` (732 символа), который явно требует сохранять язык
  пользователя. В стоке нет общего поля компании, но можно:
  - добавить директиву в `AGENTS.md` каждого агента (вкладка Instructions,
    managed bundle, CLI `agent instructions-file:put`);
  - положить текст в `agentInstructions` плагинного коннектора (до 2000
    символов; доставляется только агентам с доступом к инструментам этого
    подключения и только при включённом/активном подключении);
  - для агентов на вашем внешнем OpenCode-адаптере — вставлять директиву в
    промпт/системную инструкцию адаптера;
  - для OpenCode на хосте — глобальный/проектный `AGENTS.md`, но это не
    управляется Paperclip и не покрывает все адаптеры.

Значит:

- ответы агентов на русском — **да, настройками/плагином/адаптером**;
- системные сообщения, ошибки, кнопки и весь UI на русском — **нет без
  отдельной работы по локализации ядра**; в `personal` её не было, терять при
  переходе нечего. Если требование «везде» включает UI, это отдельный проект
  (или компромисс: перевод браузером/плагин-оверлей, не идеально).

### 3.5. Работает ли OpenCode локально и gateway

**Сейчас в рабочем `personal` — да, оба работают.** Живые факты:

- 5 локальных агентов `opencode_local` и 4 `opencode_gateway`;
- локальный OpenCode CLI `2.6.6`, сервер на `:4096` запущен;
- за 7 дней успешные запуски: local 4, gateway 8; по одному cancelled;
- gateway-узлы 115–119 слушают `:4096` и требуют пароль (401).

**На чистом стоке без внешних адаптеров — нет:**

- у стока нет `opencode_gateway`;
- встроенный `opencode_local` стока — V1-адаптер: в нём нет
  `SUPPORTED_OPENCODE_MAJOR_VERSIONS`, `version.ts`, V2-веток, `--standalone`,
  `windows-utf8.ts`, `free-models.ts`, `session-usage.ts`; Docker-образ стока
  ставит `opencode-ai@latest`, а runner запинен на `1.18.34`. Установленный
  локально `opencode 2.6.6` — не тот контракт, под который написан встроенный
  адаптер. Для локального OpenCode тоже нужен внешний пакет (override
  `opencode_local`) или установка 1.18.34;
- пакет `packages/adapters/opencode-local` из `personal` содержит V2 и
  `windows-utf8.ts`, но **не экспортирует `createServerAdapter()`** и не
  экспортирует `listSkills`/`syncSkills`/`getRuntimeCommandSpec` в внешнем
  модуле. Его нужно завернуть в внешний адаптер:
  `createServerAdapter()` с `listSkills`, `syncSkills`, `listModels`,
  `refreshModels`, `supportsInstructionsBundle: true`,
  `instructionsPathKey: "instructionsFilePath"`,
  `requiresMaterializedRuntimeSkills: true`, `supportsToolRefreshOnResume`,
  `sessionManagement`; собрать `dist`; заменить `workspace:*`.

При подмене встроенного `opencode_local` внешним адаптером native Runner для
OpenCode отключается (`runnerAdaptersAvailable` требует
`!hasActiveAdapterOverride(harness)`). В живой БД сейчас **0 агентов
`paperclip_runner`**, так что фактической потери для текущей работы нет;
пропадает только будущая возможность тёплых Runner-сессий. Если она нужна —
V2-драйвер в Runner придётся оставить в ядре.

### 3.6. Автоматическое подключение Paperclip к gateway «как сейчас»

**Сохраняется для существующих 4 gateway-агентов при установленном внешнем
адаптере, но не бесплатно и не «само по себе».**

Проверено:

- В БД у всех 4 gateway-агентов `adapterType = opencode_gateway`, модели
  `opencode/deepseek-v4.1-flash-free`, `version: "v2"`, URL узлов 116/117/118,
  секрет пароля хранится как secret ref (значение не читалось).
- Ядро стока выдаёт run JWT любому legacy-адаптеру с
  `supportsLocalAgentJwt: true` (`runtime-execution.ts`), а не только
  встроенному; пакет gateway этот флаг выставляет.
- `runtimeToolDelivery` по умолчанию `"invocation_context"`, `runtimeTools` и
  `runtimeMcp` передаются в `adapter.execute`; пакет gateway встраивает
  MCP endpoint, bearer token, API URL и run id в промпт.
- После установки внешнего адаптера существующие записи агентов и секреты
  сохраняются. **Ставить адаптер нужно до старта сервера/агентов:** если тип
  `opencode_gateway` не загружен, `getServerAdapter` вернёт `process`, и запуск
  упадёт с ошибкой process-адаптера.
- У одного gateway-агента в `runtime_config.aiConnection` стоит
  `mode: "harness_login"` — это поле схема стока не принимает (см. 7),
  привязку надо убрать до запуска.

Отдельного автообнаружения gateway-серверов нет ни в `personal`, ни в стоке:
«автоподключение как сейчас» — это сохранение существующих агентов с
настроенным URL + автоматическая выдача identity/JWT/runtime tools. Это
работает. Если вы имели в виду автообнаружение всех узлов 4096 — такой
функции в коде нет; её пришлось бы добавлять отдельно.

### 3.7. UI по LAN без HTTPS

**Чистый сток это требование не выполняет; `personal` сейчас тоже не выполняет
до конца.** Это не переносится плагином надёжно — нужна небольшая core-правка
или HTTPS.

Проверено:

- В `personal` `pnpm --filter @paperclipai/ui exec vitest run
  src/lib/uuid.test.ts` **падает**. Тест-запрет на сырой
  `crypto.randomUUID()` находит 8 файлов:
  `ui/src/components/IssueChatThread.tsx`,
  `ui/src/components/OnboardingWizard.tsx`,
  `ui/src/components/TaskChatThread.tsx`,
  `ui/src/components/new-agent/AgentBasicsDialog.tsx`,
  `ui/src/components/new-agent/NewAgentSetup.tsx`,
  `ui/src/hooks/useDurableSubmit.ts`,
  `ui/src/hooks/useTaskRetry.ts`,
  `ui/src/pages/Inbox.tsx`.
- В `upstream/master` сырых не-тестовых файлов **26** (`AttentionInlineVerbs`,
  `DecisionResolver`, `TaskChatThread`, `AiConnectionPoolConnector`,
  `McpAppView`, `DashboardChatComposer`, `useDurableSubmit`, `Inbox`,
  `Browse`, почта/Slack setup, `GrokBotConnection`, `GrokBotSetup`,
  `AgentMailIntentSetup`, `RemoteMcpConnectionSetup`, `VoiceCallProvider`,
  `useBrowserViewport`, `useDocumentAnnotationMutations`,
  `useIssueArtifactUploads`, `recent-tasks`, `voice-call-attempt` и др.).
- В браузере `crypto.randomUUID()` недоступен на `http://LAN-IP` (не secure
  context), поэтому соответствующие действия/эндпоинты падают.
- Хелпер `createUuid()` с fallback на `getRandomValues` в стоке **уже есть**
  (`ui/src/lib/uuid.ts`), так что правка механическая: заменить вызовы на
  `createUuid()`, вернуть зелёный `uuid.test.ts` и прогнать UI-тесты.
- Плагинный `appShellOverlay` монтируется после загрузки shell/identity и
  представляет собой React-слот, а не гарантированный ранний полифилл; чинить
  `crypto.randomUUID` из плагина — гонка и хак. Профессионально: core-патч
  (~26 файлов, по одной строке) или HTTPS reverse proxy.

### 3.8. Все ли правки `personal` переносятся в плагины/коннекторы/расширения

**Нет, не все.** Подробная карта — в разделе 4. В расширения переносится
основной объём (адаптеры OpenCode, TypeSafe-коннектор, фоновые функции Jev,
часть DeepSeek). В ядре остаются обязательные швы: жёсткие гейты
решений/прямой decision-провайдер, общий префикс инструкций, LAN `createUuid`,
мелкие исправления (защита заголовка, recovery fingerprint, при необходимости
DeepSeek-тариф/fast responses, обновление модели gateway в UI).

## 4. Полная карта переноса правок `personal`

Обозначения: **А** — внешний адаптер, **П** — плагин/коннектор, **Н** —
настройки без кода, **Я** — нужна правка ядра, **×** — можно убрать/сменить
поведение.

| Возможность из `personal` | Судьба | Что именно переносится / что теряется |
|---|---|---|
| OpenCode V1/V2 в `opencode_local`, изоляция запусков, учёт сессий, исправление ошибок, восстановление после exit, `--standalone`, Windows UTF-8 | **А** | Пакет уже содержит код; добавить `createServerAdapter()`, `listSkills/syncSkills`, собрать `dist`, заменить `workspace:*`. Теряется native Runner V2 (сейчас им никто не пользуется, 0 агентов `paperclip_runner`) |
| `opencode_gateway` (HTTP/SSE, V1/V2, auth, LAN HTTP, частичный вывод, JWT/identity, tools) | **А** | Пакет готов как внешний (`createServerAdapter()`), 95 тестов проходят; нужна упаковка в self-contained `dist`, установка до запуска агентов. См. 3.6 |
| Free-модели OpenCode, live-каталог, refresh | **А** + **Я (мало)** | Каталог и `listModels/refreshModels` в пакетах; в стоке нет кнопки Refresh для `opencode_gateway` и нет live-каталога/`model-probe` по `agentId` — 1–2 core-места |
| DeepSeek как first-class провайдер (маршрутизация, каталог, тариф, fast responses, баланс, reasoning effort, UI, CHECK) | **частично Н/П/Я** | В стоке `AI_PROVIDERS` — 6 значений, без `deepseek` и `typesafe`. Можно gateway-подключением (chat/messages/responses) или новым plugin managed AI harness; теряются точная цена/баланс/fast responses (plugin-маршруты явно исключены в `fast-responses.ts`), соответствие effort; для полного паритета — core-патч DeepSeek (или принять потери). 5 локальных агентов уже привязаны к `provider: deepseek`, привязку обязательно мигрировать |
| API-ключи провайдеров через loopback/OpenCode | **сток** | Большая часть уже в апстриме (#23387, #19977); специальный DeepSeek-код нужен только для DeepSeek-пути |
| Коннектор TypeSafe, `typesafe_ask`, приложения/бренд/ключ, назначения-purpose | **П** | Плагин с `connectors.provide` и app `transport: "plugin"` (`api_key`); `settingsSchema` для purpose-переключателей; credential приходит в `runContext.connection.credential`; права/согласования/аудит/секреты остаются у ядра. Имя инструмента/скиллы проверить (пространство имён плагина) |
| Автономные Jev-функции: classify, dedupe, triage, эскалация | **П** | События `issue.created/updated`, `issue.document.*` + jobs + `issue.interactions.create` + `issues.update` + `issue.comments.create`. Для фонового ключа — `secret_ref` в конфиге плагина; `similarity()` лучше заменить сравнением в JS или проверить в песочнице SQL плагина |
| `plans.gate`, `qa.acceptance` (жёсткие гейты Jev) | **Я** или **×** | Плагин не умеет блокировать до записи; предупреждение/комментарий возможен, но это не гейт. Замена — `requiredQualityReview` с одобрением человеком; если нужен автоматический Jev-вердикт — оставить core-код `decision-features` и точки вызова |
| Jev как прямой company Decision model, назначения/история, расход в бюджете | **Я** или замена | В стоке Decision model только `openai` и `openrouter` (`typesafe/jev-1.13` через OpenRouter). Прямой API можно оставить только core-патчем; расход `typesafe_ask` плагин в ledger не запишет |
| Префикс инструкций компании, CAVEMAN ULTRA по умолчанию | **Я** или **Н/П** | В стоке нет company-wide поля. Точный эквивалент — 2 поля компании + вставка в `task-context.ts` + форма настроек. Без правки: `AGENTS.md` каждому агенту, `agentInstructions` коннектора (<=2000 символов), инъекция в свой адаптер; кириллица/язык сохраняются директивой |
| Русский язык ответов | **Н/П/А** | Добавить явную русскую директиву в инструкции/коннектор. UI и системные тексты остаются английскими (см. 3.4) |
| Harness login без AI-подключения | **×** после миграции | В стоке нет режима `harness_login`; разрешён запуск без managed-привязки (свой логин harness сохраняется). Убрать привязку у 1 gateway-агента; 5 local с DeepSeek перепривязать |
| UI LAN без HTTPS (`createUuid`) | **Я** | 26 файлов в стоке + 8 недоделанных в `personal`; тест `uuid.test.ts` сейчас красный. Плагином надёжно не закрыть |
| Windows UTF-8 в OpenCode | **А** (local) / настройка узлов (gateway) | Код `windows-utf8.ts` переносится в внешний `opencode_local`; для gateway он не в адаптере: нужен `pwsh-utf8`/конфиг на каждом узле. Отдельно см. раздел 5 |
| Защита заголовка от «????» | **Я** (мало) или PR | 25 строк в `issue-title.ts`/маршруте; плагин видит уже испорченный заголовок. Полезно оставить как страховку, особенно для gateway-хостов |
| Recovery-дедуп `legacy-execution:<runId>` | **Я** (1–2 строки) или проверить | Апстрим уже проверяет `cause` + `evidence.runId` + `replay=blocked`; ваш более широкий матч по fingerprint можно оставить одной строкой или проверить сценарий на апстриме |
| LF в `.gitattributes`, eval через file URL, прочие dev-фиксы | **репозиторий/PR** | На продукт не влияет; хранить в своём репо или отправить в апстрим |
| `doc/local`, личные планы | остаётся | С ядром не конфликтует |

## 5. Решит ли `C:\CODE\_HOMELAB\tools\UTF-8` проблему UTF глобально

**Нет. Это локальный фикс только для оболочки OpenCode, и даже его текущая
копия неполная/рассинхронизирована.**

Что проверено:

- В `C:\Users\DEVELOP\.config\opencode\opencode.json` прописан
  `"shell": "C:\\Users\\DEVELOP\\.config\\opencode\\pwsh-utf8.exe"`, а не
  шаблон из `tools\UTF-8\opencode.jsonc`, где путь ведёт на
  `C:\Users\MASTER\...` (такого пользователя/каталога нет). Хэш установленного
  `pwsh-utf8.exe` не совпадает с `tools\UTF-8\pwsh-utf8.exe`; рядом есть ещё
  одна копия исходника/инструкции в `tools\ai\pwsh-utf8\`.
- Лончер действительно поднимает CP65001 и печатает кириллицу (проверено:
  `pwsh-utf8.exe -Command "Write-Output 'Привет-мир'"` выводит корректно и
  `65001`). Он помогает выводу консоли и `$OutputEncoding` в OpenCode shell.
- Но его `Setup` **не содержит** главного для JSON-запросов: он не ставит
  `$PSDefaultParameterValues['Invoke-RestMethod:ContentType']` /
  `Invoke-WebRequest` и не переписывает `application/json` на
  `application/json; charset=utf-8`. Windows PowerShell 5.1 всё ещё может
  отправить тело JSON как ASCII, и кириллица в заголовке/комментарии снова
  станет `????`. В персональном `windows-utf8.ts` эта правка есть — именно она
  решает проблему «????», а не обёртка.
- Обёртка не задаёт `PYTHONUTF8`/`PYTHONIOENCODING` (в адаптере они ставятся
  отдельно), не чинит Paperclip server/UI/другие адаптеры (Claude/Codex/process)
  и не действует на удалённые gateway-серверы, если её не разложить и не
  настроить на каждом узле (в заметке `ENCODING-SHELL-UTF8.md` её как раз
  раскладывали по узлам отдельно).
- В стоке `opencode_local` копирует каталог `%USERPROFILE%/.config/opencode`
  в per-run temp-конфиг (`prepareOpenCodeRuntimeConfig`), поэтому установленный
  `opencode.json` с `shell` туда попадёт; но сам стоковый адаптер V2 не
  поддерживает (см. 3.5). После выноса `personal`-адаптера в внешний пакет
  сильный UTF-фикс (per-run плагин + charset) будет работать и без обёртки.

Вывод: обёртку можно оставить как дополнительный слой для локального OpenCode
и узлов gateway, но **глобально в Paperclip она проблему не решает** и не
заменяет исправление charset в JSON, `PYTHONUTF8`, core-защиту заголовка и
UTF-фикс в адаптере. Стоит убрать дубль `tools\UTF-8` или синхронизировать его с
`tools\ai\pwsh-utf8`, исправить путь-заглушку и пересобрать exe.

## 6. Практика для CAVEMAN и русского без общего поля компании

Вариант без core-патча (быстро, но слабее). В «настройки организации» одной
строкой это не вписать — общего поля нет; можно только перечисленные ниже
места:

1. Взять текущий текст из `companies.agent_instructions_prefix` (732 символа,
   включён) и добавить строку про обязательный русский ответ, если нужно
   «всегда русский», а не «на языке пользователя».
2. Положить текст в коннектор TypeSafe-плагина как `agentInstructions`
   (лимит 2000 символов). Выдать подключение всем агентам. Условия:
   подключение включено/активно, у агента есть хотя бы один доступный
   инструмент подключения; при отключении подключения стиль пропадает.
3. Дополнительно/вместо: записать текст в `AGENTS.md` каждого агента
   (вкладка Instructions / `paperclipai agent instructions-file:put`).
   Для 4 gateway-агентов это не сработает через `supportsInstructionsBundle:
   false` — там либо текст в промпт внешнего адаптера, либо `AGENTS.md` на
   хосте OpenCode, либо инструкция подключения.
4. Внешний `opencode_local`/`opencode_gateway` может сам добавлять директиву в
   промпт — это надёжно для этих агентов.

Вариант с core-патчем (полный эквивалент текущего поведения): оставить поля
`agent_instructions_prefix`/`agent_instructions_enabled`, вставку в
`task-context.ts` и форму в настройках компании. В рабочей БД колонки и текст
уже есть; при апгрейде сток их просто перестанет читать.

## 7. База и данные: что проверить и почистить до перехода

Проверено по живой БД (только SELECT):

- Применено 429 записей миграций. Все текущие SQL-файлы `personal` найдены в
  БД; файлы `0000`–`0422` побайтно равны апстриму. По SHA-256 к применению
  остаётся **147 файлов апстрима `0423`–`0569`**; более ранних ожидающих нет.
- Мигратор ищет применённые миграции по SHA-256 (`packages/db/src/client.ts`),
  поэтому ваши 5 файлов `0423`–`0427` с другими именами не должны мешать
  применению стоковых `0423`–`0569`. Это **надо подтвердить прогоном на копии
  БД** — на рабочей не запускалось.

Данные, которые стоковая схема/код не примет как есть:

1. **1 gateway-агент** с `runtime_config.aiConnection.mode = "harness_login"`.
   В стоке в `aiConnectionBindingSchema` только `responsible_user`, `shared`,
   `delegated`; парсер упадёт. Убрать `aiConnection` (оставить пустым).
2. **5 локальных агентов** с `runtime_config.aiConnection.mode = "delegated"`,
   `provider: "deepseek"`, `connectionId` на DeepSeek-подключение. В стоке
   `AI_PROVIDERS` не содержит `deepseek`; перепривязать на новое
   gateway-подключение (provider `openai`, protocol `chat`, baseUrl
   `https://api.deepseek.com`) или плагинный managed harness; проверить
   `adapterConfig.model` (`paperclip/deepseek-flash` сейчас).
3. **Decision model компании** включён с `provider: "typesafe"`,
   `model: "jev-latest"`. В стоке прямой TypeSafe в Decision model не входит;
   выключить/сбросить до старта (или оставить core-патч).
4. Подключения/дефолты `deepseek` и `typesafe`:
   в БД найдены `deepseek` (`runtime_auth`), `typesafe` (`rest_api` и
   `runtime_auth`), дефолты провайдеров `deepseek` и `openai`. Ключи сохранить
   в надёжном месте, подключения отключить/удалить, после перехода пересоздать
   через TypeSafe-плагин / gateway-подключение.
5. `companies.agent_instructions_prefix/enabled` — колонки останутся, сток их
   читать не будет. Сохранить текст до перехода.
6. Gateway-агенты: 3 без AI-привязки, 1 с `harness_login`; все 4 с
   `version: "v2"` и секретом пароля. После установки внешнего адаптера
   конфигурация должна сохраниться; проверить, что пароль читается из secrets.
7. Локальные агенты: 5 `opencode_local`, модель `paperclip/deepseek-flash`;
   после внешнего адаптера и смены привязки проверить, что модель доступна и
   цена/расход считаются ожидаемо.

Перед любыми действиями: остановить сервер, снять свежую копию БД и
`C:\PAPERCLIP` (включая `secrets/master.key`); автоматические бэкапы есть, но
для перехода нужна отдельная именованная копия.

## 8. Рекомендуемое решение и порядок

### Вариант A (рекомендуется): upstream + внешние расширения + тонкие core-патчи

1. Зафиксировать сток на `e4889f9881` (или более новом проверенном теге) в
   отдельной ветке/репозитории.
2. Отдельный репозиторий расширений:
   - внешний `opencode_local` (override) из `personal` с `createServerAdapter`,
     V2, free-models, windows-utf8, session-usage; потеря Runner V2 (сейчас
     не используется);
   - внешний `opencode_gateway` из `personal` (self-contained пакет);
   - плагин `typesafe-jev` (коннектор `transport: plugin`, инструмент,
     purposes, фоновые jobs/события, страница настроек/расхода, секрет-ref);
   - при желании — плагин DeepSeek managed harness / AI provider.
3. Тонкая core-ветка только с тем, что не выносится:
   - `createUuid` во всех 26 UI-файлах (+ тест) — **обязательно для LAN**;
   - префикс инструкций компании (поля/миграции/вставка/форма) — если нужен
     прежний охват;
   - `plans.gate` / `qa.acceptance` + прямой Jev decision provider — если
     нужны именно блокирующие авто-вердикты;
   - обновление модели gateway в UI + live-каталог/`model-probe` — если нужен
     полный паритет с `personal`;
   - при необходимости точный DeepSeek (тариф/fast responses), защита
     заголовка, recovery fingerprint.
   Эти патчи — единицы файлов/мелкие участки, а не 167 конфликтующих файлов;
   их проще поддерживать и отправлять в апстрим PR (LAN-фикс и мелочи у
   апстрима уже частично есть — `createUuid` и i18n-каркас).
4. Прототип на тестовой копии БД: установить адаптеры, плагин, выполнить
   подготовку данных, применить 147 миграций, пройти приёмку. Только потом
   рабочий сервер.

### Вариант B: чистый сток + расширения, без core-патчей

Работает, если отказаться/изменить:

- жёсткие `plans.gate` / `qa.acceptance` (заменить предупреждением/человеком);
- прямой Jev в Decision model (OpenRouter Jev или плагин);
- общий префикс компании (перейти на инструкции агентов/коннектора);
- русский UI (остаётся английский; русский только ответы агентов);
- LAN HTTP без HTTPS (часть действий UI падает — надо HTTPS или всё же
  core-патч `createUuid`);
- точный DeepSeek/fast responses/баланс (gateway или managed-harness плагин);
- Runner V2 для OpenCode.

### Вариант C: продолжать `personal` и вливать апстрим

Не рекомендуется: 93 конфликта, 147 миграций и растущий разрыв; именно эта
схема уже привела к 4000+ коммитам отставания.

## 9. Что ещё не доказано и требует прототипа

1. Внешний `opencode_local` и `opencode_gateway` загружаются на Windows из
   локальной папки на чистом стоке (таймаут загрузки 10 с; нужен self-contained
   `dist`; проверить `normalizeLocalPath`/`wslpath` при установке).
2. `AgentBasicsDialog` и форма агента стока создают/редактируют внешние типы
   адаптеров; `getConfigSchema` и `listModels/refreshModels` работают для
   `opencode_gateway`; кнопка Refresh без core-патча отсутствует.
3. Run JWT, `runtimeMcp`/`runtimeTools`, Stop/таймаут/продолжение сессии
   gateway на стоке (код флаги поддерживает, живой прогон на чистом инстансе не
   делался).
4. Плагин TypeSafe: connector `transport: plugin`, credential в `executeTool`,
   фоновый job с `secret_ref`, `similarity` (заменить/проверить), доставка
   `agentInstructions` в UI и в промпт, отсутствие гонки/пропусков событий.
5. Миграция 147 файлов на копии живой БД; отсутствие конфликтов с вашими
   колонками/данными; чтение секретов после переноса.
6. Подсчёт стоимости/токенов DeepSeek на стоковом gateway/managed-harness и
   корректность модели `paperclip/deepseek-flash` для 5 локальных агентов.
7. Русская локализация UI — отдельная оценка; в текущем объёме не входит.

## 10. Опорные файлы и факты для повторной проверки

- Сток: `packages/adapters/opencode-local/src/index.ts` (нет V2/версий),
  `server/src/adapters/registry.ts` (встроенный `opencode_local` V1),
  `server/src/services/heartbeat/runtime-execution.ts` (`supportsLocalAgentJwt`,
  `runtimeToolDelivery ?? "invocation_context"`),
  `server/src/routes/agents.ts` (`/adapters/:type/models`, refresh),
  `ui/src/components/AgentConfigForm.tsx` (`supportsAdapterModelRefresh`),
  `ui/src/pages/AgentDetail.tsx`/`ConnectionInstructions.tsx`,
  `ui/src/i18n/index.ts` + `locales/ru.json`,
  `packages/shared/src/ai-connections.ts` (`AI_PROVIDERS`),
  `packages/shared/src/ai-provider-plugin.ts`,
  `server/src/services/ai-provider-plugin.ts`,
  `server/src/services/fast-responses.ts` (исключение plugin-маршрутов),
  `server/src/services/required-quality-review.ts` (`human_only`),
  `packages/shared/src/constants.ts` (`PLUGIN_EVENT_TYPES`,
  `PLUGIN_DATABASE_CORE_READ_TABLES`),
  `server/src/services/plugin-host-services.ts`,
  `packages/db/src/client.ts` (хэши миграций).
- `personal`: `packages/adapters/opencode-gateway/*` (95 тестов),
  `packages/adapters/opencode-local/*` (V2/UTF/free-models/session-usage),
  `packages/adapters/opencode-local/src/index.ts` (нет `createServerAdapter`),
  `ui/src/lib/uuid.test.ts` (падает на 8 файлах),
  `server/src/services/decision-features.ts`,
  `packages/shared/src/ai-connections.ts` (`harness_login`,
  `deepseek/typesafe`),
  `doc/agent-instructions-prefix.md`.
- Живые проверки: `/api/health` на 3100, `opencode --version` = 2.6.6,
  слушающие `:4096` на localhost и 115–119, SQL-выборки по БД (числа выше),
  `git merge-tree personal upstream/master`, сравнение SHA-256 файлов
  миграций.
- Внешние статусы PR: #13713 open/design hold, #15715/#15585/#15921 closed
  unmerged.
