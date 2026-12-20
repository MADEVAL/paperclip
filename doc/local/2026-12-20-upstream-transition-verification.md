# Проверка перехода `personal` → стоковый upstream (2026-12-20)

Проверка кодом и проверками живого стенда. Рабочий сервер, база `paperclip` и
ветка `personal` не изменялись; прототип стока с HTTPS развёрнут отдельно
(ветка `personal-stock`, worktree `C:\CODE\paperclip-stock`, БД-копия
`paperclip_stock`, home `C:\PAPERCLIP-STOCK`). Это обновление и проверка
[2026-12-19-upstream-merge-audit.md](2026-12-19-upstream-merge-audit.md).

## 0. Короткий ответ

**После ваших уточнений от 2026-12-20 ответ стал проще: «чистый сток +
отдельный репозиторий расширений» теперь покрывает почти всё, а обязательный
слой правок ядра можно свести к нулю или почти к нулю.** Изначально он был
нужен из-за жёстких Jev-гейтов, прямого Decision model, русского UI и LAN без
HTTPS; вы эти ограничения сняли/изменили (см. 0.1). Остаются не код-задачи, а
эксплуатационные требования: HTTPS в LAN, исправление алиасов в UTF-обёртке и
её раскладка по узлам, а также честный выбор по DeepSeek-цене/fast responses.

Причины, проверенные кодом:

1. Сейчас в рабочей базе **все 9 агентов — OpenCode**: 4 `opencode_gateway` и
   5 `opencode_local`. В стоке нет `opencode_gateway`, а встроенный
   `opencode_local` поддерживает только OpenCode 1.x, тогда как на машине стоит
   CLI `2.6.6`. Значит, оба адаптера должны стать внешними пакетами.
2. У стока есть внешние адаптеры, `connectors.provide`, плагинные инструменты,
   фоновые jobs, события, `agentInstructions` у коннектора, секреты,
   UI-страницы и generic managed AI harness для провайдеров. Этого достаточно
   для вынесения основной массы вашего кода.
3. Требуют решения вне плагинов: **кириллица в потоках данных** (UTF-обёртка и
   адаптеры), **HTTPS для UI в LAN** (или core-патч `createUuid`), **гарантия
   присутствия CAVEMAN в каждом запросе** (скилл сам по себе её не даёт), а
   также **DeepSeek**: баланс — в плагине, но точная цена/fast responses —
   отдельный вопрос.

## 0.1. Ваши решения от 2026-12-20 и что они меняют

| Ваше решение | Что это меняет в плане |
|---|---|
| Отдельный репозиторий под все расширения | Принято. В нём: `opencode-local` (override), `opencode-gateway`, плагин `typesafe-jev`, плагин моделей/баланса OpenCode/DeepSeek, скиллы. Ядро не разрастается |
| Английский UI принимается; важна кириллица во всех потоках данных | Снимает требование русской локализации UI. Вместо этого — проверка и починка UTF-8 на всех путях (раздел 5) |
| Ограниченная роль Jev (как описано) | Снимает необходимость core-патча `plans.gate` / `qa.acceptance` и прямого Jev в company Decision model. Jev остаётся плагином: инструмент, фоновые classify/dedupe/triage/эскалации, предупреждение по плану, человеческий `requiredQualityReview` для критичного |
| Выбор и обновление моделей OpenCode — в плагине/расширении, локально и gateway | Снимает обязательный core-патч кнопки Refresh в форме агента. Общий каталог Zen/Go + `models.dev` живёт в extension-репо; UI плагина обновляет список и может применять выбранную модель всем OpenCode-агентам. Оговорка: модель должна быть подключена на каждом gateway-хосте |
| Переписанный `C:\CODE\_HOMELAB\tools\UTF-8` | Проверен заново: исходник синхронизирован с каноном, exe совпадает с установленным; большинство проблем закрыто, но найден реальный баг с алиасами `irm`/`iwr` и остаются края (`-File`, `-Command -`) — см. раздел 5 |
| HTTPS в LAN на Windows 10 вместо «только HTTP» | Да, организуется. Тогда secure context включает `crypto.randomUUID`, и 26 UI-файлов можно не патчить; нужен reverse proxy с внутренним CA и настройка Paperclip под HTTPS (см. 3.7) |
| CAVEMAN отдельным скиллом каждому сотруднику | Скилл **не гарантирует** попадание директивы в каждый запрос (модель может не загрузить его). Для 100% запросов директиву надо встраивать always-on: в `AGENTS.md`/инструкции агента, в инструкции коннектора или в оба внешних OpenCode-адаптера; скилл — дополнительно (см. 6) |
| Баланс DeepSeek в плагине | Принято: плагин может показывать баланс и расход через DeepSeek API/secret_ref. Точная цена в ledger Paperclip и fast responses через plugin-managed маршрут по-прежнему не пишутся; через gateway-подключение fast responses кодом стока поддерживаются, цену надо проверить прототипом (см. 4 и 9) |
| Runner для OpenCode V2 в плагине не обязателен; текущая ферма устраивает | Нативный Runner-драйвер плагином не добавляется, но и не нужен: текущая ферма — это автоматически поднятые `opencode serve` на узлах, к которым подключается `opencode_gateway`. Внешний gateway-адаптер сохраняет это поведение. См. 3.5 и 3.6 |
| Прототипы разрешены | Добавлен план прототипа в разделе 8; после него отчёт можно переводить в реализацию |

**Рекомендуемая схема теперь:** закреплённый `upstream/master` + отдельный
репозиторий расширений + HTTPS на LAN + исправленная UTF-обёртка на узлах +
always-on инструкция CAVEMAN. Core-патч становится **опциональным** (мелкие
страховки: защита заголовка от «????», recovery fingerprint, точная цена
DeepSeek, встроенная кнопка Refresh, native Runner V2 — только если они
понадобятся). Если нужен буквально нулевой core-патч — это теперь реально при
выполнении условий выше.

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
| Ветка прототипа | `personal-stock` от `upstream/master` `e4889f9881`, локально и в `origin`; worktree `C:\CODE\paperclip-stock` |
| Приватный репо расширений | `MADEVAL/paperclip-extensions` (private), локально `C:\CODE\paperclip-extensions`; инструкции и `deploy/stock-https/` |
| Прототип стока | `C:\PAPERCLIP-STOCK`, БД `paperclip_stock` (копия `paperclip`), backend `127.0.0.1:3200`, Caddy HTTPS `https://192.168.0.115:443`, tasks `PaperclipStockRun/Caddy/Health` |
| Миграции на копии БД | **147 применены успешно** (`0423`–`0569`), health `commit=e4889f9881...`, вход/UI/компании работают |
| Проверка HTTPS с NODE-1 | `192.168.0.116`: health 200 (commit `e4889f9881...`), UI 200 + HSTS, login 200, `/api/companies` 200 `GLOBUS.studio`; порт 3200 с LAN закрыт |
| Восстановление после сбоя | kill backend node -> watchdog поднял за 91 с; kill caddy -> поднял за 15 с |
| PR в апстриме | #13713 TypeSafe — открыт, обновлён 2026-12-13 (design hold); #15715 OpenCode V2, #15585 DeepSeek, #15921 UTF-8 Windows — закрыты без слияния 2026-11-03 |

Примечание 2026-12-20 19:17 UTC: апстрим ушёл вперёд на 12 коммитов
(`e4889f9881..203cb22bd1`, lockfile/runner/skills; миграций и UI-файлов нет).
Ветка `personal-stock` и worktree `C:\CODE\paperclip-stock` обновлены до
`203cb22bd1`, `pnpm install --frozen-lockfile` выполнен, прототип перезапущен:
`/api/health` отдаёт `commit=203cb22bd14972d842c7b5db2151f2a5f4dce04c`.

Ограничение проверки: живая миграция 147 файлов проверена на копии БД
(`paperclip_stock`) и прошла успешно; прототип HTTPS стока и вход проверены с
другой машины. Прототип внешних адаптеров OpenCode, плагинов TypeSafe/моделей/
баланса и UTF-обёртки после фикса `irm`/`iwr` ещё не выполнялся.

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

Итог по требованию 2 (с учётом вашего согласия на ограниченную роль Jev):

- **Принято:** фоновые классификация, дубликаты, triage, вопросы борду,
  инструмент агента — плагин закрывает; предупреждение по плану (события
  документа `plan`, комментарий/интеракция до принятия) — плагин; финальную
  проверку важных результатов делает человек через `requiredQualityReview`
  (или другой агент-проверяющий через штатную политику исполнения).
- **Не требуется:** core-патч `decision-features.ts` / прямого Jev в company
  Decision model / жёстких `plans.gate` / `qa.acceptance`. Эти функции в
  апстрим не переносятся. Расход Jev остаётся виден на странице плагина, но не
  в бюджете ядра; если бюджетный учёт Jev когда-то понадобится — это отдельный
  core-патч.
- **Важно про `typesafe` в БД:** существующую Decision model компании всё равно
  надо выключить/сбросить до перехода (см. 7), даже если Jev-гейты больше не
  нужны.

### 3.3. Gateway с выбором модели, free-моделями и обновлением списка

**С учётом вашего решения «выбор и обновление моделей — в плагине/расширении»
это закрывается без core-патча: общий каталог моделей Zen/Go + `models.dev`
используется обоими внешними адаптерами (local и gateway), а страница плагина
показывает каталог, делает Refresh и умеет применить выбранную модель ко всем
OpenCode-агентам. Встроенная кнопка Refresh в форме агента остаётся необязательным
core-патчем, если позже захотите её вернуть.**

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

Как устроить без core-патча под ваше требование:

1. В extension-репо вынести **один общий модуль каталога** (`opencode` Zen/Go +
   `models.dev` + TTL + `refresh`), который импортируют и `opencode_local`, и
   `opencode_gateway`. Все агенты видят одинаковый список free/платных моделей.
2. Плагин (UI-страница `page`/`settingsPage` + `apiRoutes`) показывает список,
   кнопку Refresh (дергает адаптерный каталог/`GET .../models?refresh=1` или
   свой кэш) и выбранную модель. UI-плагин исполняется same-origin в Paperclip
   и может через обычный Paperclip API применить модель ко всем OpenCode-агентам
   (`PATCH` агента по правам текущего пользователя); worker плагина сам менять
   конфиг чужих агентов не умеет — это делает UI-кнопка под правами доступа.
3. Модель в Paperclip хранится **на агенте** (`adapterConfig.model`), поэтому
   «одна выбранная модель для всех gateway» = плагин записывает один id всем
   OpenCode-агентам. Но каталог Zen/Go общий, а фактическая доступность модели
   зависит от провайдеров, подключённых **на каждом** gateway-хосте
   (`opencode auth`/config). Если все узлы фермы настроены одинаково (сейчас
   все используют `opencode/deepseek-v4.1-flash-free`) — выбор справедлив для
   всех; иначе конкретный хост вернёт ошибку модели. Для проверки можно
   добавить в прототип пробный запрос `GET /api/model` к каждому узлу.
4. Если позже захотите встроенную кнопку Refresh и «Check model» в карточке
   агента — это 1–2 места core-патча (или PR в апстрим), не блокер.

### 3.4. Русский язык: UI английский принят, важна кириллица в данных

**UI остаётся английским — это принято. Русские ответы агентов и целостность
кириллицы во всех потоках данных — отдельная задача, она решается настройками,
адаптерами и UTF-слоем, а не локализацией UI.** Вписать общий системный промпт
в настройки организации (`Company Settings`) на стоке нельзя: такого поля у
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

- ответы агентов на русском — **да, always-on инструкцией** (не только
  скиллом — см. 6);
- UI, системные сообщения и ошибки остаются английскими — **принято**; это не
  блокер перехода;
- кириллица в **потоках данных** (заголовки, комментарии, документы, задачи,
  shell, файлы, JSON, Python) должна быть проверена по всем путям — отдельный
  раздел 5; это главное, что остаётся чинить, и это не про UI-локаль.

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

**Про Runner и ферму `C:\CODE\_HOMELAB\tools\paperclip`:**

- Ферма уже работает не через Paperclip Runner, а через **автоматически
  запущенные `opencode serve` на узлах** (задача `PaperclipOpenCode`,
  `serve-v2.cmd` → `npx -y @opencode/cli@latest serve --hostname 0.0.0.0
  --port 4096`, `C:\OPENCODE\work` на узле). Paperclip подключается к ним как
  `opencode_gateway` по `http://<ip>:4096` с basic-auth; это и есть текущий
  рабочий механизм, он полностью сохраняется внешним адаптером.
- Нативный `paperclip_runner` — это другой механизм: он сам запускает и
  супервизит процесс провайдера (Rust runner, закрытый каталог провайдеров),
  а не подключается к уже работающему HTTP-серверу OpenCode. Плагин **не может
  добавить native Runner-драйвер OpenCode V2**; plugin `environmentDrivers` —
  это провайдеры вычислительных окружений/песочниц, а не привязка к вашим
  существующим `opencode serve`.
- Вам это и не нужно: ваши 4 gateway-агента и 5 local-агентов сейчас не
  используют `paperclip_runner`; «как сейчас» = gateway-адаптер к ферме. Если
  когда-то понадобятся тёплые Runner-сессии для локального OpenCode V2, это
  будет отдельный core-драйвер в апстриме (можно предложить PR), а не плагин.
- Локальный OpenCode V2 работает через внешний override `opencode_local`; для
  него `apiBaseUrl`/ферма не нужны — он запускает CLI на DEVELOP. Автозапуск
  серверов фермы остаётся как есть; после обновления UTF-обёртки её нужно
  разложить на все узлы (сейчас на DEVELOP установлен обновлённый exe, на
  узлах надо проверить/обновить).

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

### 3.7. UI по LAN: HTTPS вместо «только HTTP»

**Да, на Windows 10 можно организовать HTTPS для локальной сети.** Это снимает
всю проблему secure-context (`crypto.randomUUID` работает на HTTPS) и убирает
необходимость патчить 26 UI-файлов. Вариант «оставить HTTP» тоже возможен, но
только с core-патчем `createUuid` (см. ниже).

Рабочая схема на Windows 10:

1. Поставить **Caddy** (проще всего, один exe) или nginx/IIS; слушать
   `https://paperclip.lan:443` (или `:8443`), проксировать на Paperclip
   `http://127.0.0.1:3100`.
2. Серверный сертификат — внутренний CA:
   - Caddy с `tls internal` создаёт свой корневой CA;
   - либо `mkcert -install` + `mkcert paperclip.lan 192.168.0.115`;
   - корневой сертификат импортировать в «Доверенные корневые центры» на
     клиентских Windows/телефонах (или раздать через GPO). Без доверия браузер
     даст предупреждение/не даст secure context.
3. В DNS/`C:\Windows\System32\drivers\etc\hosts` клиентов указать
   `paperclip.lan → 192.168.0.115` (лучше внутренний DNS). Для IP-адреса без
   имени сертификат с IP SAN тоже работает, но имя удобнее.
4. Paperclip: рекомендуется слушать loopback (`PAPERCLIP_BIND=loopback`,
   `HOST=127.0.0.1`) и отдавать наружу только через proxy; либо оставить
   `lan`, но firewall закрыть 3100 снаружи. Для корректных редиректов,
   cookie/WS и HSTS задать:
   - `PAPERCLIP_PUBLIC_URL=https://paperclip.lan`
     (или `auth.publicBaseUrl` в `config.json`);
   - `PAPERCLIP_AUTH_BASE_URL_MODE=explicit` (если public URL задан, режим и
     так становится `explicit`, но лучше явно);
   - `PAPERCLIP_ALLOWED_HOSTNAMES=paperclip.lan,192.168.0.115,localhost,127.0.0.1`;
   - `TRUST_PROXY=loopback` (proxy на той же машине; для внешнего proxy — его
     подсеть CIDR), иначе Paperclip не увидит `X-Forwarded-Proto: https` и
     будет считать запрос HTTP (не выставит HSTS, возможны неверные origin);
   - proxy должен передавать `X-Forwarded-Proto https`, `X-Forwarded-For`,
     `Host` исходный, поддержать WebSocket/SSE (Caddy `reverse_proxy` умеет
     из коробки).
5. Проверить: `https://paperclip.lan/api/health`, вход, отправка сообщения,
   решения, Inbox, плагины, WebSocket; в DevTools `window.isSecureContext ===
   true`.

Кодовая проверка стока подтверждает: при HTTPS (`X-Forwarded-Proto: https` или
`PAPERCLIP_PUBLIC_URL` с `https://`) Paperclip выставляет HSTS
(`doc/DEPLOYMENT-MODES.md`), а `/auth` учитывает origin; для `authenticated +
private` bind `loopback` за reverse proxy — рекомендуемый режим по документации
стока.

**Проверено прототипом 2026-12-20:** Caddy 2.11.9 с `tls internal` выпускает
сертификат с IP SAN для `192.168.0.115`; Paperclip стока слушает только loopback
`127.0.0.1:3200`, Caddy — `:443`. `TRUST_PROXY=loopback`,
`PAPERCLIP_PUBLIC_URL=https://192.168.0.115`,
`PAPERCLIP_AUTH_BASE_URL_MODE=explicit`,
`PAPERCLIP_ALLOWED_HOSTNAMES=192.168.0.115,DEVELOP,localhost,127.0.0.1`. С NODE-1
(`192.168.0.116`) после импорта корня Caddy в `LocalMachine\Root`:
`GET /api/health` 200 с `commit=e4889f9881...`, `GET /` 200 HTML + HSTS,
`POST /api/auth/sign-in/email` 200, `GET /api/companies` 200 `GLOBUS.studio`;
порт 3200 с LAN закрыт. Нюанс Windows: `curl.exe` (Schannel) требует
`--ssl-no-revoke`, `Invoke-WebRequest` работает без флага. Механизм и файлы —
раздел 11, `C:\CODE\paperclip-extensions\deploy\stock-https`.

Если вы всё же хотите **только HTTP без TLS**: нужна упомянутая core-правка
`createUuid` (26 файлов в стоке + 8 оставшихся в `personal`); плагином это
надёжно не решается. С HTTPS core-патч для LAN не нужен.

Справка по HTTP-варианту (если решите всё же не внедрять HTTPS):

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

**С учётом ваших решений — да, все нужные вам функции переносятся в
расширения/настройки; в ядре остаются только необязательные страховки, а не
обязательные швы.** Подробная карта — в разделе 4. Внешние адаптеры OpenCode
(local + gateway), TypeSafe/Jev-плагин (ограниченная роль), DeepSeek-баланс и
модели OpenCode (плагин/общий каталог), CAVEMAN (always-on инструкции/адаптеры,
скилл дополнительно), UTF-8 (обёртка + адаптер) — всё вне ядра. Опционально
можно оставить/предложить в апстрим мелкие патчи: защита заголовка от «????»,
recovery fingerprint, встроенная кнопка Refresh, native Runner V2, точная цена
DeepSeek/fast responses. Подробности и оговорки — в таблице раздела 4.

### 3.9. Claude Code: локально и по гейтвею

**Локально — да, в стоке есть `claude_local`. «Claude gateway» как отдельного
адаптера в стоке нет; по сети фермы как OpenCode его подключить нельзя без
отдельного сервиса/окружения, но есть штатные альтернативы.**

Проверено кодом стока:

- `claude_local` — полноценный встроенный адаптер: `runtimeToolDelivery:
  "native_mcp"`, `supportsLocalAgentJwt: true`,
  `supportsInstructionsBundle: true`, `instructionsPathKey:
  "instructionsFilePath"`, скиллы (`listSkills/syncSkills`), сессии, модели
  (`listModels/refreshModels`), `getConfigSchema`, `getQuotaWindows`,
  `loginCapability`, движки CLI/ACP (`engine: "cli"|"acp"`). Локально Claude
  Code работает с подпиской/API-ключом или через managed AI connection.
- **LLM gateway (не execution gateway):** Claude Code поддерживает
  Anthropic-совместимый gateway через `ANTHROPIC_BASE_URL`/managed routing
  (`doc/connections/AI-CONNECTIONS.md` ссылается на Claude gateways). В стоке
  есть AI-подключения `Messages API` с произвольным HTTPS/private LAN baseUrl —
  можно направить `claude_local` на Anthropic-совместимый прокси, OpenRouter,
  DeepSeek `/anthropic` и т.п. Это не то же самое, что `opencode_gateway`:
  здесь гейтвеем является endpoint модели, а процесс Claude Code всё равно
  запускается на машине/окружении агента.
- **Удалённое исполнение Claude Code:** сток умеет запускать `claude_local` в
  удалённых окружениях (SSH/песочница/Paperclip Runner) — процесс Claude Code
  живёт на узле. Но автоматически поднятые на ферме `opencode serve :4096`
  **не являются Claude Code gateway**: их API (`/api/session`, `/api/info`)
  понимает только OpenCode-адаптер, не Claude Code CLI. Чтобы «как OpenCode»
  по сети, нужно либо ставить Claude Code на узлы и использовать SSH/штатное
  окружение/свой HTTP-сервис-обёртку (внешний адаптер/плагин environment
  driver), либо работать с Claude-моделью через OpenCode gateway (это будет
  агент OpenCode с моделью Claude, а не Claude Code CLI).
- **Windows-особенность:** `claude_local` на Windows требует проверки
  установленного Claude Code CLI (и его shell/окружения); для кириллицы
  отдельный `pwsh-utf8` OpenCode-обёртки не применяется — нужен тест Claude
  Code и core-защита заголовка остаётся полезной. Прототип Claude Code на
  локальной машине и, при желании, на одном узле по SSH — в плане прототипа.

## 4. Полная карта переноса правок `personal`

Обозначения: **А** — внешний адаптер, **П** — плагин/коннектор, **Н** —
настройки без кода, **Я** — нужна правка ядра, **×** — можно убрать/сменить
поведение.

| Возможность из `personal` | Судьба | Что именно переносится / что теряется |
|---|---|---|
| OpenCode V1/V2 в `opencode_local`, изоляция запусков, учёт сессий, исправление ошибок, восстановление после exit, `--standalone`, Windows UTF-8 | **А** | Пакет уже содержит код; добавить `createServerAdapter()`, `listSkills/syncSkills`, собрать `dist`, заменить `workspace:*`. Теряется native Runner V2 (сейчас им никто не пользуется, 0 агентов `paperclip_runner`) |
| `opencode_gateway` (HTTP/SSE, V1/V2, auth, LAN HTTP, частичный вывод, JWT/identity, tools) | **А** | Пакет готов как внешний (`createServerAdapter()`), 95 тестов проходят; нужна упаковка в self-contained `dist`, установка до запуска агентов. См. 3.6 |
| Free-модели OpenCode, live-каталог, refresh | **А + П** (core-патч не обязателен) | Общий каталог Zen/Go + `models.dev` в extension-репо для local и gateway; плагин даёт страницу выбора/Refresh и может применить модель всем OpenCode-агентам. Встроенная кнопка Refresh/`model-probe` в форме агента — только опциональный core-патч/PR. Оговорка: модель должна быть подключена на каждом gateway-хосте |
| DeepSeek: маршруты, ключ, модели, баланс в плагине | **Н/П** (баланс — **П**) | Штатное AI-подключение gateway (`Messages API`/`Chat`/`Responses` с baseUrl DeepSeek) или plugin managed AI harness; плагин показывает баланс через DeepSeek API/secret_ref. **Оговорка:** точная цена в ledger и fast responses через plugin-маршрут недоступны (`fast-responses.ts` исключает `routing.kind === "plugin"`); через gateway-подключение fast responses кодом стока поддерживаются, но цену DeepSeek надо проверить прототипом. 5 локальных агентов уже привязаны к `provider: deepseek`, привязку обязательно мигрировать на gateway/managed-подключение. Если нужна точная цена — небольшой core-патч тарифа/или принять приблизительную |
| Runner V2 для OpenCode / ферма | **А** (текущая схема) / **Я** (только если нужен native Runner) | Текущая ферма — автозапуск `opencode serve` на узлах; Paperclip подключается как `opencode_gateway` по HTTP, это сохраняется внешним адаптером. Нативный `paperclip_runner` плагин добавить не может и он не нужен: 0 агентов `paperclip_runner`. Для локального V2 native warm-сессии — только core-драйвер, если понадобятся |
| API-ключи провайдеров через loopback/OpenCode | **сток** | Большая часть уже в апстриме (#23387, #19977); специальный DeepSeek-код нужен только для DeepSeek-пути |
| Коннектор TypeSafe, `typesafe_ask`, приложения/бренд/ключ, назначения-purpose | **П** | Плагин с `connectors.provide` и app `transport: "plugin"` (`api_key`); `settingsSchema` для purpose-переключателей; credential приходит в `runContext.connection.credential`; права/согласования/аудит/секреты остаются у ядра. Имя инструмента/скиллы проверить (пространство имён плагина) |
| Автономные Jev-функции: classify, dedupe, triage, эскалация | **П** | События `issue.created/updated`, `issue.document.*` + jobs + `issue.interactions.create` + `issues.update` + `issue.comments.create`. Для фонового ключа — `secret_ref` в конфиге плагина; `similarity()` лучше заменить сравнением в JS или проверить в песочнице SQL плагина |
| `plans.gate`, `qa.acceptance` (жёсткие гейты Jev) | **×** (принято) | С ограниченной ролью Jev не нужны. Плагин даёт предупреждение по документу `plan` и фоновые функции; для критичных задач — `requiredQualityReview` (одобрение человеком). Core-код `decision-features` не переносится |
| Jev как прямой company Decision model, назначения/история, расход в бюджете | **× / П** (принято) | Прямой Decision model в ядре не нужен; плагин ведёт свою историю/настройки и показывает расход. В стоке при желании остаётся Jev через OpenRouter; бюджетный ledger `typesafe_ask` не ведётся |
| Общий префикс компании / CAVEMAN ULTRA | **Н/П/А** (core-патч не обязателен) | Точный эквивалент — 2 поля компании + `task-context.ts` + форма, если захочется. Без правки: always-on директива в `AGENTS.md` каждому агенту (Claude/OpenCode local читают instructions bundle), в `agentInstructions` коннектора и/или прямо в оба внешних OpenCode-адаптера; скилл caveman — дополнительно, но не единственный носитель. Текущий текст 732 символа сохранить |
| Русский язык ответов | **Н/П/А** | Явная русская директива в always-on инструкции/коннектор/адаптер. UI и системные тексты остаются английскими — принято (см. 3.4) |
| Кириллица во всех потоках данных | **Н/А + исправленная UTF-обёртка** | OpenCode shell: обновлённый `pwsh-utf8` на DEVELOP и всех узлах фермы (после фикса алиасов); `opencode_local`: встроенный UTF-плагин адаптера + charset; Paperclip API/UI/JSON — UTF-8 по умолчанию; Claude Code — проверить прототипом; страховка `issue-title` — опциональный core-патч |
| Harness login без AI-подключения | **×** после миграции | В стоке нет режима `harness_login`; разрешён запуск без managed-привязки (свой логин harness сохраняется). Убрать привязку у 1 gateway-агента; 5 local с DeepSeek перепривязать |
| UI LAN: HTTPS или HTTP | **Н** (HTTPS, принято) / **Я** (если строго HTTP) | На Windows 10 ставится Caddy/nginx/IIS с внутренним CA (`mkcert`/Caddy internal) и доверенным корнем на клиентах; Paperclip за proxy: `PAPERCLIP_PUBLIC_URL=https://...`, `auth.baseUrlMode=explicit`, `TRUST_PROXY=loopback`, `allowedHostnames`. С HTTPS `crypto.randomUUID` работает без правки 26 файлов. Без TLS — core-патч `createUuid` (в `personal` ещё 8 файлов, тест `uuid.test.ts` красный) |
| Windows UTF-8 в OpenCode | **А** (local) / настройка узлов (gateway) | Код `windows-utf8.ts` переносится в внешний `opencode_local`; для gateway он не в адаптере: нужен обновлённый `pwsh-utf8.exe`/`opencode.json` на каждом узле; в обёртке исправить алиасы `irm`/`iwr` (см. раздел 5) |
| Защита заголовка от «????» | **Я** (мало, опционально) или PR | 25 строк в `issue-title.ts`/маршруте; плагин видит уже испорченный заголовок. Полезно оставить как страховку, особенно для Claude Code/gateway-хостов, но при исправленном UTF-слое не обязательна |
| Recovery-дедуп `legacy-execution:<runId>` | **Я** (1–2 строки) или проверить | Апстрим уже проверяет `cause` + `evidence.runId` + `replay=blocked`; ваш более широкий матч по fingerprint можно оставить одной строкой или проверить сценарий на апстриме |
| LF в `.gitattributes`, eval через file URL, прочие dev-фиксы | **репозиторий/PR** | На продукт не влияет; хранить в своём репо или отправить в апстрим |
| `doc/local`, личные планы | остаётся | С ядром не конфликтует |

## 5. Проверка переписанной UTF-обёртки `C:\CODE\_HOMELAB\tools\UTF-8`

**Стало существенно лучше: большая часть претензий снята.** Исходник
`tools\UTF-8\pwsh-utf8.cs` теперь побайтно совпадает с
`tools\ai\pwsh-utf8\PwshUtf8.cs` (одинаковый SHA-256), `pwsh-utf8.exe` в
`tools\UTF-8` совпадает с установленным в
`C:\Users\DEVELOP\.config\opencode\pwsh-utf8.exe`; шаблон `opencode.jsonc`
исправлен на `C:\Users\<user>\.config\opencode\pwsh-utf8.exe`. **Но это
по-прежнему только слой OpenCode shell, не глобальный UTF-8 Paperclip, и в
обёртке остался реальный баг с алиасами PowerShell.**

Что реально проверено запуском:

- На DEVELOP **PowerShell 7 не установлен** (`pwsh` не найден, ни
  `%LOCALAPPDATA%\Microsoft\WindowsApps\pwsh.exe`, ни
  `C:\Program Files\PowerShell\7\pwsh.exe`), поэтому обёртка фактически
  запускает **Windows PowerShell 5.1.19041.6456**. Это важный тестовый случай:
  всё ниже проверено именно на 5.1.
- Лончер ставит CP65001, задаёт `[Console]::OutputEncoding/InputEncoding`,
  `$OutputEncoding`, `PYTHONUTF8=1`, `PYTHONIOENCODING=utf-8`, восстанавливает
  кодовую страницу в `finally`.
- Кавычки в аргументах сохраняются, кириллица в stdout/stderr цела:
  `Write-Output "Привет-мир"` через `spawn` с аргументами `['-NoProfile',
  '-Command', ...]` вернул `Привет-мир` без искажений.
- JSON-фикс работает для канонических имён командлетов:
  `Invoke-RestMethod -Body ($obj | ConvertTo-Json) -ContentType "application/json"`
  и вариант без `-ContentType` отправили на тестовый HTTP-сервер
  `Content-Type: application/json; charset=utf-8` и тело
  `{"title": "Привет-мир"}` корректно.
- `-EncodedCommand`/`e`/`ec`/`enc` декодируется, получает setup и кодируется
  обратно; `-Command -` получает setup первой строкой в stdin; `/Command` и
  `/c` распознаются; пустой аргумент теперь квотируется (`""`).

**Найденный баг (нужно исправить):** проверки `invoke-(restmethod|webrequest)`
не знают алиасов PowerShell **`irm` и `iwr`**. В тесте:

```powershell
$b = @{ title = "Привет-мир" } | ConvertTo-Json
irm -Uri "http://127.0.0.1:32200/" -Method Post -Body $b
```

отправил `Content-Type: application/x-www-form-urlencoded` и тело
`{"title": "??????-???"}`. Агенты часто пишут `irm`/`iwr`; это ровно тот
сценарий «????» в заголовке/комментарии, от которого вы уходили. Исправление:
в обоих regex (`BuildSetup` и `RewriteJsonContentType`) добавить
`(?:invoke-(?:restmethod|webrequest)|\\b(?:irm|iwr)\\b)`; после фикса повторить
тест без `-ContentType` и с `-ContentType "application/json"`.

Остальные края (менее вероятные, но знать надо):

- `-File script.ps1` обёртка не инструментирует: `Setup`/`JsonSetup` не
  вставляются в сам файл. Если агент запускает `pwsh -File x.ps1`, внутри
  скрипта `Invoke-RestMethod -ContentType "application/json"` на 5.1 всё ещё
  может испортить JSON. Обычный `-Command "& .\x.ps1"` инструментируется, потому
  что setup вставляется в команду.
- `-Command -`: пишется только `Setup + "\r\n"`, без `JsonSetup` и без
  переписывания `application/json` в потоке команд.
- `RewriteJsonContentType` делает глобальную замену `application/json` по всей
  строке команды, включая строковые литералы/комментарии, если в команде есть
  `Invoke-RestMethod`/`Invoke-WebRequest`; риск невелик, но это эвристика.
- Обёртка не покрывает Paperclip server, UI, REST API и другие адаптеры
  (Claude Code, Codex, process): только OpenCode shell, который её вызвал.
  На ферме обновлённый exe надо разложить **на каждый узел** (заметка
  `ENCODING-SHELL-UTF8.md` говорит, что раньше раскладывали старую версию; после
  замены exe на DEVELOP это нужно повторить для NODE-1/2/3/DATA-AGENT и
  перезапустить/проверить серверы, если exe был занят). Для `opencode_local`
  на DEVELOP и `opencode_gateway` на узлах конфиг `opencode.json` с `shell`
  должен указывать на актуальный путь.
- В стоке `opencode_local` копирует `%USERPROFILE%/.config/opencode` в per-run
  temp-конфиг, поэтому `opencode.json` с `shell` туда попадёт; но сам стоковый
  адаптер V2 не поддерживает (см. 3.5). После выноса `personal`-адаптера в
  внешний пакет сильный UTF-фикс (per-run плагин + charset + PYTHONUTF8) будет
  работать дополнительно к обёртке и закрывать то, что обёртка не видит.

Карта кириллицы по всем потокам данных (что закрыто, что проверить):

| Поток | Статус / действие |
|---|---|
| OpenCode local shell (stdout/stderr/pipe/Python) | Обёртка + внешний `opencode_local` с `windows-utf8.ts` (ставит charset и PYTHONUTF8) — закрыто после фикса `irm`/`iwr` |
| OpenCode gateway shell на узлах | Обёртка на каждом узле; `opencode_gateway` не внедряет per-run плагин в чужой сервер, поэтому обёртка обязательна на всех узлах; `-File`/алиасы закрыть правкой обёртки |
| Paperclip → OpenCode API (prompt/JSON/SSE), Gateway adapter | Node `fetch`/`JSON.stringify` UTF-8, файлы читаются/пишутся `utf8`; проверить прототипом сквозной кириллический prompt/ответ |
| Paperclip API/UI: заголовки, комментарии, документы | Node/Postgres UTF-8; браузерный `fetch` JSON UTF-8; опционально оставить core-защиту `issue-title` от потери не-ASCII (страховка) |
| Файлы/скиллы/инструкции (UTF-8 без BOM, LF) | Внешние пакеты/скиллы хранить UTF-8; для локального OpenCode `AGENTS.md`/скиллы читает сам OpenCode; проверить кириллицу в именах/содержимом на Windows |
| Claude Code local/remote | Обёртка OpenCode к нему не применяется; проверить кириллицу в prompt/JSON/файлах прототипом, при необходимости добавить `PYTHONUTF8`/charset в его окружение или отдельную обёртку |
| Почта/чаты/PDF/Excel/CSV и т.п. | Это уже не OpenCode shell: проверять каждый коннектор/плагин отдельно (Node/Python буферы, `Content-Type: charset`, BOM); в текущем объёме не покрыто обёрткой |

Вывод: новая обёртка — правильный шаг для OpenCode shell, но **не глобальное
решение Paperclip**. Исправить алиасы `irm`/`iwr`, проверить `-File`/`-Command -`,
разложить на все узлы и держать UTF-фикс в обоих внешних OpenCode-адаптерах;
для остальных потоков — UTF-8 в коде/плагинах и прототипная проверка кириллицы.

## 6. CAVEMAN скиллом: гарантия против «50% трафика без кавмана»

**Скилл сам по себе не даёт гарантии.** В стоке скилл — on-demand: агент
решает, загружать ли его; при компактизации/новом агенте/смене модели он может
не попасть в контекст. Если CAVEMAN лежит только в скилле, доля запросов без
директивы вполне может быть большой — заранее оценить 50% нельзя, но
гарантировать 0% нельзя тоже.

Чтобы **директива была в каждом запросе (100% трафика к модели)**, нужен
always-on слой:

1. **Для всех текущих 9 OpenCode-агентов** — встраивать директиву в оба внешних
   адаптера (`opencode_local` и `opencode_gateway`): они формируют промпт
   каждого запуска и могут дописывать фиксированный блок (из конфига/версии
   пакета или из `AGENTS.md`). Тогда она попадает и в fresh, и в resumed
   запуски, независимо от скиллов. Для `opencode_gateway` это особенно важно,
   потому что `supportsInstructionsBundle: false`: адаптер уже собирает промпт
   сам (`buildGatewayPrompt`), добавить туда блок — несколько строк кода.
2. **Для Claude Code и других штатных адаптеров** — per-agent `AGENTS.md` /
   instructions bundle (Claude `claude_local` и `opencode_local` поддерживают
   `supportsInstructionsBundle: true` и читают файл каждый запуск), либо
   `agentInstructions` коннектора как дублирующий канал. Если нужен один общий
   переключатель на все адаптеры — тот самый маленький core-патч
   `agent_instructions_prefix` + `task-context.ts` (но для вашего парка он не
   обязателен).
3. **Скилл caveman** оставить как дополнительный слой (`skills` plugin/managed
   skill или company skill), но не как единственный носитель. Это не мешает и
   полезно, если модель захочет примеры/правила глубже.
4. **Как проверить, что нет запросов без кавмана:** в прототипе добавить
   счётчик/тест:
   - unit-тест адаптеров: собранный `basePrompt`/gateway prompt содержит
     маркер директивы для fresh/resume;
   - прогон 5–10 реальных задач на local и gateway с включённым run-log:
     проверить, что в каждом prompt/сообщении есть маркер (можно добавить
     метку `CAVEMAN_ULTRA` в начало блока и искать её в run events/логе);
   - CI-запрет на удаление инъекции (snapshot/expect по строке);
   - для connection instructions: проверить, что все агенты имеют грант
     активного подключения и оно включено; иначе соединение отключат — стиль
     исчезнет.
5. Учитывайте цену: 732 символа директивы — примерно +200 токенов к каждому
   вызову модели; это тот же порядок, что сейчас в `personal`.

Итог: **«скилл каждому» = не гарантия; «адаптер/always-on инструкция + скилл
дополнительно» = директива в 100% запросов** (соблюдение модели всё равно
проверяется тестами/поведением, как и сейчас).

## 7. База и данные: что проверить и почистить до перехода

Проверено по живой БД (только SELECT):

- Применено 429 записей миграций. Все текущие SQL-файлы `personal` найдены в
  БД; файлы `0000`–`0422` побайтно равны апстриму. По SHA-256 к применению
  остаётся **147 файлов апстрима `0423`–`0569`**; более ранних ожидающих нет.
- Мигратор ищет применённые миграции по SHA-256 (`packages/db/src/client.ts`),
  поэтому ваши 5 файлов `0423`–`0427` с другими именами не должны мешать
  применению стоковых `0423`–`0569`. **Подтверждено 2026-12-20 на копии БД
  `paperclip_stock`:** сток применил все 147 миграций (`0423`–`0569`), сервер
  поднялся, health/вход/UI/компании работают. На рабочей БД миграции не
  запускались.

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
   с учётом выбранной ограниченной роли Jev — выключить/сбросить до старта
   (core-патч не нужен).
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

На копии `paperclip_stock` подготовка данных выполнена: у всех 9 агентов удалён
`runtime_config.aiConnection`, `company_decision_models` с `typesafe` выключен;
сток стартовал без ошибок парсинга. Вход под `leonidovev@gmail.com`, компания
`GLOBUS.studio` и UI доступны. Для продакшн-перехода эти же правки нужно
повторить на свежей копии/рабочей БД после остановки старого сервера.

Перед любыми действиями: остановить сервер, снять свежую копию БД и
`C:\PAPERCLIP` (включая `secrets/master.key`); автоматические бэкапы есть, но
для перехода нужна отдельная именованная копия.

## 8. Рекомендуемое решение и порядок (прототип разрешён)

### Вариант A (рекомендуется): upstream + репозиторий расширений + HTTPS + UTF-слой

Core-патчи теперь **не обязательны**; список ниже — только опциональные
страховки/улучшения.

1. Зафиксировать сток на `e4889f9881` (или более новом проверенном теге).
2. Отдельный репозиторий расширений (как вы и предложили):
   - внешний `opencode_local` (override) из `personal`: V2, free-models,
     windows-utf8, session-usage, `createServerAdapter`,
     `listSkills/syncSkills`, общий модуль каталога моделей;
   - внешний `opencode_gateway` из `personal`: self-contained пакет, 95
     тестов уже есть, общий модуль каталога моделей;
   - плагин `typesafe-jev`: коннектор `transport: plugin`, инструмент
     `typesafe_ask`, purposes, фоновые classify/dedupe/triage/эскалации,
     предупреждение по `plan`, страница настроек/расхода, `secret_ref`;
   - плагин `opencode-models`: UI-страница выбора/Refresh моделей для local и
     gateway; может применять модель ко всем OpenCode-агентам; при желании
     объединить с плагином баланса DeepSeek;
   - скилл `caveman` + always-on инъекция CAVEMAN в оба OpenCode-адаптера
     (и в инструкции Claude/других агентов).
3. Инфраструктура:
   - HTTPS reverse proxy в LAN (Caddy/mkcert/внутренний CA + доверие корню на
     клиентах; `PAPERCLIP_PUBLIC_URL`, `auth.baseUrlMode=explicit`,
     `TRUST_PROXY=loopback`, `allowedHostnames`);
   - исправить в `pwsh-utf8.cs` алиасы `irm`/`iwr`, собрать exe, разложить на
     DEVELOP и все узлы фермы, проверить `opencode.json`/`opencode.jsonc`;
   - подготовить данные БД по разделу 7 (Jev Decision model выключить,
     harness_login убрать, 5 DeepSeek-агентов перепривязать на gateway или
     managed-подключение).
4. **Прототип (разрешён):**
   - P0: снять свежую копию БД/секретов; поднять тестовый инстанс на другом
     порту/каталоге с `HEARTBEAT_SCHEDULER_ENABLED=false`, агенты на паузе;
   - P1: собрать/установить оба адаптера и плагины; проверить загрузку,
     `getConfigSchema`, список/refresh моделей, run JWT, MCP/tools, Stop,
     продолжение сессии; прогнать `opencode_local` и `opencode_gateway` на
     тестовой задаче с кириллицей;
   - P2: проверить 147 миграций на копии (ожидаются только 0423–0569), вход,
     агентов, секреты, задачи; проверить кириллицу в
     title/comment/doc/gateway shell/Python;
   - P3: плагин TypeSafe: tool, фоновая классификация/дубликаты/triage,
     эскалации, warning плана, человеческий `requiredQualityReview`; проверить
     страницу настроек/расхода/баланса DeepSeek;
   - P4: CAVEMAN-тест: во всех 5–10 пробных запусках local+gateway маркер
     директивы есть в prompt; 0 пропусков;
   - P5: HTTPS-прокси: `window.isSecureContext`, вход, отправка сообщений,
     решения, Inbox, плагины, WebSocket;
   - P6: Claude Code local: запуск агента, кириллица, управление; при желании
     — один узел по SSH; проверить, нужен ли отдельный gateway-сервис.
   Статус на 2026-12-20: для чистого стока без внешних адаптеров/плагинов
   выполнены P0 (копия БД/секретов, отдельный home, scheduler off), P2 в части
   миграций (147 применены) и входа/UI, и P5 базово (Caddy HTTPS, health, HSTS,
   вход и `/api/companies` с NODE-1). Остаются P1/P3/P4/P6 и полная проверка
   UI/WebSocket/плагинов; см. раздел 11.
5. После успешного прототипа — переход рабочего сервера по этапам (остановка,
   свежая копия, подготовка данных, миграции, установка расширений, короткая
   приёмка, снятие пауз группами). Откат — старый тег/ветка `personal` +
   копия БД.

Опциональные core-патчи (можно не делать или отправить PR): защита заголовка
от «????», recovery fingerprint (1–2 строки), встроенная кнопка Refresh/live
каталог в форме агента, точная цена DeepSeek/fast responses через plugin-путь,
native Runner V2 для локального OpenCode.

### Вариант B: чистый сток + расширения, ноль core-патчей

Теперь основной кандидат, если:
- HTTPS в LAN принят (вместо HTTP-патча);
- UTF-обёртка исправлена/разложена, адаптеры содержат UTF-фикс;
- CAVEMAN always-on через адаптеры/инструкции, не только скилл;
- Jev ограничен плагином (без жёстких гейтов и прямого Decision model);
- DeepSeek: баланс в плагине; точная цена/fast responses через gateway нужно
  проверить прототипом, иначе принять потерю;
- модели OpenCode выбираются/обновляются через плагин, а не встроенную кнопку.

### Вариант C: продолжать `personal` и вливать апстрим

Не рекомендуется: 93 конфликта, 147 миграций и растущий разрыв; именно эта
схема уже привела к 4000+ коммитов отставания.

## 9. Что ещё не доказано и требует прототипа (разрешён)

1. Внешние `opencode_local` и `opencode_gateway` загружаются на Windows из
   локальной папки на чистом стоке (таймаут 10 с; self-contained `dist`;
   `normalizeLocalPath`/`wslpath`).
2. `AgentBasicsDialog` и форма агента стока создают/редактируют внешние типы
   адаптеров; `getConfigSchema` и `listModels/refreshModels` работают; плагин
   моделей обновляет список и применяет выбранную модель всем OpenCode-агентам;
   проверить доступность модели на каждом gateway-хосте (при необходимости
   `GET /api/model`).
3. Run JWT, `runtimeMcp`/`runtimeTools`, Stop/таймаут/продолжение сессии
   gateway на стоке; подключение к автозапущенным `opencode serve` фермы.
4. Плагин TypeSafe: connector `transport: plugin`, credential в `executeTool`,
   фоновый job с `secret_ref`, `similarity` (заменить/проверить), доставка
   `agentInstructions`, отсутствие гонки/пропусков событий; баланс DeepSeek.
5. Миграция 147 файлов на копии живой БД; отсутствие конфликтов с вашими
   колонками/данными; чтение секретов после переноса. **Миграции и старт на
   копии проверены 2026-12-20** (147 применены, вход/UI/секреты читаются);
   остаётся повтор на свежей копии перед продакшн-переходом и проверка
   агентских запусков/адаптеров.
6. Подсчёт стоимости/токенов DeepSeek на стоковом gateway/managed-harness и
   fast responses; корректность модели `paperclip/deepseek-flash` для 5
   локальных агентов.
7. UTF-обёртка после фикса `irm`/`iwr`: тесты `Invoke-RestMethod`/`irm`/`iwr`
   с/без ContentType, `-File`, `-Command -`; раскладка обновлённого exe на все
   узлы фермы; сквозной кириллический prompt/ответ local+gateway; кириллица в
   Claude Code и Claude Code на одном узле/через remote environment.
8. HTTPS reverse proxy: Caddy/сертификаты, trusted origins, HSTS, WebSocket/SSE,
   `window.isSecureContext` в LAN. **Базово проверено 2026-12-20:** Caddy
   internal CA, IP SAN, health/UI/HSTS/вход/API с NODE-1, автоперезапуск
   backend/Caddy watchdog-ом; остаются WebSocket/SSE, полный UI-сценарий и
   `window.isSecureContext` в реальном браузере.
9. CAVEMAN: маркер директивы присутствует в 100% собранных промптов
   local+gateway (5–10 реальных запусков + unit/snapshot).
10. Русская локаль UI не требуется (принято).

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
- UTF-проверка 2026-12-20: `tools\UTF-8\pwsh-utf8.cs` = `tools\ai\pwsh-utf8\PwshUtf8.cs`
  (SHA-256 `BE1870...`), `pwsh-utf8.exe` в `tools\UTF-8` = установленному в
  `C:\Users\DEVELOP\.config\opencode` (SHA-256 `92934F...`); на DEVELOP нет
  `pwsh` 7, обёртка работает на Windows PowerShell 5.1.19041.6456; тесты
  `Invoke-RestMethod`/JSON прошли, `irm` без ContentType дал
  `application/x-www-form-urlencoded` и `??????-???`.
- Ферма: `C:\CODE\_HOMELAB\tools\paperclip\local\opencode-node.ps1`
  (`PaperclipOpenCode`, `serve-v2.cmd`, `opencode serve --hostname 0.0.0.0
  --port 4096`), `README.md` (узлы 115–119, `version: v2`), `notes/ENCODING-SHELL-UTF8.md`.
- Claude Code / HTTPS: `server/src/adapters/registry.ts` (`claude_local`),
  `packages/adapters/claude-local/src/index.ts`,
  `doc/connections/AI-CONNECTIONS.md` (Claude gateways / managed Messages API),
  `doc/DEPLOYMENT-MODES.md` (bind, reverse proxy, HSTS, `TRUST_PROXY`,
  `authenticated + private/public`).
- Прототип/HTTPS (2026-12-20): `C:\CODE\paperclip-extensions`
  (private `MADEVAL/paperclip-extensions`, `deploy/stock-https/`),
  `C:\CODE\paperclip-stock` (branch `personal-stock`),
  `C:\PAPERCLIP-STOCK` (`bin/run.cmd`, `bin/health-watch.ps1`,
  `bin/install-tasks.ps1`, `caddy/Caddyfile`, `logs/`), задачи
  `PaperclipStockRun`, `PaperclipStockCaddy`, `PaperclipStockHealth`, БД
  `paperclip_stock` (копия через `pg_dump -Fc`/`pg_restore`), firewall rule
  `Paperclip STOCK HTTPS 443` (remote `192.168.0.0/24`), корень Caddy
  `C:\PAPERCLIP-STOCK\caddy\data\pki\authorities\local\root.crt` (доверен на
  DEVELOP и NODE-1). Проверка с NODE-1: health 200 `commit=e4889f9881...`, UI
  200 + HSTS, login 200, `/api/companies` 200 `GLOBUS.studio`; порт 3200 с LAN
  закрыт. `curl.exe` требует `--ssl-no-revoke`, `Invoke-WebRequest` работает
  без флага. Kill backend -> watchdog поднял за 91 с; kill Caddy -> за 15 с.
  Секреты/учётки машины 115 - в `C:\CODE\_HOMELAB\notes\KEYS.md` и приватном
  `paperclip-extensions/instructions/HOST-115.md` (в публичный форк не
  дублировались).
- Внешние статусы PR: #13713 open/design hold, #15715/#15585/#15921 closed
  unmerged.

## 11. Машина 115 (DEVELOP): как запущен Paperclip сейчас и механизм стока с HTTPS

### 11.1. Машина и данные

| Что | Значение |
|---|---|
| IP / hostname | `192.168.0.115` / `DEVELOP` |
| Роль | `HOST` + `DEV`, Windows 10 Pro, пользователь `DEVELOP` (в `Administrators`) |
| Доступ к Paperclip | `leonidovev@gmail.com` (пароль и остальные секреты - `_HOMELAB/notes/KEYS.md`, `paperclip-extensions/instructions/HOST-115.md`) |
| PostgreSQL | PostgreSQL 18 (`postgresql-x64-18`), `127.0.0.1:5432`, роль `paperclip`; пароль роли и superuser - в `HOST-115.md`/`KEYS.md` |
| Данные фермы | `C:\CODE\_HOMELAB` (приватный репозиторий `MADEVAL/_HOMELAB`) |
| Личный Paperclip | `C:\CODE\paperclip` (ветка `personal`), home `C:\PAPERCLIP`, БД `paperclip`, `http://192.168.0.115:3100` |
| Стоковый прототип | `C:\CODE\paperclip-stock` (ветка `personal-stock` от `upstream/master`), home `C:\PAPERCLIP-STOCK`, БД `paperclip_stock`, `https://192.168.0.115` |

### 11.2. Как Paperclip запущен сейчас (личный инстанс)

- Это **Node.js 24.21.0 + pnpm 9.15.4**: не Windows-служба и не exe, а
  планировщик задач Windows.
- Задача `PaperclipRun` (пользователь `DEVELOP`, password logon, limited,
  boot trigger + повтор каждые 5 минут, `MultipleInstances=IgnoreNew`,
  `ExecutionTimeLimit=PT0S`) запускает `C:\PAPERCLIP\bin\run.cmd`.
- `run.cmd` ждёт порт PostgreSQL `5432` до 5 минут, затем из
  `C:\CODE\paperclip` запускает `corepack pnpm paperclipai run` (через tsx
  `cli/src/index.ts run`) с окружением: `PAPERCLIP_HOME=C:\PAPERCLIP`,
  `DATABASE_URL=postgres://paperclip:***@127.0.0.1:5432/paperclip`,
  `PAPERCLIP_DEPLOYMENT_MODE=authenticated`, `PAPERCLIP_DEPLOYMENT_EXPOSURE=private`,
  `PAPERCLIP_BIND=lan`, `PAPERCLIP_UI_DEV_MIDDLEWARE=false` (статика UI),
  `PAPERCLIP_ALLOWED_HOSTNAMES=192.168.0.115,DEVELOP,localhost,127.0.0.1`,
  `NODE_OPTIONS=--max-old-space-size=4096`, telemetry off; лог в
  `C:\PAPERCLIP\logs\run.log`.
- `PaperclipHealth` (SYSTEM, каждую минуту) запускает
  `C:\PAPERCLIP\bin\health-watch.ps1`: проверяет `http://127.0.0.1:3100/api/health`,
  перезапускает `PaperclipRun` при зависании/падении. `PaperclipMemGuard`
  (SYSTEM, каждую минуту) запускает `C:\PAPERCLIP\bin\mem-guard.ps1`.
  `PaperclipOpenCode` поднимает OpenCode `:4096`. HTTP 3100 открыт правилом
  firewall `Paperclip 3100` (Private, Any).
- UI отдаётся статикой из `server/ui-dist`, Vite-dev не используется.

### 11.3. Механизм запуска стока с HTTPS (создан и проверен)

Исходники механизма: `C:\CODE\paperclip-extensions\deploy\stock-https\`
(приватный репо `MADEVAL/paperclip-extensions`); развёрнуто в
`C:\PAPERCLIP-STOCK`.

| Компонент | Где / значение |
|---|---|
| Код | worktree `C:\CODE\paperclip-stock`, ветка `personal-stock` (создана от `upstream/master` `e4889f9881`, отправлена в `origin`) |
| Backend | `http://127.0.0.1:3200`, только loopback; `PAPERCLIP_BIND=loopback`, `PAPERCLIP_UI_DEV_MIDDLEWARE=false` |
| HTTPS | Caddy 2.11.9, `https://192.168.0.115:443`, `tls internal` (IP SAN), `reverse_proxy 127.0.0.1:3200`; HTTP->HTTPS редирект на :80 отключён (`auto_https disable_redirects`) |
| Конфиг Caddy | `C:\PAPERCLIP-STOCK\caddy\Caddyfile`; корень CA `C:\PAPERCLIP-STOCK\caddy\data\pki\authorities\local\root.crt`; логи `C:\PAPERCLIP-STOCK\logs\caddy.log` и `caddy-access.log` |
| Paperclip env | `PAPERCLIP_PUBLIC_URL=https://192.168.0.115`, `PAPERCLIP_AUTH_BASE_URL_MODE=explicit`, `PAPERCLIP_ALLOWED_HOSTNAMES=192.168.0.115,DEVELOP,localhost,127.0.0.1`, `TRUST_PROXY=loopback`, `PAPERCLIP_MIGRATION_AUTO_APPLY=true`; в прототипе backup/telemetry/updates выключены в `config.json` |
| Задача backend | `PaperclipStockRun` (DEVELOP, boot + 5 мин, IgnoreNew, unlimited) -> `C:\PAPERCLIP-STOCK\bin\run.cmd` |
| Задача proxy | `PaperclipStockCaddy` (DEVELOP, boot + 5 мин, IgnoreNew, unlimited) -> `caddy.exe run --config ...\Caddyfile --adapter caddyfile` |
| Задача watchdog | `PaperclipStockHealth` (SYSTEM, каждую минуту) -> `C:\PAPERCLIP-STOCK\bin\health-watch.ps1`; проверяет backend `:3200` и публичный `https://192.168.0.115/api/health`, перезапускает нужную задачу |
| Firewall | правило `Paperclip STOCK HTTPS 443`: TCP 443, remote `192.168.0.0/24`, profile Any |
| Данные | `paperclip_stock` - копия `paperclip` (`pg_dump -Fc` -> `pg_restore`), `C:\PAPERCLIP-STOCK\instances\default` скопирован из `C:\PAPERCLIP\instances\default` (без `data\backups`), ключи `secrets/master.key`, `.env` скопированы; `config.json` переписан на `paperclip_stock`, loopback `3200`, `publicBaseUrl=https://192.168.0.115` |
| Прототип-режим | `PAPERCLIP_STOCK_PROTOTYPE=1` -> `HEARTBEAT_SCHEDULER_ENABLED=false` (агенты на паузе); БД-копия и scheduler выключены |
| Приватный репо | `MADEVAL/paperclip-extensions` (private), локально `C:\CODE\paperclip-extensions`; `instructions/HOST-115.md` содержит учётки, `deploy/stock-https/` - скрипты и `caddy-root.crt` |

Установка/починка задач: `powershell -NoProfile -ExecutionPolicy Bypass -File
C:\PAPERCLIP-STOCK\bin\install-tasks.ps1` (elevated). Скрипт создаёт задачи,
правило firewall и доверяет корень Caddy в `LocalMachine\Root`. Для клиентов
LAN: скопировать `caddy-root.crt` и выполнить `certutil -addstore -f Root
caddy-root.crt`; после этого `Invoke-WebRequest`/Edge/Chrome работают по HTTPS
(для `curl.exe` в Windows PowerShell Schannel добавлять `--ssl-no-revoke`).

### 11.4. Проверка прототипа

- Копия БД: 147 миграций стока (`0423`–`0569`) применены успешно, `health`
  отвечает `commit=203cb22bd14972d842c7b5db2151f2a5f4dce04c` (после обновления
  ветки с `e4889f9881`; сток), `deploymentMode=authenticated`,
  `deploymentExposure=private`.
- Локально: `http://127.0.0.1:3200/api/health` 200; `https://192.168.0.115/`
  200 HTML + HSTS; вход `POST /api/auth/sign-in/email` 200, `/api/companies`
  200 (`GLOBUS.studio`).
- С другой машины сети (`NODE-1`, `192.168.0.116`, DCOM/CIM-прогон):
  - корень Caddy импортирован в `LocalMachine\Root` NODE-1;
  - `GET https://192.168.0.115/api/health` -> 200, `commit=e4889f9881...`;
  - `GET https://192.168.0.115/` -> 200 `text/html`, HSTS
    `max-age=31536000; includeSubDomains`;
  - `POST /api/auth/sign-in/email` -> 200 (cookie/токен), `GET /api/companies`
    -> 200, `GLOBUS.studio`;
  - TCP `192.168.0.115:3200` с NODE-1 недоступен (backend только loopback);
  - `Invoke-WebRequest` на NODE-1 работает без обходов; `curl.exe` без
    `--ssl-no-revoke` падает `CRYPT_E_NO_REVOCATION_CHECK`, с флагом - 200.
- Отказоустойчивость: убит процесс backend (вся ветка `PaperclipStockRun`) -
  `PaperclipStockHealth` подняла задачу, health вернулся за 91 с; убит
  `caddy.exe` - watchdog поднял Caddy, публичный HTTPS вернулся за 15 с.
- Не проверено в этом прототипе: WebSocket/SSE и полный UI-сценарий в браузере,
  `window.isSecureContext` через реальный браузер, внешние адаптеры/плагины
  (P1/P3/P4/P6), перенос на рабочую БД (P0/P2 повтор на свежей копии).

### 11.5. Порядок перехода и откат

1. Для прототипа уже сделано: ветка `personal-stock` (`origin`), worktree
   `C:\CODE\paperclip-stock`, БД-копия `paperclip_stock`, home
   `C:\PAPERCLIP-STOCK`, Caddy, задачи, firewall, доверие корню на DEVELOP и
   NODE-1.
2. Перед продакшн-переходом: остановить `PaperclipRun`/`PaperclipHealth`, снять
   свежую копию `paperclip` и `C:\PAPERCLIP` (включая `secrets/master.key`),
   повторить подготовку данных (удалить `aiConnection` у 9 агентов, выключить
   `typesafe` decision model), направить `paperclip-stock.env.cmd` на боевую БД
   (или восстановить подготовленную копию в `paperclip_stock` и оставить
   `C:\PAPERCLIP-STOCK`), убрать `PAPERCLIP_STOCK_PROTOTYPE` (включить
   heartbeat), установить внешние адаптеры/плагины, прогнать приёмку.
3. Откат: остановить задачи `PaperclipStock*`, запустить старые
   `PaperclipRun`/`PaperclipHealth`, вернуть БД из именованной копии.
4. Пароли/учётки: `C:\CODE\_HOMELAB\notes\KEYS.md` и
   `C:\CODE\paperclip-extensions\instructions\HOST-115.md`; в публичный форк
   `MADEVAL/paperclip` пароли не добавлялись.
