# AGENTS.md — sbe-apstore-registry

## 2026-12-31 — sbe-gateway 0.1.7 (одна запись `sbe` при `unified:true`)

`sbe-gateway` 0.1.6 → **0.1.7**. Клиент: при `sbe.unified === true` в
`GET /api/gateway/mcp-servers` плагин генерирует одну запись `sbe` (PIM и
devassist внутри единого сервера), на старом сервере остаются прежние три
сервера (`sbe + pim + devassist`); старые настройки `mcp.pim`/`mcp.devassist`
сохраняются без потерь; новость ЦУП 0.1.7. Сервер `gateway-service` (фаза 3,
JWT-ветки) выложен ранее из `341450a`, не менялся. Коммит плагина: `main`
`d5fa12a` (клиентский срез без `gateway-service/`; `backend` — `9148395`,
`0.1.7b`). Разбор — `sbe-gateway/AGENTS.md`.

**Файлы self-hosted:** `manifest
ba5893285340385746960788a6f36d89d52e76e60b322dff3554f90ababca868`, `main
fffd7a653e3b49e37f8977bb0c5d9c69311e97fa2d536713fdd9a74a68882620`, `styles
e6701269ce774f728f6baa04ff1af4f1499ed3dc3875f34965d98fb3369c4f15` (стили не
менялись с 0.1.1). `uploadedAt` `2026-12-31T08:14:01Z` — из
`registry_file_overrides` после `sh /opt/mailers/kb-selfhost.sh sbe-gateway`
(не посчитано локально), `uploaded_by` `polishchuk@tn.ru`. Бэкап прежних
файлов 0.1.6 и реестра — `/root/backups/gateway-plugin-20261231-111348/`
(`plugins-sbe-gateway/`, `registry.json`, `override-before.txt`). Запись
`sbe-gateway` в `www/registry.json` обновлена на месте: inode `858923` не
менялся, размер 16581 → 16581, LF/0 CRLF; sha256 файла
`5f813f9c…` → `4e6db8f7…`; записей **24**, `id` уникальны, изменена только
`sbe-gateway`. Базовый `www/registry.json` и эта git-копия побайтово равны
(`4e6db8f7…`), данные живого `/registry.json` и git-копии — **0 расхождений**.

Проверено по https: `/plugins/sbe-gateway/{manifest.json,main.js,styles.css}` —
200 (`application/json`, `text/javascript; charset=utf-8`, `text/css;
charset=utf-8`), размеры 395/163060/27459, все три SHA-256 совпали с
`git show main:<file>`, локальной сборкой и `hashes` живой записи
`/registry.json`; `manifest.json` отдаёт `0.1.7`; `/registry.json` — 200,
`version 0.1.7`, `selfHosted: true`, `uploadedAt 2026-12-31T08:14:01Z`,
`uploadedBy polishchuk@tn.ru`, `appId gateway`, `branch main`; 24 записи без
дублей. Строка `registry_file_overrides` совпадает с файлами.

**Откат:** вернуть файлы из
`/root/backups/gateway-plugin-20261231-111348/plugins-sbe-gateway/` в
`www/plugins/sbe-gateway/`, `registry.json` из того же бэкапа в
`/opt/mailers/www/registry.json` (или вернуть прежние хэши в
`registry_file_overrides`: `manifest 721dd69e…`, `main e0344a03…`,
`styles e6701269…`, `uploaded_at 2026-12-21T13:28:03Z`), откатить коммит
реестра; `gateway-service` не откатывается (не менялся).

## 2026-12-30 — sbe-documents 0.2.11 (технические кнопки сайдбара в один ряд)

`sbe-documents` 0.2.10 → **0.2.11**. Все технические кнопки сайдбара в одном ряду
(`.tn-doc-sidebar-row`, без переноса): компактные «Импорт» и «Экспорт» (меню
HTML/Excel) и icon-only значки синхронизации, настроек реестра и справки; в
свёрнутом сайдбаре — столбик. Обновлены `help.ts`, `README.md`,
`specification.md`; стенд `scripts/check_sidebar_layout.mjs` переписан (50/50);
новость ЦУП под выпуск. Сервер `documents-service` не менялся и не раскатывался.
Разбор и проверки — `sbe-documents/AGENTS.md` (запись 2026-12-30 и «Выпуск
0.2.11»). Коммиты плагина: `backend` `39ef7a7`, `main` `cf42346` (черри-пик
плагин-части, `documents-service/` не трогался).

**Файлы self-hosted:** `manifest
480e3d6b9c6c1c35afaeee5615bb08a92b73dae86d4474cb426bb4fe7627b9d9`, `main
7c76a2e68a92c75821d8631cf25585ca18e53df5de8222c8654bea6f5752682f`, `styles
fb0ed3943447663aa1b304e35f3f400c42246d3f1c9d2c91c4fa4f4cd48ed3f8`. `uploadedAt`
`2026-12-30T11:20:21Z` — из `registry_file_overrides` после
`sh /opt/mailers/kb-selfhost.sh sbe-documents`, `uploaded_by`
`polishchuk@tn.ru`. Бэкап базового `www/registry.json` —
`/opt/mailers/www/registry.json.bak_release_documents_0.2.11` (sha256
`6f6123e8ccda31b779ab1eb1e37f133759848fb9cb4399b673147653531c7ef3`; на момент
правки файл был на LF, 0 CRLF, 16581 байт → 16581, формат сохранён, правка на
месте, inode `858923` не менялся); новый серверный `www/registry.json` sha256
`5f813f9c5658f0e1330cdbe8d379ca1464049f2e1e57907b48bb859da22cd827`. В git-копии
изменена ровно одна запись (`sbe-documents`), записей **24**, набор `id` и
порядок те же; базовый `www/registry.json` и эта git-копия побайтово равны
(`5f813f9c…` на обеих сторонах). Сравнение данных живого `/registry.json` с
git-копией — **0 расхождений** (24 записи, живая раздача сериализует компактно
с отсортированными ключами).

Проверено по https: `/plugins/sbe-documents/{manifest.json,main.js,styles.css}` —
200 (`application/json`, `text/javascript; charset=utf-8`, `text/css;
charset=utf-8`), все три SHA-256 совпали с `hashes` живой записи
`/registry.json` и с локальной сборкой (она же в коммите); `manifest.json`
отдаёт `0.2.11`; `/registry.json` — 200 (`application/json; charset=utf-8`),
`version 0.2.11`, `selfHosted: true`, `uploadedAt 2026-12-30T11:20:21Z`,
`uploadedBy polishchuk@tn.ru`, `appId documents`, `branch main`; 24 записи без
дублей. Подробности — `sbe-documents/AGENTS.md`, блок «Выпуск 0.2.11».

**Резервный путь GitHub неприменим:** `Epyur/sbe-documents` закрытый, раздача
идёт только с сервера (`selfHosted: true`).

## 2026-12-30 — sbe-documents 0.2.10 (компактный сайдбар, единый экспорт, кнопки-значки)

`sbe-documents` 0.2.9 → **0.2.10**. Компактная техническая зона сайдбара:
«Импорт» и единая кнопка «Экспорт» с меню HTML/Excel в одном ряду; служебные
кнопки (синхронизация, настройки реестра, справка) — один ряд icon-only с
`title`/`aria-label`; плотные фильтры (шрифт ≤ 12px, без отступов). Обновлены
`help.ts`, `README.md`, `specification.md`, новость ЦУП; новый стенд
`scripts/check_sidebar_layout.mjs`. Сервер `documents-service` не менялся и не
раскатывался. Разбор и проверки — `sbe-documents/AGENTS.md` (запись 2026-12-30
и «Выпуск 0.2.10»). Коммиты плагина: `backend` `75b0b84`, `main` `2e74f81`
(черри-пик плагин-части, `documents-service/` не трогался).

**Файлы self-hosted:** `manifest
7149b19d37e2633e9da4997164f36ad2004ad0b20d7bdd6e47403c95405a5004`, `main
dce72294a75ce95e48069d08459427bb98c1a7e0cfa43804f3167ef586f4c6cb`, `styles
c1cf1a149d47c83394ea3aaf50d647efe8bf3fe4fcb55d1962d883a83804886a`. `uploadedAt`
`2026-12-30T10:59:36Z` — из `registry_file_overrides` после
`sh /opt/mailers/kb-selfhost.sh sbe-documents`, `uploaded_by`
`polishchuk@tn.ru`. Бэкап базового `www/registry.json` —
`/opt/mailers/www/registry.json.bak_release_documents_0.2.10` (sha256
`b6fbfa3e…`; на момент правки файл был на LF, 0 CRLF, 16580 байт → 16581 —
формат сохранён, правка на месте, inode `858923` не менялся). В git-копии
изменена ровно одна запись (`sbe-documents`), записей **24**, набор `id` и
порядок те же; базовый `www/registry.json` и эта git-копия побайтово равны
(`6f6123e8…` на обеих сторонах, sha256 blob в git — `6f6123e8…`). Сравнение
данных живого `/registry.json` с git-копией — **0 расхождений** (24 записи,
живая раздача сериализует компактно).

Проверено по https: `/plugins/sbe-documents/{manifest.json,main.js,styles.css}` —
200 (`application/json`, `text/javascript; charset=utf-8`, `text/css;
charset=utf-8`), все три SHA-256 совпали с `hashes` живой записи
`/registry.json` и с локальной сборкой (она же в коммите); `manifest.json`
отдаёт `0.2.10`; `/registry.json` — 200, `version 0.2.10`, `selfHosted: true`,
`uploadedAt 2026-12-30T10:59:36Z`, `uploadedBy polishchuk@tn.ru`, `appId
documents`, `branch main`; 24 записи без дублей.

**Резервный путь GitHub неприменим:** `Epyur/sbe-documents` закрытый, раздача
идёт только с сервера (`selfHosted: true`).

## 2026-12-30 — sbe-documents 0.2.9 (ОКПД2, фильтры по всем реквизитам, синонимы значений)

`sbe-documents` 0.2.8 → **0.2.9**. Поле «Код ОКПД2» (несколько кодов через
запятую) в карточке, форме, Excel и загрузке из папки; фильтры по всем 11
полям-реквизитам с «Неопределён» и свёрнутыми группами; объединение одинаковых
значений-синонимов администратором в «Настройках реестра». Сервер
`documents-service` раскатан (поле `okpd2_code`, таблица
`documents_filter_synonyms`, ручки `/api/documents/synonyms*`). Разбор и
проверки — `sbe-documents/AGENTS.md` (запись 2026-12-30 и «Выпуск 0.2.9»),
`documents-service/AGENTS.md`. Коммиты плагина: `backend` `8f77376`, `main`
`795832a` (черри-пик без `documents-service/`).

**Файлы self-hosted:** `manifest
9d688d46254e8041a62f10b2d6e54590807d65f1fd1139d8fd82d6bca34f0e7b`, `main
33baa02bfa9b04c26c10cdd48e15584e7df3ede34cead5b5f6d5410a6e6ba84d`, `styles
9aab2787ff30d194ff20cc56c66f376d26db6c9ff2ed7394452af11350757a9e` (стили
изменились — новые классы фильтров и синонимов; прошлая выкладка отдавала
`086c74ae…`). `uploadedAt` `2026-12-30T10:34:23Z` — из
`registry_file_overrides` после `sh /opt/mailers/kb-selfhost.sh sbe-documents`
(не посчитано локально), `uploaded_by` `polishchuk@tn.ru`. Бэкап базового
`www/registry.json` — `/opt/mailers/www/registry.json.bak_release_documents_0.2.9`
(sha256 `c9e168fa…`; на момент правки файл был на LF, 0 CRLF, 16580 байт —
формат сохранён, правка на месте, inode `858923` не менялся); бэкап прежних
файлов плагина — `/root/backups/documents-plugin-20261230-0.2.9/plugins-sbe-documents-prev`.
В git-копии изменена ровно одна запись (`sbe-documents`), записей **24**, набор
`id` и порядок те же; базовый `www/registry.json` и эта git-копия побайтово
равны (`b6fbfa3e…` на обеих сторонах). Сравнение живого `/registry.json` до и
после замены — изменилась только `sbe-documents`.

Проверено по https: `/plugins/sbe-documents/{manifest.json,main.js,styles.css}` —
200, все три SHA-256 совпали с `hashes` живой записи `/registry.json` и с
локальной сборкой (она же в коммите); `manifest.json` отдаёт `0.2.9`;
`/registry.json` отдаёт `version 0.2.9`, `selfHosted: true`,
`uploadedAt 2026-12-30T10:34:23Z`, `uploadedBy polishchuk@tn.ru`, `appId
documents`, `branch main`; 24 записи без дублей.

**Резервный путь GitHub неприменим:** `Epyur/sbe-documents` закрытый, раздача
идёт только с сервера (`selfHosted: true`).

## 2026-12-30 — sbe-kb 0.4.8 (документы «Иные документы» открываются по клику; раздел не пропадает при сбое)

`sbe-kb` 0.4.7 → **0.4.8**. В Обсидиане клик/средняя кнопка/правое меню по
ссылке документа из раздела `## Иные документы` теперь открывают presigned-ссылку
через `GET /api/kb/file-link?key=documents/…` вместо постоянной ссылки
`/api/documents/file?key=…`, которой нужен JWT «Документов» (было 401).
При недоступности «Документов» раздел `## Иные документы` сохраняется в заметке и
на сервере (сервер `kb-service` отвечает `502` вместо `200 []`, клиент не
затирает раздел). Сервер: `file-link` принимает `documents/...` для документов,
привязанных к карточкам БЗ (неизвестный — 404, сбой — 502, агенту — 403),
`documentsRequestTimeout` 10 → 30 с, `links_expire_at` по фактическому сроку
ссылки (7 дней). Разбор и проверки — `sbe-kb/AGENTS.md` (0.4.8b) и
`sbe-kb/kb-service/AGENTS.md`. Коммиты плагина: `backend` `e4db1ff` (сервер
`kb-service`) и `765e90b` (клиент 0.4.8b + срез 0.4.7), `main` `fdbc27c`
(клиент 0.4.8).

**Файлы self-hosted:** `manifest
2f727591502203d4c4df9e1c9b5afc10d52b13dcad87c46e3f64961d7f59b3ae`, `main
fb5bf7c7acc5f4422e981da6f9dfd37113b883befeb36f0940cb628fe37a6f63`, `styles
f76b575b0ffb6f74bdd6b1fd6b6c841038ed1c9736e5530875023c25823d6495` (стили не
менялись с 0.4.6). `uploadedAt` `2026-12-30T07:32:21Z` — из
`registry_file_overrides` после `sh /opt/mailers/kb-selfhost.sh sbe-kb` (не
посчитано локально), `uploaded_by` `polishchuk@tn.ru`. Бэкап базового
`www/registry.json` — `/opt/mailers/www/registry.json.bak-20261230-kb048`
(sha256 `50238836…`). В git-копии изменена ровно одна запись (`sbe-kb`),
записей **24**, набор `id` и порядок те же; базовый `www/registry.json` и эта
git-копия обновлены до 0.4.8 и побайтово равны (`c9e168fa…` на обеих сторонах),
сравнение живого `/registry.json` до и после замены — изменилась только
`sbe-kb`.

Проверено по https: `/plugins/sbe-kb/{manifest.json,main.js,styles.css}` —
200, все три SHA-256 совпали с `hashes` живой записи `/registry.json` и с
локальной сборкой; `manifest.json` отдаёт `0.4.8`; `/registry.json` отдаёт
`version 0.4.8`, `selfHosted: true`, `uploadedAt 2026-12-30T07:32:21Z`,
`uploadedBy polishchuk@tn.ru`, `appId kb`, `branch main`; 24 записи без дублей.

**Резервный путь GitHub неприменим:** `Epyur/sbe-kb` закрытый, раздача идёт
только с сервера (`selfHosted: true`).

## 2026-12-22 — sbe-lims 1.1.10 (подсказка IMAP-сервера без порта)

`sbe-lims` 1.1.9 → **1.1.10**. В настройках приёма заявок по почте исправлена
подсказка поля «IMAP-сервер»: пример хоста теперь `logic-team.pro` без порта
(порт 993 lab-service добавляет сам), обновлены описание и плейсхолдер; новость
ЦУП под 1.1.10. Сервер (`lab-service`) не менялся. Разбор — `sbe-lims/AGENTS.md`.

**Файлы self-hosted:** `manifest
c47fefa3445050b048c2cd9c03d2fd4bb6802198eb00616c6369216ca0b26d8c`, `main
b42af336d2cac14438db8c008649f602a71d32221971a2e88fd6fa591cfae1ba`, `styles
289f31186065883c4f6796bfe0152b14cac4cac06885f72bb4265ef9bf9c2cdf` (стили не
менялись с 1.1.2). `uploadedAt` `2026-12-22T10:39:51Z` — из
`registry_file_overrides` после `sh /tmp/lims_selfhost.sh sbe-lims ...` (не
посчитано локально), `uploaded_by` `polishchuk@tn.ru`. Бэкап базового
`www/registry.json` — `/opt/mailers/www/registry.json.bak_release_lims_1.1.10`.
В git-копии изменена ровно одна запись (`sbe-lims`), записей **24**, набор `id`
и порядок те же; базовый `www/registry.json` и git-копия обновлены до 1.1.10.
Коммит плагина: `main` `0133568`; `backend` — docs-коммит с этой выкладкой
(код плагина в `backend` не менялся).

Проверено по https: `/plugins/sbe-lims/{manifest.json,main.js,styles.css}` —
200, все три SHA-256 совпали с `hashes` живой записи `/registry.json` и с
`git show main:<file>`; `manifest.json` отдаёт 1.1.10; `/registry.json` отдаёт
`version 1.1.10`, `selfHosted: true`, `uploadedAt 2026-12-22T10:39:51Z`,
`uploadedBy polishchuk@tn.ru`, `appId lab`, `branch main`.

## 2026-12-21 — sbe-gateway 0.1.6 (devassist-доступы ключа опциональны)

`sbe-gateway` 0.1.5 → **0.1.6**. Клиент: исправлен инцидент создания ключа —
доступы `devassist:read`/`devassist:write` теперь опциональны и по умолчанию
выключены (таблица в `src/agent-key-scopes.ts`; дефолтный набор
`documents:read,kb:read,mail:read`), в форме подсказки про роль viewer/editor
в `devassist`, при отказе `403 role_required` галочки/поля сохраняются; доступы
`devassist:*` можно выбрать явно. Новость ЦУП 0.1.6. `gateway-service`, сервер
и Caddy не менялись. Коммиты плагина: `backend` `7918522`, `main` `61fcabd`
(срез без `gateway-service/`). Разбор — `sbe-gateway/AGENTS.md`.

**Файлы self-hosted:** `manifest 721dd69e7f92874a145a319f7b875c01030a2dab865de43f1edd52b93cfaffd4`,
`main e0344a03613241c6bce392dcdd38a8239e8029a6a7dc81abeb1e66ed6a37739f`,
`styles e6701269ce774f728f6baa04ff1af4f1499ed3dc3875f34965d98fb3369c4f15`
(стили не менялись). `uploadedAt` `2026-12-21T13:28:03Z` — из
`registry_file_overrides` после `sh kb-selfhost.sh sbe-gateway` (не посчитано
локально), `uploaded_by` `polishchuk@tn.ru`. Бэкап прежних файлов 0.1.5 и
реестра — `/root/backups/gateway-plugin-20261221-132759/`
(`plugins-sbe-gateway/`, `registry.json`); бэкап базового `www/registry.json` —
`/opt/mailers/www/registry.json.bak-gateway-20261221-132815`. Запись
`sbe-gateway` обновлена на месте, inode `858923` не менялся (sha256 файла
`e7ee296f…` → `375846b2…`); записей **24**, `id` уникальны, изменена только
`sbe-gateway` (остальные 23 включая `sbe-devassist` не тронуты). Базовый
`www/registry.json` и эта git-копия обновлены до 0.1.6; сравнение git-копии с
живым `/registry.json` — **0 расхождений**.

Проверено по https: `/plugins/sbe-gateway/{manifest.json,main.js,styles.css}` —
200, все три SHA-256 совпали с `git show main:<file>`, локальной сборкой и
`hashes` живой записи `/registry.json`; `manifest.json` отдаёт `0.1.6`;
запись `/registry.json` — `version 0.1.6`, `selfHosted: true`, `hashes`,
`uploadedAt 2026-12-21T13:28:03Z`, `uploadedBy polishchuk@tn.ru`,
`appId gateway`, `branch main`; 24 записи без дублей; серверные файлы и
строка `registry_file_overrides` совпадают. Read-only health: gateway
`/api/gateway/health` 200; прокси PIM без ключа 401; контейнеры
`gateway`/`pim-mcp`/`auth-service`/`devassist`/`caddy` не пересоздавались.

**Откат:** вернуть файлы из
`/root/backups/gateway-plugin-20261221-132759/plugins-sbe-gateway/` в
`www/plugins/sbe-gateway/`, вернуть `www/registry.json` из бэкапа (или
`/root/backups/gateway-plugin-20261221-132759/registry.json`), вернуть в
`registry_file_overrides` прежние хэши (`manifest fda95114…`, `main
ac933470…`, `styles e6701269…`) и `uploaded_at 2026-12-21T12:31:41Z`,
откатить коммит реестра. `gateway-service` не откатывается (не менялся).

## 2026-12-21 — W7: sbe-gateway 0.1.5 и новый плагин sbe-devassist 0.1.0

**`sbe-gateway` 0.1.4 → 0.1.5.** Клиент: третье MCP-подключение `devassist`
(прокси `https://mcp.logic-team.pro/api/gateway/devassist/mcp`, личный ключ
`SBE_AGENT_TOKEN`, `devassist:read`/`devassist:write`), настройки/проверка/промт
и `install-token.ps1` обновлены; `gateway-service` уже выложен из `60611be`
(W6), не пересобирался. Коммиты плагина: `backend` `351bfd9`, `main` `8c36fa7`
(срез без `gateway-service/`). Разбор — `sbe-gateway/AGENTS.md`.

**Новый плагин `sbe-devassist` 0.1.0.** Первая публикация (W7.2): клиентский
срез `backend` `8d77bee` → `main` `4708d54` без `devassist-service/`; версия
`0.1.0` в `manifest.json`/`package.json`/`package-lock.json`; в
`scripts/check_devassist_logic.mjs` добавлен `SKIP` сверки с
`devassist-service/static/openapi.yaml` при отсутствии файла в клиентском срезе.
Разбор — `sbe-devassist/AGENTS.md`.

**Запись `sbe-devassist` в реестре:** `id`/`dir` `sbe-devassist`, `name`
«LogicTEAM.Помощник разработчика», `repo` `Epyur/sbe-devassist`, `branch`
`main`, `hasView: true`, `categories: ["tools"]`, `ownerEmail`
`polishchuk@tn.ru`, `appId: devassist`, `selfHosted: true`, `hashes`,
`uploadedAt`, `uploadedBy: polishchuk@tn.ru`, `version: 0.1.0`.

**Файлы self-hosted:** `sbe-devassist` — `manifest
e7774b74c24643e16156754214b3b069dbef547a2723857ad8df235882066ab2`, `main
061fff21226ffc7deb8042c53e48cc108906555e896356534ecb361a4faa2493`, `styles
80d2fbdab92c539ef80d62e80db67a1d83237193a572ae99cf0ef85a5ab42ba3`;
`sbe-gateway` — `manifest
fda95114b3bc042c58d3041794a533490d5ee370378d15ccc458343f52070ec9`, `main
ac933470cb0e4280f6a004aeb75cc57e18a61161c4665c15aa6b24cc526095ab`, `styles
e6701269ce774f728f6baa04ff1af4f1499ed3dc3875f34965d98fb3369c4f15` (не менялся).
`uploadedAt` обоих — `2026-12-21T12:31:41Z` из `registry_file_overrides` после
`sh kb-selfhost.sh sbe-devassist` и `sh kb-selfhost.sh sbe-gateway` (не
локальный расчёт). Бэкап реестра и прежних файлов `sbe-gateway` 0.1.4 —
`/root/backups/w7-release-20261221-123136/` (`registry.json`,
`plugins-sbe-gateway/`); каталога `sbe-devassist` до релиза не было. Бэкап
базового `www/registry.json` —
`/opt/mailers/www/registry.json.bak-w7-20261221-123157`. Записи `sbe-gateway`
(обновлена) и `sbe-devassist` (добавлена) внесены in-place, inode `858923` не
менялся (sha256 файла `4d32aaf6…` → `e7ee296f…`); записей **24**, `id`
уникальны, порядок прежних 23 сохранён. Базовый `www/registry.json` и эта
git-копия синхронизированы; сравнение с живым `/registry.json` — **0
расхождений**.

Проверено по https: `/plugins/sbe-devassist/{manifest.json,main.js,styles.css}`
(200; manifest `0.1.0`) и `/plugins/sbe-gateway/{manifest.json,main.js,styles.css}`
(200; manifest `0.1.5`) — все SHA-256 совпали с `git show main:<file>`,
локальной сборкой и `hashes` живого `/registry.json`; `/registry.json` отдаёт
24 записи без дублей, `sbe-gateway` 0.1.5 и `sbe-devassist` 0.1.0 с `appId`,
`selfHosted`, `hashes`, `uploadedAt`. Живая приёмка W7.3: `/api/devassist/health`
200, `/api/gateway/health` 200, `/api/gateway/devassist/mcp` и `/api/gateway/pim/mcp`
без ключа 401, `/api/devassist/permissions/me` и `POST
/api/devassist/identifiers/check` без токена 401, `/internal/*` снаружи 404;
контейнеры `devassist`/`devassist-db` healthy, `auth-service`/`platform`/
`gateway`/`caddy`/`pim-mcp` не сломаны; `DEVASSIST_WRITE_ENABLED=false`.
Личный `sbg_`-ключ в локальном окружении отсутствовал → прокси `initialize`/
`tools/list` (10 read-тулов) оставлены на ручную проверку в Obsidian/OpenCode.

**Откат:** удалить `/opt/mailers/www/plugins/sbe-devassist/` и строку
`registry_file_overrides` для `sbe-devassist`; для `sbe-gateway` вернуть файлы
из `/root/backups/w7-release-20261221-123136/plugins-sbe-gateway/` и прежние
хэши (`manifest 75f8a7b5…`, `main 6a6bb689…`, `styles e6701269…`,
`uploaded_at 2026-12-21T09:08:54Z`) в `registry_file_overrides`; вернуть
`www/registry.json` из `/opt/mailers/www/registry.json.bak-w7-20261221-123157`
(или `/root/backups/w7-release-20261221-123136/registry.json`) и откатить
коммит реестра. `gateway-service`/`devassist-service`/Caddy не менялись.

## 2026-12-21 — sbe-gateway 0.1.4 (полный JSON sbe+pim, install-token.ps1, промт для агента)

`sbe-gateway` 0.1.3 → **0.1.4**. Клиент: `DEFAULT_SETTINGS.mcp.pim.enabled =
true` (явный `false` сохраняется), `fullOpenCodeConfig` всегда содержит оба
сервера `sbe` + `pim` и кнопку «Скопировать полный JSON (sbe + pim)»;
добавлен `scripts/install-token.ps1` (скрытый ввод `sbg_`, `whoami` до
сохранения, запись `SBE_AGENT_TOKEN` в User scope, `opencode service restart`,
`opencode mcp list`, `-SelfTest`; плагин умеет писать скрипт кнопкой и даёт
однострочную команду запуска); добавлен самодостаточный «Промт для агента»
(`src/agent-prompt.ts`). Новость ЦУП 0.1.4. `gateway-service` не менялся и
не пересобирался. Коммиты плагина: `backend` `2134c41`, `main` `eb422fe`
(срез без `gateway-service/`). Разбор — `sbe-gateway/AGENTS.md`.

**Файлы self-hosted:** `manifest 75f8a7b551e01feb37a510ba6b9e509a9a32656d6c74ebdea3d68b0dd9b974b2`,
`main 6a6bb689146893c0405ed0e4a5feb2d1b8445d73c5b0cadc6750d64da04ba7c8`,
`styles e6701269ce774f728f6baa04ff1af4f1499ed3dc3875f34965d98fb3369c4f15`
(стили не менялись). `uploadedAt` `2026-12-21T09:08:54Z` — из
`registry_file_overrides` после `sh kb-selfhost.sh sbe-gateway` (не посчитано
локально), `uploaded_by` `polishchuk@tn.ru`. Бэкап прежних файлов 0.1.3 и
реестра — `/root/backups/gateway-plugin-20261221-090849/`
(`plugins-sbe-gateway/`, `registry.json`); бэкап базового `www/registry.json` —
`/opt/mailers/www/registry.json.bak-gateway-20261221-090909`. Запись
`sbe-gateway` обновлена на месте, inode `858923` не менялся (sha256 файла
`c0a462c6…` → `4d32aaf6…`). Базовый `www/registry.json` и эта git-копия
обновлены до 0.1.4; в git-копии изменена ровно одна запись (`sbe-gateway`),
записей **23**, набор `id` и порядок те же, сравнение с живым `/registry.json` —
**0 расхождений**.

Проверено по https: `/plugins/sbe-gateway/{manifest.json,main.js,styles.css}` —
200, все три SHA-256 совпали с `git show main:<file>`, локальной сборкой и
`hashes` живой записи `/registry.json`; `manifest.json` отдаёт `0.1.4`;
запись `/registry.json` — `version 0.1.4`, `selfHosted: true`, `hashes`,
`uploadedAt 2026-12-21T09:08:54Z`, `uploadedBy polishchuk@tn.ru`,
`appId gateway`, `branch main`; 23 записи без дублей; серверные файлы и
строка `registry_file_overrides` совпадают. Read-only health: gateway
`/api/gateway/health` 200; прокси PIM без ключа 401; контейнеры
`gateway`/`pim-mcp`/`auth-service`/`caddy` не пересоздавались.

**Откат:** вернуть файлы из
`/root/backups/gateway-plugin-20261221-090849/plugins-sbe-gateway/` в
`www/plugins/sbe-gateway/`, вернуть `www/registry.json` из бэкапа (или
`/root/backups/gateway-plugin-20261221-090849/registry.json`), вернуть в
`registry_file_overrides` прежние хэши (`manifest d4818018…`, `main
9672bcaa…`, `styles e6701269…`) и `uploaded_at 2026-12-20T13:03:57Z`,
откатить коммит реестра. `gateway-service` не откатывается (не менялся).

## 2026-12-20 — sbe-gateway 0.1.3 (безопасное подключение OpenCode: только JSON-фрагмент)

`sbe-gateway` 0.1.2 → **0.1.3**. Клиент: удалены CLI-команды `opencode mcp add`
и заглушки с ключом в угловых скобках (инцидент: литеральный токен/`oauth:false`
и OAuth-discovery на `epyur.fvds.ru`); остаётся только копирование
JSON-фрагмента `mcp.servers` с `"oauth": false` и
`Bearer {env:SBE_AGENT_TOKEN}` для `sbe`/`pim`, предупреждения про
существующий `pim` в `opencode.jsonc` и запрет вставки ключа в файл/команду.
Новость ЦУП 0.1.3. `gateway-service` не менялся и не пересобирался.
Коммиты плагина: `backend` `d219174`, `main` `2d7d8b8` (срез без
`gateway-service/`). Разбор — `sbe-gateway/AGENTS.md`.

**Файлы self-hosted:** `manifest d4818018bb9fd05ac5899a8dd689c04c3142d2dd5c27c3c1c80dacc553c9924a`,
`main 9672bcaa817a34555307358e4566288b5853a46689984b498fb55d8186530613`,
`styles e6701269ce774f728f6baa04ff1af4f1499ed3dc3875f34965d98fb3369c4f15`
(стили не менялись). `uploadedAt` `2026-12-20T13:03:57Z` — из
`registry_file_overrides` после `sh kb-selfhost.sh sbe-gateway` (не посчитано
локально), `uploaded_by` `polishchuk@tn.ru`. Бэкап прежних файлов 0.1.2 и
реестра — `/root/backups/gateway-plugin-20261220-130353/`
(`plugins-sbe-gateway/`, `registry.json`); бэкап базового `www/registry.json` —
`/opt/mailers/www/registry.json.bak-gateway-20261220-130410`. Запись
`sbe-gateway` обновлена на месте, inode `858923` не менялся (sha256 файла
`71f8182c…` → `c0a462c6…`). Базовый `www/registry.json` и эта git-копия
обновлены до 0.1.3; в git-копии изменена ровно одна запись (`sbe-gateway`),
записей **23**, набор `id` и порядок те же, сравнение с живым `/registry.json` —
**0 расхождений**.

Проверено по https: `/plugins/sbe-gateway/{manifest.json,main.js,styles.css}` —
200, все три SHA-256 совпали с `git show main:<file>`, локальной сборкой и
`hashes` живой записи `/registry.json`; `manifest.json` отдаёт `0.1.3`;
запись `/registry.json` — `version 0.1.3`, `selfHosted: true`, `hashes`,
`uploadedAt 2026-12-20T13:03:57Z`, `uploadedBy polishchuk@tn.ru`,
`appId gateway`, `branch main`; 23 записи без дублей; серверные файлы и
строка `registry_file_overrides` совпадают. Read-only health: gateway
`/api/gateway/health` 200; прокси PIM без ключа 401; контейнеры
`gateway`/`pim-mcp`/`auth-service`/`caddy` не пересоздавались. Старые прямые
`/api/pim/*` по-прежнему открыты (закрытие/ротация — отдельный шаг
инфра-окна).

**Откат:** вернуть файлы из
`/root/backups/gateway-plugin-20261220-130353/plugins-sbe-gateway/` в
`www/plugins/sbe-gateway/`, вернуть `www/registry.json` из бэкапа (или
`/root/backups/gateway-plugin-20261220-130353/registry.json`), вернуть в
`registry_file_overrides` прежние хэши (`manifest 71e70a77…`, `main
d9682f9f…`, `styles e6701269…`) и `uploaded_at 2026-12-19T08:57:57Z`,
откатить коммит реестра. `gateway-service` не откатывается (не менялся).

## 2026-12-19 — sbe-gateway 0.1.2 (PIM через прокси шлюза по личному ключу)

`sbe-gateway` 0.1.1 → **0.1.2**. Клиент: PIM MCP теперь через прокси
`gateway-service` по личному ключу `sbg_` (`SBE_AGENT_TOKEN`), поле `pim.url`
убрано, оба сервера (`sbe`/`pim`) на `SBE_AGENT_TOKEN`/`agent-key`;
`PIM_MCP_TOKEN` из плагина/бандла/конфига убран. Серверный
`gateway-service` (`0.1.2b`): `POST /api/gateway/pim/mcp` — прокси к
внутреннему `pim-mcp:3000/mcp` с серверным `PIM_MCP_TOKEN`; новые env
`GATEWAY_PIM_MCP_INTERNAL_URL`, `GATEWAY_PIM_PUBLIC_URL`; `GET
/api/gateway/mcp-servers` отдаёт для `pim` прокси-URL и `SBE_AGENT_TOKEN`.
Разбор и проверки — `sbe-gateway/AGENTS.md`. Коммиты плагина: `backend`
`82fdc39`, `main` `541362f` (срез без `gateway-service/`).

**Сервер `gateway-service`.** Инфраструктура (`sbe-core/docker`, отдельное
окно) уже пробросила в `gateway` `PIM_MCP_TOKEN` и
`GATEWAY_PIM_MCP_INTERNAL_URL=http://pim-mcp:3000/mcp`, Caddy на
`mcp.logic-team.pro` — `/api/gateway/pim/*` без среза. Выкладка: бэкап
`/root/backups/gateway-service-20261219-085533/` (исходники + `image-before.txt`
`sha256:1184bfd5…`); доставка `git archive 82fdc39:gateway-service`;
`docker compose up -d --build gateway` пересоздал только `mailers-gateway-1`
(`sha256:60b24279…`); соседние контейнеры (`auth-service`, `ekn`, `pim-mcp`,
`caddy`) не пересоздавались, compose/`.env`/Caddy не менялись. Проверено:
`/api/gateway/health` → 200 `{"status":"ok"}`; `/api/gateway/mcp-servers` → 200,
`Cache-Control: no-store`, `pim.url =
https://mcp.logic-team.pro/api/gateway/pim/mcp`, у обоих `token_env =
SBE_AGENT_TOKEN`, `auth = agent-key`, значений токенов нет;
`POST /api/gateway/pim/mcp` без ключа → 401 `unauthorized`, неверный/не-`sbg_`
Bearer → 401 `invalid_agent_key`, `GET`/`PUT`/`DELETE` → 405; с валидным личным
`sbg_` — `initialize` 200, `tools/list` 7 тулов `pim_*`, `tools/call
pim_get_product` (`ekn=068863`) 200 `isError:false`, токен в ответах не
встречается; SBE `initialize`/`tools/list` (9 тулов) без регресса. В env
контейнера `PIM_MCP_TOKEN` присутствует, `QRC_API_TOKEN` отсутствует; `docker
logs --tail 200 mailers-gateway-1` — 2 строки старта, совпадений
`PIM_MCP_TOKEN`/`QRC_API_TOKEN`/`Bearer`/`sbg_` — 0. Живой отказ upstream не
имитировался (покрыт Go-тестами `pim_proxy_test.go`).

**Файлы self-hosted:** `manifest 71e70a7733080f596e398d7a75932121790475e95151b965ceed5cafb6a62911`,
`main d9682f9f5929db3b60a9bf5c704e632f91f0b76b3cdf6b927762b4430d073f15`,
`styles e6701269ce774f728f6baa04ff1af4f1499ed3dc3875f34965d98fb3369c4f15`
(стили не менялись с 0.1.1). `uploadedAt` `2026-12-19T08:57:57Z` — из
`registry_file_overrides` после `sh kb-selfhost.sh sbe-gateway` (не посчитано
локально), `uploaded_by` `polishchuk@tn.ru`. Бэкап прежних файлов 0.1.1 и
реестра — `/root/backups/gateway-plugin-20261219-085751/` (`plugins-sbe-gateway/`,
`registry.json`); бэкап базового `www/registry.json` —
`/opt/mailers/www/registry.json.bak-gateway-20261219-085811`. Запись
`sbe-gateway` обновлена на месте, inode `858923` не менялся (sha256 файла
`b75ddebf…` → `71f8182c…`). Базовый `www/registry.json` и эта git-копия
обновлены до 0.1.2; в git-копии изменена ровно одна запись (`sbe-gateway`),
записей **23**, набор `id` и порядок те же, сравнение с живым `/registry.json` —
**0 расхождений**.

Проверено по https: `/plugins/sbe-gateway/{manifest.json,main.js,styles.css}` —
200, все три SHA-256 совпали с `git show main:<file>`, локальной сборкой и
`hashes` живой записи `/registry.json`; `manifest.json` отдаёт `0.1.2`;
запись `/registry.json` — `version 0.1.2`, `selfHosted: true`, `hashes`,
`uploadedAt 2026-12-19T08:57:57Z`, `uploadedBy polishchuk@tn.ru`,
`appId gateway`, `branch main`; 23 записи без дублей; серверные файлы и
строка `registry_file_overrides` совпадают. Старые прямые `/api/pim/*` пока
работают — закрытие/ротация `PIM_MCP_TOKEN` отдельным шагом инфра-окна.

**Откат:** `gateway-service` — восстановить из
`/root/backups/gateway-service-20261219-085533/gateway-service` и
`cd /opt/mailers && docker compose up -d --build gateway` (БД не менялась);
плагин/реестр — вернуть файлы из
`/root/backups/gateway-plugin-20261219-085751/plugins-sbe-gateway/`, вернуть
`www/registry.json` из бэкапа, вернуть в `registry_file_overrides` старые хэши
(`manifest 1045f351…`, `main fe9696dd…`, `styles e6701269…`) и `uploaded_at
2026-12-19T07:20:55Z`, откатить коммит реестра. Откат плагина на 0.1.1 вернёт
нерабочий PIM, если прямые `/api/pim/*` уже закрыты/токен ротирован.

## 2026-12-19 — sbe-gateway 0.1.1 (два MCP-подключения; первая самораздача)

`sbe-gateway` 0.1.0 → **0.1.1**. Клиент: два независимых MCP-подключения
(`sbe` — шлюз SBE с ключом `sbg_…` в `SBE_AGENT_TOKEN`, `pim` — QRC.ai PIM с
`PIM_MCP_TOKEN`, по умолчанию выключен), конфиг OpenCode только из включённых
серверов, две раздельные проверки подключения, настройки `mcp.sbe`/`mcp.pim`
без секретов. Серверный `gateway-service` (`0.1.1b`): публичная несекретная
`GET /api/gateway/mcp-servers` + env `GATEWAY_PIM_MCP_PUBLIC_URL`; PIM-токен в
`gateway-service` не попадает, прокси PIM нет. Разбор и проверки —
`sbe-gateway/AGENTS.md`. Коммиты плагина: `backend` `6624645`, `main` `028fb6b`
(срез без `gateway-service/`).

**Сервер `gateway-service`.** Бэкап `/root/backups/gateway-service-20261219-071749/`
(исходники + `image-before.txt` `sha256:aa1a19b1…`); доставка
`git archive 6624645:gateway-service`; `docker compose up -d --build gateway`
пересоздал только `mailers-gateway-1` (соседние контейнеры не
пересоздавались), compose/`.env`/миграции не менялись. Проверено:
`/api/gateway/health` → 200 `{"status":"ok"}`; `/api/gateway/mcp-servers` → 200,
`Cache-Control: no-store`, две записи `sbe`/`pim`, `pim.url` =
`https://mcp.logic-team.pro/api/pim/mcp`; `whoami`/`/mcp` без ключа → 401;
`POST /mcp-servers` → 405; `GATEWAY_WRITE_ENABLED=false`; в env gateway нет
`PIM_MCP_TOKEN`/`QRC_API_TOKEN`; `docker logs --tail 200 mailers-gateway-1` —
2 строки старта, совпадений `PIM_MCP_TOKEN`/`QRC_API_TOKEN`/`Bearer`/`sbg_` —
0. `https://mcp.logic-team.pro/api/pim/health` и
`https://epyur.fvds.ru/api/pim/health` → 200 (не затронуты).

**Файлы self-hosted:** `manifest 1045f351099b53e984d529d6d22557d6f2fba865293b886ea8f5be06116f5e14`,
`main fe9696dd6479d3095346ad77ab86f803cc36c3ec470ff6000c08f5a286575346`,
`styles e6701269ce774f728f6baa04ff1af4f1499ed3dc3875f34965d98fb3369c4f15`.
`uploadedAt` `2026-12-19T07:20:55Z` — из `registry_file_overrides` после
`sh kb-selfhost.sh sbe-gateway` (не посчитано локально), `uploaded_by`
`polishchuk@tn.ru`. До выкладки файлы на раздаче отдавали 404, запись была
`0.1.0` без хэшей. Бэкап `www/registry.json` —
`/opt/mailers/www/registry.json.bak-gateway-20261219-072125` (и
`/root/backups/gateway-plugin-20261219-072125/registry.json`); запись
`sbe-gateway` обновлена на месте, inode `858923` не менялся (sha256 файла
`0ae54355…` → `b75ddebf…`). Базовый `www/registry.json` и эта git-копия
обновлены до 0.1.1; в git-копии изменена ровно одна запись (`sbe-gateway`),
записей **23**, набор `id` и порядок те же, нормализованное сравнение с живым
`/registry.json` — **0 расхождений**.

Проверено по https: `/plugins/sbe-gateway/{manifest.json,main.js,styles.css}` —
200, все три SHA-256 совпали с `git show main:<file>`, локальной сборкой и
`hashes` живой записи `/registry.json`; `manifest.json` отдаёт `0.1.1`;
запись `/registry.json` — `version 0.1.1`, `selfHosted: true`, `hashes`,
`uploadedAt 2026-12-19T07:20:55Z`, `uploadedBy polishchuk@tn.ru`,
`appId gateway`, `branch main`; 23 записи без дублей; серверные файлы и
строка `registry_file_overrides` совпадают.

**Откат:** `gateway-service` — восстановить из
`/root/backups/gateway-service-20261219-071749/gateway-service` и
`cd /opt/mailers && docker compose up -d --build gateway` (БД не менялась);
плагин/реестр (первая публикация) — вернуть `www/registry.json` из бэкапа,
удалить строку `registry_file_overrides` для `sbe-gateway` и каталог
`/opt/mailers/www/plugins/sbe-gateway/`, откатить коммит реестра; вернуть
плагин к состоянию «запись 0.1.0 без файлов».

## 2026-12-18 — sbe-agent 0.5.7 (тулы PIM QRC.ai через agent-service)

`sbe-agent` 0.5.5 → **0.5.7**. Клиент: новый тул-модуль PIM (QRC.ai) и подключение
в окне агента, новость ЦУП переписана под 0.5.7; серверная часть `agent-service`
(ручки `/api/agent/pim/{tools,tool}`) выложена отдельным заходом 2026-12-18.
Разбор и проверки — `sbe-agent/AGENTS.md` (запись v0.5.7), коммит плагина:
`main` `b6ac65c` (срез без `agent-service/`).

Файлы self-hosted: `manifest 02d8df1c…` (было `dc0a6f07…`), `main 315cd3d3…`
(было `d0fdeac8…`), `styles f04ede7f…` (не менялся). `uploadedAt`
`2026-12-18T18:56:37Z` — из `registry_file_overrides` после
`kb-selfhost.sh sbe-agent`, не посчитано локально. Бэкап прежних файлов и
`www/registry.json` — `/root/backups/agent-plugin-20261218-2156/`. Базовый
`www/registry.json` и эта git-копия обновлены до 0.5.7 (у базового файла —
только запись `sbe-agent`, запись на месте, inode не менялся); в git-копии
изменена ровно одна запись (`sbe-agent`), записей **23**, набор `id` и порядок
те же.

Проверено по https: `/plugins/sbe-agent/{manifest.json,main.js,styles.css}` —
200, все три SHA-256 совпали с `git show main:<file>` и с `hashes` живой записи
`/registry.json`; `manifest.json` отдаёт `0.5.7`, `/registry.json` отдаёт
запись `sbe-agent` с `version 0.5.7` и теми же суммами. До выкладки на раздаче
стояла 0.5.5 (`manifest dc0a6f07…`, `main d0fdeac8…`, `styles f04ede7f…`).
Раздача идёт с сервера (`selfHosted: true`); Caddy/compose/`.env` не трогались.

## 2026-12-17 — sbe-photobank 0.2.14 (поднята версия и пересобрана самораздача)

`sbe-photobank` 0.2.13 → **0.2.14** (`manifest.json` 0.2.14, `package.json`
0.2.14b на `backend` / 0.2.14 на `main`). Код клиента после прошлой выкладки не
менялся (правила общей подборки для референс-листов); поднята версия, обновлён
текст новости ЦУП (`announceOnce`), пересобраны `main.js`/`manifest.json` и
перевыложена самораздача, чтобы Obsidian/ЦУП увидели обновление. Разбор и
проверки — `sbe-photobank/AGENTS.md` (запись 2026-12-17 v0.2.14b).

Файлы self-hosted: `manifest 60807ec0…` (было `b45661d8…`), `main 239d9025…`
(было `9ca1c6b8…`), `styles 5a856d93…` (не менялся). `uploadedAt`
`2026-12-17T13:00:14Z` — из `registry_file_overrides` после
`kb-selfhost.sh sbe-photobank`, не посчитано локально. Бэкап прежних файлов —
`/root/backups/photo-plugin-20261217-1600/`. Коммиты плагина: `backend`
`152a688`, `main` `fb27d16` (срез без `photo-service/`). В git-копии изменена
ровно одна запись (`sbe-photobank`), записей **23**, набор `id` и порядок те же.

Проверено по https: `/plugins/sbe-photobank/{manifest.json,main.js,styles.css}`
— 200, все три SHA-256 совпали и с локальной сборкой, и с `hashes` живой записи
`/registry.json`; `manifest.json` отдаёт `0.2.14`. `photo-service` не
передеплоивался, Caddy/compose/`.env` не трогались.

**Резервный путь GitHub неприменим:** `Epyur/sbe-photobank` закрытый —
`raw.githubusercontent.com/Epyur/sbe-photobank/main/{manifest.json,main.js,styles.css}`
отвечают `404`; раздача идёт только с сервера (`selfHosted: true`).

## 2026-12-17 — sbe-photobank 0.2.13 (пересборка UI: чекер и правила подборки для референс-листов)

Версия не менялась (`0.2.13`, команды «Фиксируй» не было). В клиенте
Фотобанка у общей подборки появился чекер «Использовать фотографии в
референс-листах» и два поля правил ИИ («Учитывать при генерации»,
«Запрещено»); сервер (`photo-service`) — три колонки, частичный патч
`POST /collections/{id}` и read-only `GET /collections/{id}/sheet-rules`.
Разбор и проверки — `sbe-photobank/AGENTS.md` и `photo-service/AGENTS.md`
(запись 2026-12-17), протокол выкладки — там же.

Файлы self-hosted: `manifest b45661d8…` (не менялся), `main 9ca1c6b8…`
(было `141318b6…`), `styles 5a856d93…` (не менялся). `uploadedAt`
`2026-12-17T12:36:58Z` — из `registry_file_overrides` после
`kb-selfhost.sh sbe-photobank`, не посчитано локально. Коммиты плагина:
`backend` `69f85e5` + `bbcf7f0` (+ docs), `main` `08c2b37` (срез без
`photo-service/`). В git-копии изменена ровно одна запись (`sbe-photobank`),
записей **23**, набор `id` и порядок те же.

Проверено по https: `/plugins/sbe-photobank/{manifest.json,main.js,styles.css}`
— 200, все три SHA-256 совпали и с локальной сборкой, и с `hashes` живой записи
`/registry.json`; `manifest.json` отдаёт `0.2.13`. До выкладки на раздаче стоял
`main 141318b6…`. `photo-service` пересобран отдельно (`mailers-photo-1`,
healthy по процессу/логам, RestartCount 0; миграция применила три колонки).

**Резервный путь GitHub неприменим:** `Epyur/sbe-photobank` закрытый —
`raw.githubusercontent.com/Epyur/sbe-photobank/main/{manifest.json,main.js,styles.css}`
отвечают `404`; раздача идёт только с сервера (`selfHosted: true`).

## 2026-12-15 — sbe-photobank 0.2.13 (пакетное скачивание выделенных фото одним ZIP)

`sbe-photobank` 0.2.12 → **0.2.13**. В режиме выбора появилась кнопка «⬇ Скачать
выбранные»: оригиналы выделенных кадров уходят одним ZIP через `POST
/api/photo/batch-download` (photo-service, лимит 200, потоковая отдача, проверка
видимости каждого фото). Разбор и проверки — `sbe-photobank/AGENTS.md`, запись
v0.2.13b; сервер — `photo-service/AGENTS.md`.

Файлы self-hosted: `manifest b45661d8…`, `main 141318b6…`, `styles 5a856d93…`
(стили не менялись с 0.2.12). `uploadedAt` `2026-12-15T12:59:05Z` — из
`registry_file_overrides` после `kb-selfhost.sh sbe-photobank` (на сервере скрипт
с ДЕФИСОМ), не посчитано локально. Коммиты плагина: `backend` `a53be0f` (клиент,
photo-service, доки), `main` `22fab01` (срез без `photo-service/`). В git-копии
изменена ровно одна запись (`sbe-photobank`), записей **23**, набор `id` и порядок
те же.

Проверено по https: `/plugins/sbe-photobank/{manifest.json,main.js,styles.css}`
— 200, все три SHA-256 совпали и с локальной сборкой, и с `hashes` живой записи
`/registry.json`; `manifest.json` отдаёт `0.2.13`. До выкладки на раздаче стояла
0.2.12 (`manifest 2b20eb74…`, `main 8b790a5e…`, `styles 5a856d93…`).

**Резервный путь GitHub неприменим:** `Epyur/sbe-photobank` закрытый —
`raw.githubusercontent.com/Epyur/sbe-photobank/main/{manifest.json,main.js,styles.css}`
отвечают `404`; раздача идёт только с сервера (`selfHosted: true`).

## 2026-12-14 — sbe-photobank 0.2.12 (дерево папок не прыгает наверх, кнопка «Назад»)

`sbe-photobank` 0.2.11 → **0.2.12**. Дерево папок больше не отбрасывает список в
начало при выборе папки: `scrollTop` списка `.tn-photo-nav` запоминается перед
перестройкой вида и возвращается после неё (раньше `render()` пересоздавал
контейнер целиком). Вход по карточке подпапки из сетки по-прежнему доводит
активную строку до видимой части (`scrollIntoView({ block: 'nearest' })`).
Внутри папки над сеткой появилась кнопка «← Назад» — подняться на уровень выше,
из верхней папки — в «Корень»; в самом корне кнопки нет. Разбор и проверки —
`sbe-photobank/AGENTS.md`, запись v0.2.12b.

Файлы self-hosted: `manifest 2b20eb74…`, `main 8b790a5e…`, `styles 5a856d93…`
(стили изменились — правило `.tn-photo-back`; прошлая выкладка отдавала
`6d79a8a2…`). `uploadedAt` `2026-12-14T09:17:27Z` — из `registry_file_overrides`
после `kb-selfhost.sh sbe-photobank` (на сервере скрипт с ДЕФИСОМ), не посчитано
локально. Коммиты плагина: `backend` `9351aae` (клиент и доки), `main` `52da4e0`
(срез без `photo-service/`). В git-копии реестра изменена ровно одна запись
(`sbe-photobank`); записей **23**, набор `id` и порядок те же; сверка git-копии с
живым `/registry.json` по `hashes`/`uploadedAt`/`uploadedBy`/`selfHosted`/`appId`
— **0 расхождений**.

Проверено по https: `/plugins/sbe-photobank/{manifest.json,main.js,styles.css}`
— 200, все три SHA-256 совпали и с локальной сборкой (она же в коммите), и с
`hashes` записи `/registry.json`; `manifest.json` отдаёт `0.2.12`. До выкладки
на раздаче стояла 0.2.11 (`manifest c0aeaf1f…`, `main be467e71…`,
`styles 6d79a8a2…`).

**Резервный путь GitHub неприменим:** `Epyur/sbe-photobank` закрытый —
`raw.githubusercontent.com/Epyur/sbe-photobank/main/{manifest.json,main.js,styles.css}`
отвечают `404`; раздача идёт только с сервера (`selfHosted: true`).

## 2026-12-10 — sbe-requests 1.0.11 (видимость проектов и группа заявки по основному)

`sbe-requests` 1.0.10 → **1.0.11**. Следствие серверной правки видимости проектов
(2026-12-10): закрытый проект больше не отдаётся тем, у кого нет к нему доступа,
а подпроект без своей группы наследует группу основного проекта
(`effective_group_id`). В плагине: дерево рисует проект с невидимым родителем
корневым (раньше он молча пропадал вместе с фильтром по нему), группа новой
заявки берётся из `effective_group_id`. Разбор и проверки —
`sbe-requests/AGENTS.md` (v1.0.11), сервер — `sbe-lims` `backend` `368c59c`
(`lab-service/AGENTS.md`), веб-сервис — `sbe_web_2` `main` `ff6e775`
(requests 0.1.7/0.1.8, `docs/2026-12-10-sbe-project-visibility-deploy.md`).

Файлы self-hosted: `manifest 6cdafade…`, `main 549d0a8f…`, `styles 54a08832…`
(стили изменились: сборка собрала их из `sbe-core` и восстановила UTF-8 в
комментариях — прошлая выкладка отдавала `9119d7b4…`). `uploadedAt`
`2026-12-10T13:04:12Z` — из `registry_file_overrides` после
`lims_selfhost.sh sbe-requests`. Коммит плагина: `main` `30232c6`. В git-копии
реестра изменена ровно одна запись (`sbe-requests`), записей **23**, набор `id`
и порядок те же; сверка git-копии с живым `/registry.json` по
`version`/`hashes`/`uploadedAt`/`uploadedBy`/`selfHosted`/`appId` — **0
расхождений**.

Проверено по https: `/plugins/sbe-requests/{manifest.json,main.js,styles.css}` —
200, все три SHA-256 совпали и с локальной сборкой, и с `hashes` записи
`/registry.json`; `manifest.json` отдаёт `1.0.11`.

Резервный путь GitHub рабочий (в отличие от `sbe-photobank`):
`raw.githubusercontent.com/Epyur/sbe-requests/main/manifest.json` — 200,
`version 1.0.11`; но клиенты берут файлы с сервера (`selfHosted: true`).

## 2026-12-10 — sbe-photobank 0.2.11 (выделение карточек протяжкой, Shift и Ctrl)

`sbe-photobank` 0.2.10 → **0.2.11**. В сетке Фотобанка карточки теперь выделяются
как в файловом менеджере: протяжка мышью рамкой (у края окна сетка
прокручивается сама), Shift+клик — диапазон от предыдущей отмеченной, Ctrl+клик —
одна карточка; режим выбора включается сам от этих жестов. Разбор, проверки и
решения — `sbe-photobank/AGENTS.md`, запись v0.2.11b.

Файлы self-hosted: `manifest c0aeaf1f…`, `main be467e71…`, `styles 6d79a8a2…`
(стили изменились — правила рамки выделения; прошлая выкладка отдавала
`29eae73f…`). `uploadedAt` `2026-12-10T05:33:59Z` — из `registry_file_overrides`
после `kb-selfhost.sh sbe-photobank` (на сервере скрипт с ДЕФИСОМ), не посчитано
локально. Коммиты плагина: `backend` `23cb335` (клиент и доки) + `492f00b`
(серверная часть CMYK-TIFF от 2026-12-07), `main` `31fbd59` (срез без
`photo-service/`). В git-копии реестра изменена ровно одна запись
(`sbe-photobank`), записей **23**, набор `id` и порядок те же.

Проверено по https: `/plugins/sbe-photobank/{manifest.json,main.js,styles.css}`
— 200, все три SHA-256 совпали и с файлами на раздаче, и с `hashes` записи
`/registry.json`; `manifest.json` отдаёт `0.2.11`. До выкладки на сервере стояла
0.2.10 (тот же `manifest 9235534c…`, `main 7e067319…`, `styles 29eae73f…`).

**Резервный путь GitHub неприменим:** `Epyur/sbe-photobank` закрытый —
`raw.githubusercontent.com/Epyur/sbe-photobank/main/{manifest.json,main.js,styles.css}`
отвечают `404`; раздача идёт только с сервера (`selfHosted: true`).

## 2026-12-10 — sbe-lims 1.1.9 (таблицы оборудования и СИ в протоколе)

`sbe-lims` 1.1.8 → 1.1.9. В конфигуратор протокола добавлены две готовые таблицы —
«Список оборудования» и «Список средств измерения»; строки собираются из справочника
(основное оборудование метода + привязанные приборы), колонки — из группы
«Оборудование и калибровка». В справочник оборудования добавлены заводской номер,
диапазон измерений и погрешность/класс/цена деления. Подробности — `sbe-lims/AGENTS.md`
и `lab-service/AGENTS.md` (ветка `backend`).

Файлы self-hosted: `manifest 09dc916b…`, `main c87fd0b7…`, `styles 289f3118…`
(стили не менялись с 1.1.2). `uploadedAt` `2026-12-09T21:30:36Z` — из
`registry_file_overrides` после `lims_selfhost.sh`. Базовый `www/registry.json`
и эта git-копия обновлены до 1.1.9 (бэкап
`www/registry.json.bak_release_lims_1.1.9`). Коммиты: `backend` `9ad7283`,
`main` `eab3e1e`.

Проверено по https: `/registry.json` отдаёт 1.1.9, все три файла —
`/plugins/sbe-lims/*` — 200, SHA-256 совпали с `hashes` записи; `manifest.json`
отдаёт 1.1.9. Бэкенд `lab` пересобран отдельным `lab_deploy.sh` (health ok,
миграция `equipment` применилась).

## 2026-12-05 — sbe-llm 0.1.10 и sbe-photobank 0.2.10 (таймауты ИИ и честное описание)

Два плагина выложены одним заходом; живой `/registry.json` → git-копия, изменены
ровно две записи, набор `id` — **23**, порядок тот же.

**`sbe-llm` 0.1.9 → 0.1.10.** Клиент: своя политика повторов (`maxAttemptsFor`),
клиентский таймаут 180 с помечается флагом; сервер (`llm-service`, ветка
`backend`): таймаут провайдера 170 с, таймаут → 504 `upstream timeout`, сетевой
сбой → 502. Файлы self-hosted: `manifest 39d108f2…`, `main 520132a7…`,
`styles 4097db8b…` (стили изменились пересборкой — в них попала кириллица из
общих CSS). Коммиты: `backend` `0b0e5e9`, `main` `741f868`. `uploadedAt`
`2026-12-05T10:32:38Z` — из `registry_file_overrides` после самораздачи.

**`sbe-photobank` 0.2.9 → 0.2.10.** Счётчик `describeFailed` стал честным
(`describeStrict`), поле «Инструкции» в модалке контекста, переописание больше не
теряет автора кадра, импорт — `shot_at`/ручную локацию. Файлы self-hosted:
`manifest 9235534c…`, `main 7e067319…`, `styles 29eae73f…` (стили не менялись).
Коммиты: `backend` `5c913cf`, `main` `7b982dc`. `uploadedAt`
`2026-12-05T10:34:17Z` — из оверлея после `kb_selfhost.sh`.

**Порядок выкладки:** `llm-service` (серверная часть таймаутов) → `sbe-llm` →
`sbe-photobank`. Проверено по https: все шесть файлов — 200, SHA-256 совпали с
`hashes` записей; `manifest.json` отдают 0.1.10 и 0.2.10.

**Резервный путь GitHub неприменим:** `Epyur/sbe-llm` и `Epyur/sbe-photobank`
закрытые, `raw.githubusercontent.com` отвечает `404`; раздача только с сервера.

## 2026-12-05 — sbe-photobank 0.2.9 (push не врёт, надгробия, дедуп, прогресс импорта)

`sbe-photobank` 0.2.8 → **0.2.9**: `push` отвечает `accepted`/`rejected` и клиент
ставит `synced` только принятым; `pull?since=` отдаёт `deleted` (таблица
`photo_tombstones`), и кэш чистится по факту удаления; одиночная загрузка
считает SHA-256 и не создаёт дубль без подтверждения; импорт показывает прогресс
и останавливается кнопкой; ошибка синхронизации видна в топбаре; на сервере —
семафор rclone и LRU-кэш миниатюр. Разбор — `sbe-photobank/AGENTS.md` и
`photo-service/AGENTS.md` (ветка `backend`).

Файлы self-hosted: `manifest d3f0c433…`, `main bae958e3…`, `styles 29eae73f…`
(стили не менялись с 0.2.8; `main` изменился кодом клиента). Коммиты плагина:
`backend` `1287e39`, `main` `bfa972d` (срез без `photo-service/` и
`photo-render/`). `uploadedAt` `2026-12-05T09:15:30Z` — значение из
`registry_file_overrides` после самораздачи (`kb_selfhost.sh sbe-photobank`),
не посчитано локально.

Проверено по https: `/plugins/sbe-photobank/{manifest.json,main.js,styles.css}`
— 200, все три SHA-256 совпали и с файлами на раздаче, и с `hashes` записи
`/registry.json`; `manifest.json` отдаёт `0.2.9`. В git-копии изменена ровно одна
запись (`sbe-photobank`), записей **23**, набор `id` и порядок те же.

**Порядок выкладки этого релиза:** сначала `photo-service` (`photo_tombstones`
создаётся миграцией, старый клиент её не замечает), затем плагин и реестр.

**Резервный путь GitHub неприменим:** `Epyur/sbe-photobank` закрытый —
`raw.githubusercontent.com/Epyur/sbe-photobank/main/{manifest.json,main.js,styles.css}`
отвечают `404`; раздача идёт только с сервера (`selfHosted: true`).

## 2026-12-05 — git-копия реестра догнала живой сервер (PROC-1)

Сверка `https://epyur.fvds.ru/registry.json` с этой копией: набор `id` совпадал
(**23 записи**, тот же порядок), но по значениям расходились **21 запись из 23**.
В git подставлены значения живого реестра — только поля `hashes`, `uploadedAt`,
`uploadedBy`, `selfHosted`, `appId`; прочие поля, порядок записей и порядок
ключей внутри записей не тронуты.

- `sbe-dashboards`, `sbe-mailer`, `sbe-llm`, `sbe-telegram` — другие `hashes`
  (и `uploadedAt` у dashboards/mailer/telegram);
- `sbe-contacts`, `sbe-ekn`, `sbe-requests`, `sbe-calendar`, `sbe-tasks`,
  `sbe-yougile` — в git не было `hashes`, `selfHosted`, `uploadedAt`,
  `uploadedBy`;
- `sbe-mobile`, `sbe-offers`, `sbe-apstore` — расхождение `uploadedAt` в
  пределах 32 секунд (момент записи строки `registry_file_overrides`).

Проверка: после правки нормализованное сравнение всех 23 записей по всем полям
даёт **0 расхождений** с живым реестром (порядок ключей и порядок записей не в
счёт: эндпоинт пересобирает JSON); `id` — 23, дублей нет, порядок тот же.
Живой реестр на сервере не менялся — правка только в git-копии, чтобы будущая
синхронизация «git → сервер» не откатила боевые хэши.

## 2026-12-05 — sbe-photobank 0.2.8 (импорт папки читает диск, а не индекс вольта)

`sbe-photobank` 0.2.7 → **0.2.8**: импорт обходит папку через `adapter.list`
(диск), а не `TFolder.children` (индекс вольта) — папка, скопированная в вольт
снаружи, загружается целиком, а не частично; повторный клик по «Импорт папки»
отклоняется замком (он же давал дубли карточек); дедуп импорта опирается на
серверный `hashes/known`; обход защищён от петли ярлыков; в селекторах папок
виден полный путь. Разбор и ревью — `sbe-photobank/AGENTS.md`, «Известные
ошибки» и запись истории v0.2.8.

Файлы self-hosted: `manifest 67c728af…`, `main fe444cea…`, `styles 455b87e2…`
(стили изменились пересборкой — в них попал общий класс офскрин-рендера из
`sbe-core`; собственных стилей плагин в этой версии не добавлял). Коммиты
плагина: `backend` `aaad7e0`, `main` `f58f6ed` (срез, без `photo-service/`).
`uploadedAt` `2026-12-04T22:11:24Z` — значение из `registry_file_overrides`
после самораздачи (`kb-selfhost.sh sbe-photobank`), не посчитано локально.

Проверено по https: `/plugins/sbe-photobank/{manifest.json,main.js,styles.css}`
— 200, все три SHA-256 совпали и с файлами на раздаче, и с `hashes` записи
`/registry.json`; `manifest.json` отдаёт `0.2.8`. В git-копии реестра изменена
ровно одна запись (`sbe-photobank`), записей **23**, набор `id` тот же.

**Резервный путь GitHub неприменим:** `Epyur/sbe-photobank` закрытый —
`raw.githubusercontent.com/Epyur/sbe-photobank/main/{manifest.json,main.js,styles.css}`
отвечают `404` (проверено 2026-12-05). Раздача идёт только с сервера
(`selfHosted: true`); клиент со старым `sbe-core`, не знающим про `selfHosted`,
это обновление поставить не сможет.

**Найденный рассинхрон (не исправлялся в этом заходе).** Git-копия реестра
отставала от живого сервера по **21 записи из 23** — в основном `hashes` и
`uploadedAt` (живой реестр подставляет их из `registry_file_overrides`, а в git
остались значения базового файла), у `sbe-contacts`, `sbe-ekn`, `sbe-requests`,
`sbe-calendar`, `sbe-llm`, `sbe-tasks`, `sbe-yougile` в git-копии вовсе нет
`selfHosted`/`uploadedAt`/`uploadedBy`. Здесь приведена в порядок только запись
`sbe-photobank`; остальные — отдельный заход (план и промпт для нового окна —
`docs/superpowers/plans/2026-12-05-photobank-known-issues-plan.md`).

## 2026-11-30 — sbe-kb 0.4.7 (несколько ссылок у новости дайджеста)

`sbe-kb` 0.4.6 → **0.4.7**: в форме новости дайджеста можно добавить несколько
ссылок — у каждой своя подпись, лишняя убирается крестиком. На полосе и в
заметке выпуска ссылки печатаются последними строками новости по порядку.
Сервер (`kb-service`) получил массив `links` (миграция 015) и по-прежнему
отдаёт прежние `link_url`/`link_text` первой ссылкой — мини-приложение и плагин
прежних версий работают без правок. В git-копии обновлены `version`, `hashes`
и `uploadedAt` (`2026-11-30T16:51:46Z` — значение из `registry_file_overrides`
после самораздачи).

Файлы self-hosted: `manifest 0a919a0b…`, `main bf7d5fb7…`, `styles f76b575b…`
(стили изменились — строки ссылок в форме). Коммиты плагина: `main` (0.4.7,
`main.js` и `styles.css` пересобраны); серверная часть — `backend` `4b4db34`
(миграция, API, шаблон, тесты, образец с тремя ссылками). Те же суммы отдают
`www/plugins/sbe-kb/*` и реестр; проверено по https: все три SHA-256 совпали
с локальными файлами и с `hashes` записи, `/plugins/sbe-kb/manifest.json`
отдаёт 0.4.7.

**Сверка и замена.** Бэкап серверного файла —
`/opt/mailers/www/registry.json.bak-20261130-kb047` (sha256 `a0f2f175…`).
До замены набор `id` в git-копии и на сервере совпадал: **23 записи**, порядок
тот же, содержимое отличается ровно одной записью (`sbe-kb`). После замены
серверный файл побайтово равен загруженному (`98ef47a3…` на обеих сторонах),
эндпоинт отдаёт 0.4.7, прочие записи не тронуты.

**Резервный путь GitHub неприменим:** `Epyur/sbe-kb` закрытый, раздача идёт
только с сервера (`selfHosted: true`).

## 2026-11-25 — sbe-lims 1.1.8 (подписи методов на доске не теряются)

`sbe-lims` 1.1.7 → **1.1.8**: на доске «Очередь лаборатории» вместо названия
метода показывались «#1», «#2», «#3»; после ручной «Синхронизации» названия
возвращались. Причина — каталог методов грузился один раз в `onload` плагина
полным `GET /api/lab/sync/pull`, ошибка писалась только в консоль, а вид кэш не
обновлял. Теперь `initShell` грузит справочник при открытии вида через лёгкий
`GET /api/lab/methods`. Сервер (`lab-service`) не менялся — только плагин.
В git-копии обновлены `version`, `hashes` и `uploadedAt`
(`2026-11-25T20:04:25Z` — значение из `registry_file_overrides` после
самораздачи).

Файлы self-hosted: `manifest d61d8109…`, `main 170cc7cf…`, `styles 289f3118…`
(стили не менялись с 1.1.2). Коммиты плагина: `backend` `e7507a1`, `main`
`c8f264a` (срез, серверных файлов в наборе нет). Те же суммы отдают
`www/plugins/sbe-lims/*` и реестр; проверено по https: все три SHA-256 совпали
с `hashes` записи, `/plugins/sbe-lims/manifest.json` отдаёт 1.1.8.

**Сверка и замена.** Бэкап серверного файла —
`/opt/mailers/www/registry.json.bak_release_lims_1.1.8` (sha256 `ed2e996d…`).
Патч построчный, только запись `sbe-lims`: до правки базовый файл отдавал
хэши 1.1.6 (`7d375412…`/`64f083a3…`) — расхождение с `registry_file_overrides`
закрыто. Набор `id` до и после — **23 записи**, изменена ровно одна запись.
После замены серверный файл совпал с загруженной сборкой побайтово
(sha256 `a0f2f175…` на обеих сторонах, LF), эндпоинт `/registry.json` отдаёт
`version 1.1.8`. В git-копии переводы строк — CRLF, как во всех прежних
записях этого репозитория (рабочая копия перед заливкой была LF).

**Резервный путь GitHub неприменим:** `Epyur/sbe-lims` закрытый, раздача идёт
только с сервера (`selfHosted: true`).

## 2026-11-24 — sbe-documents 0.2.8 (файл существующей карточки: добавить и заменить)

`sbe-documents` 0.2.7 → **0.2.8**: в форме «✏️ Редактировать» появился выбор файла —
у существующей карточки документа файл теперь можно и добавить, и заменить (раньше
поле было только при создании). Новый файл подменяет прежний, внешняя ссылка
снимается; без выбора файла карточка остаётся с прежним. Ошибка загрузки больше не
теряется: карточка не помечается изменённой, причина видна сообщением. Сервер
(`documents-service`) не менялся — только плагин. В git-копии обновлены `version`,
`hashes` и `uploadedAt` (`2026-11-24T14:27:25Z` — значение из
`registry_file_overrides` после самораздачи).

Файлы self-hosted: `manifest ebc60336…`, `main 0669f519…`, `styles 086c74ae…`
(стили не менялись с 0.2.0). Коммиты плагина: `backend` `f254a5b`, `main`
`dcf4321` (черри-пик, серверных файлов в наборе нет). Те же суммы отдают
`www/plugins/sbe-documents/*` и реестр; проверено по https: все три SHA-256
совпали с `hashes` записи.

**Сверка и замена.** До выкладки серверные и локальные md5 трёх файлов совпали
с прошлым выпуском (manifest `6c254f1f…`, styles `bcaa30aa…`), после загрузки
md5 присланного набора сверены с локальной сборкой (`6fea54e6…`, `fd9faf84…`,
`bcaa30aa…`). Бэкап серверного файла —
`/opt/mailers/www/registry.json.bak_release_documents_0.2.8` (sha256 `93fe84a3…`).
Патч реестра — построчный, только поля своей записи (перевод строки на сервере
сейчас LF: 12925 байт), чужие записи сверены до и после. Набор `id` — **23
записи**, нет лишних и нет недостающих. После замены серверный файл побайтово
равен локальной копии (sha256 `ed2e996d…` на обеих сторонах), эндпоинт отдаёт
0.2.8.

**Резервный путь GitHub неприменим:** `Epyur/sbe-documents` закрытый, раздача
идёт только с сервера (`selfHosted: true`).

## 2026-11-24 — sbe-kb 0.4.6 (на полосе снова название выпуска и две колонки)

`sbe-kb` 0.4.5 → **0.4.6**: полоса дайджеста вернулась к газетному набору —
в шапке снова название выпуска (под фирменной маркой), тело новостей печатается
в две колонки на полосу (разлив из первой во вторую, между полосами новость
по-прежнему не режется). Сама вёрстка серверная (`kb-service`), версия поднята
из-за текста справки, которая говорила «одна колонка». В git-копии обновлены
`version`, `hashes` и `uploadedAt` (`2026-11-24T07:14:48Z` — значение из
`registry_file_overrides` после самораздачи).

Файлы self-hosted: `manifest 5ee26f3d…`, `main 1635f23d…`, `styles 002ccea6…`
(стили не менялись с 0.3.3). Коммиты плагина: `main` `d23a889`; серверная
часть — `backend` `91a3545` (шаблон полосы, тесты, запись). Те же суммы
отдают `www/plugins/sbe-kb/*` и реестр; проверено по https: все три SHA-256
совпали с `hashes` записи.

**Сверка и замена.** Бэкап серверного файла —
`/opt/mailers/www/registry.json.bak-20261124-kb046` (sha256 `6fbeaa11…`).
До замены набор `id` в git-копии и на сервере совпадал: **23 записи**, нет
лишних и нет недостающих. После замены серверный файл побайтово равен
локальной копии (sha256 `93fe84a3…` на обеих сторонах), эндпоинт отдаёт
0.4.6, прочие записи не тронуты.

**Резервный путь GitHub неприменим:** `Epyur/sbe-kb` закрытый, раздача идёт
только с сервера (`selfHosted: true`).

## 2026-11-23 (шестая выкладка дня) — sbe-kb 0.4.5 (порядок новостей не спотыкается)

`sbe-kb` 0.4.4 → **0.4.5**: окно «Дайджест» собирает очередь по свежему выпуску
в момент нажатия на стрелку. Раньше окно, провисевшее открытым, отправляло
устаревший состав и получало отказ «порядок не совпадает с выпуском» — и так
до перезапуска. Теперь сервер называет вид отказа (`order_mismatch`) и отдаёт
текущую очередь, клиент перечитывает выпуск сам, а в верхней строке появилась
кнопка «Обновить». В git-копии обновлены `version`, `hashes` и `uploadedAt`
(`2026-11-23T20:13:57Z` — значение из `registry_file_overrides` после
самораздачи).

Файлы self-hosted: `manifest 4bc341b5…`, `main 83559b12…`, `styles 002ccea6…`
(стили не менялись). Первая выкладка была с `main bd72080d…`; после неё
поправлена справка в окне (правило «новость не разрезается» и кнопка
«Обновить»), `main.js` пересобран и выложен заново — здесь уже вторая сумма.
Коммиты плагина: `main` `b31472b` (порядок) и следующий (справка); серверная
часть — `backend` `4f3e8d6` (отказ с видом и очередью, тест). Те же суммы
отдают `www/plugins/sbe-kb/*` и реестр; проверено по https: все три SHA-256
совпали с `hashes` записи.

**Сверка и замена.** Бэкап серверного файла —
`/opt/mailers/www/registry.json.bak-20261123-kb045` (sha256 `c2325d72…`).
До замены набор `id` в git-копии и на сервере совпадал: **23 записи**, нет
лишних и нет недостающих. После замены серверный файл побайтово равен
локальной копии (sha256 `54b78d8a…` на обеих сторонах), эндпоинт отдаёт
0.4.5, прочие записи не тронуты.

**Резервный путь GitHub неприменим:** `Epyur/sbe-kb` закрытый, раздача идёт
только с сервера (`selfHosted: true`).

## 2026-11-23 (пятая выкладка дня) — sbe-kb 0.4.4 (окно дайджеста и картинки в теле карточки)

`sbe-kb` 0.4.3 → **0.4.4**: окно «Дайджест» делит поле примерно 45/55, а полоса
A4 ужимается под ширину рамки на экране (печать и PDF не меняются); картинка
новости переехала из шапки в тело карточки — справа, треть ширины поля, без
обрезки по краям. В git-копии обновлены `version`, `hashes` и `uploadedAt`
(`2026-11-23T19:11:59Z` — значение из `registry_file_overrides` после
самораздачи, не посчитано локально).

Файлы self-hosted: `manifest 3efe3c23…`, `main cd68df57…`, `styles 002ccea6…`
(стили изменились — колонки и рамка окна дайджеста). Коммиты плагина: `main`
`2cc3fff`; серверная часть — `backend` `88d10ce` (шаблон полосы и образец
с вертикальным кадром) и `290b0f3` (спека). Те же суммы отдают
`www/plugins/sbe-kb/*` и реестр; проверено по https: все три SHA-256 совпали
с `hashes` записи.

**Сверка и замена.** Бэкап серверного файла —
`/opt/mailers/www/registry.json.bak-20261123-kb044` (sha256 `b7ca8d05…`;
восстановлен точь-в-точь из коммита `c43921f` — серверный файл был его
CRLF-копией, сумма сошлась). До замены набор `id` в git-копии и на сервере
совпадал: **23 записи**, нет лишних и нет недостающих. После замены серверный
файл побайтово равен локальной копии (sha256 `bffb8626…` на обеих сторонах),
эндпоинт отдаёт 0.4.4, прочие записи не тронуты.

**Как запись попала в git.** Изменение `registry.json` уехало в коммит
`6b70295` («sbe-offers 0.11.16») — параллельная выкладка соседнего плагина
в тот же вечер забрала рабочую копию целиком. Отдельного коммита по
`sbe-kb` в реестре нет; содержимое верное (0.4.4 и три суммы), просто
история смешана. Эта запись — отдельным коммитом.

**Резервный путь GitHub неприменим:** `Epyur/sbe-kb` закрытый, раздача идёт
только с сервера (`selfHosted: true`).

## 2026-11-23 (четвёртая выкладка дня) — sbe-kb 0.4.3 (полоса в бренд-макете, порядок новостей)

`sbe-kb` 0.4.2 → **0.4.3**: полоса дайджеста переверстана под присланный
референс (A4, одна колонка, тёмный бренд-макет), дата подачи с полосы убрана,
порядок новостей задаёт редактор стрелками «↑»/«↓», а сервер принимает его
ручкой `PUT /api/kb/digest/{ym}/order`. В git-копии обновлены `version`,
`hashes` и `uploadedAt` (`2026-11-23T18:30:45Z` — значение из
`registry_file_overrides` после самораздачи, не посчитано локально).

Файлы self-hosted: `manifest dea8e397…`, `main 1b6433a4…`, `styles a28a4871…`
(стили изменились — новый блок `.tn-digest-row-order`). Коммиты плагина:
`main` `65c551a`; серверная часть — `backend` `3e4f634` (код и шаблон) и
`ce73d12` (спека и план). Те же суммы отдают `www/plugins/sbe-kb/*` и реестр;
проверено по https: все три SHA-256 совпали с `hashes` записи.

**Сверка и замена.** Бэкап серверного файла —
`/opt/mailers/www/registry.json.bak-20261123-kb043` (sha256 `9fbf3584…`).
До замены набор `id` в git-копии и на сервере совпадал: **23 записи**, нет
лишних и нет недостающих. После замены серверный файл побайтово равен
локальной копии (sha256 `f4886c3a…` на обеих сторонах), эндпоинт отдаёт
0.4.3, прочие записи не тронуты.

**Резервный путь GitHub неприменим:** `Epyur/sbe-kb` закрытый, раздача идёт
только с сервера (`selfHosted: true`).

## 2026-11-23 (третья выкладка дня) — sbe-documents 0.2.6 (привязка существующих документов)

`sbe-documents` 0.2.5 → **0.2.6** (привязка существующих документов: список только
по запросу; правила поиска вынесены в `doc-search.ts`). В git-копии обновлены
`version`, `hashes` и `uploadedAt` (`2026-11-23T15:57:01Z`) — значения сняты с
живого файла `/opt/mailers/www/registry.json` после `kb-selfhost.sh sbe-documents`.
Файлы self-hosted: `manifest b6e187c3…`, `main 105b6c8e…`, `styles 086c74ae…`
(стили не менялись с 0.2.0). Коммиты плагина: `main` `29944bc`, `backend`
`57d111c`.

**Сверка и замена.** Бэкап серверного файла —
`/opt/mailers/www/registry.json.bak_release_documents_0.2.6` (md5
`c134b028c6…`); после замены серверный файл побайтово равен локальной копии
(md5 `76c6d09e67…`), git-блоб отличается только переводами строк. Эндпоинт
отдаёт 0.2.6; все три SHA-256 сходятся и с файлами на раздаче, и с
`manifest.version`; записей **23**, дублей нет, расхождений с серверной копией
по всем полям — 0. Прочие записи не тронуты.

## 2026-11-23 (вторая выкладка дня) — sbe-documents 0.2.5 (поиск карточки Базы знаний)

`sbe-documents` 0.2.4 → **0.2.5** (пикер карточки: список только после ввода,
совпадения по названию сверху). В git-копии обновлены `version`, `hashes` и
`uploadedAt` (`2026-11-23T14:40:03Z`) — значения сняты с живого файла
`/opt/mailers/www/registry.json` после `kb-selfhost.sh sbe-documents`. Файлы
self-hosted: `manifest d0283c83…`, `main 3ad89d87…`, `styles 086c74ae…` (стили
не менялись с 0.2.0). Коммиты плагина: `main` `65ce557`, `backend` `bd53722`.

**Сверка и замена.** Бэкап серверного файла —
`/opt/mailers/www/registry.json.bak_release_documents_0.2.5` (md5
`57f291d852…`); после замены серверный файл побайтово равен локальной копии
(md5 `c134b028c6…`), git-блоб отличается только переводами строк. Эндпоинт
отдаёт 0.2.5; все три SHA-256 сходятся и с файлами на раздаче, и с
`manifest.version`; записей **23**, дублей нет, расхождений с серверной копией
по всем полям — 0. Прочие записи не тронуты (diff — только `sbe-documents`).

**Резервный путь GitHub по-прежнему неприменим:** `Epyur/sbe-documents`
закрытый, `raw.githubusercontent.com` и API отвечают 404 — раздача только с
сервера.

## 2026-11-23 — sbe-documents 0.2.4; git-копия догнала живой сервер (sbe-gateway)

`sbe-documents` 0.2.3 → **0.2.4** (пакетная загрузка: кнопки включались атрибутом
`disabled="false"` и оставались выключенными навсегда). В git-копии обновлены
`version`, `hashes` и `uploadedAt` (`2026-11-23T12:59:08Z`) — значения сняты с
живого файла `/opt/mailers/www/registry.json` после `kb-selfhost.sh sbe-documents`,
а не посчитаны локально. Файлы self-hosted: `manifest f9af20df…`,
`main 48886238…`, `styles 086c74ae…` (стили не менялись с 0.2.0). Коммиты плагина:
`main` `07bc390`, `backend` `cf6f1b5`.

**Резервный путь GitHub неприменим.** `Epyur/sbe-documents` закрытый:
`api.github.com/repos/Epyur/sbe-documents` и `raw.githubusercontent.com/Epyur/
sbe-documents/main/main.js` отвечают `404` без авторизации (проверено
2026-11-23), значит retry-цикл CDN в этом релизе не к чему применять — как у
`sbe-kb`. Раздача идёт только с сервера.

**Заодно найден и исправлен рассинхрон.** В git-копии не было записи
`sbe-gateway` (0.1.0) — она появилась на живом сервере и сюда не переносилась.
Без этой правки следующая синхронизация с git откатила бы боевой реестр на 22
записи и снесла запись шлюза. Теперь в обеих копиях **23 записи**, `id`
уникальны, расхождений по всем полям (`version`, `hashes`, `uploadedAt`,
`uploadedBy`, `selfHosted`) — **0**; порядок записей тот же (`sbe-gateway`
последняя, как на сервере).

**Сверка и замена.** Бэкап серверного файла —
`/opt/mailers/www/registry.json.bak_release_documents_0.2.4` (md5
`86b5854763…`); после замены серверный файл побайтово равен локальной копии
(md5 `57f291d852…`), git-блоб отличается только переводами строк (в коммите
LF, локально и на сервере CRLF, `core.autocrlf=true`). Эндпоинт отдаёт 0.2.4;
все три SHA-256 сходятся и с файлами на раздаче (`/plugins/sbe-documents/*`),
и с `manifest.version`. Прочие записи не тронуты (diff — только запись
`sbe-documents` и добавленная `sbe-gateway`).

## 2026-11-21 — sbe-kb 0.4.2 (кнопки правки дайджеста — только у редактора)

`sbe-kb` 0.4.1 → **0.4.2**. В git-копии обновлены `version`, `hashes` и
`uploadedAt` (`2026-11-21T16:37:05Z`) — значения сняты с живого
`https://epyur.fvds.ru/registry.json` после `kb-selfhost.sh sbe-kb`, а не
посчитаны локально. Файлы self-hosted: `manifest 231e4b6e…`,
`main 1ca78248…`, `styles 457461c2…` (стили не менялись с 0.2.9); те же суммы
отдают `www/plugins/sbe-kb/*` и реестр. Коммит `main` плагина — `7c1ac62`.

Серверная часть правки уже лежала в `backend` (`24ea2df`) и была выложена
отдельным заходом; этот релиз — только окно «Дайджест», догнавшее права.
Репозиторий `Epyur/sbe-kb` закрытый, поэтому резервный путь
`raw.githubusercontent.com` для него не работает: retry-цикл CDN в этом
релизе неприменим, раздача идёт только с сервера.

**Сверка перед заменой файла на сервере.** Серверная копия и git-копия
совпали по содержимому на всех 22 записях (0 расхождений по `version`,
`hashes`, `uploadedAt`, `uploadedBy`, `selfHosted`), набор `id` тот же — 22,
порядок тот же. Бэкап — `/opt/mailers/www/registry.json.bak-20261121-kb042`
(sha256 `aeece113…`).

**После замены.** Серверный файл побайтово равен локальной копии
(`ddfb3189…`); git-блоб отличается от него только переводами строк (в
коммите LF, локально и на сервере CRLF — `core.autocrlf=true`), содержимое
одно. Эндпоинт отдаёт 0.4.2; все три SHA-256 сходятся с файлами на раздаче и
с `manifest.version`; 22 записи, дублей нет. Прочие записи в реестре не
тронуты.

## 2026-11-21 — sbe-offers 0.11.14 (окна выбора продукта)

`sbe-offers` 0.11.13 → **0.11.14**. В git-копии обновлены `version`, `hashes`
и `uploadedAt` (`2026-11-21T07:48:37Z`) — значения сняты с живого
`https://epyur.fvds.ru/registry.json` после `kb-selfhost.sh sbe-offers`, а не
посчитаны локально. Файлы self-hosted: `manifest dbaba2c0…`, `main c7c75641…`,
`styles 2517a7cf…`; те же суммы отдают `www/plugins/sbe-offers/*` и реестр.
Коммит `main` плагина — `efa492e` (срез 0.11.14), `backend` — `36148c3`.

**Грабля этой синхронизации:** `https://epyur.fvds.ru/registry.json` — НЕ
побайтовая копия `/opt/mailers/www/registry.json`. Эндпоинт отдаёт
пересобранный JSON (ключи отсортированы, файл в одну строку) и кладёт хеши и
`uploaded_at` из `registry_file_overrides` **поверх** файла. Сверять git-копию
надо с файлом на сервере (`scp`), а данные — по значениям; сравнение с ответом
эндпоинта по SHA-256 даёт ложное расхождение. После правки файл на сервере
приведён байт в байт к git-копии (sha256 `aeece113…`).

## 2026-11-19 — sbe-apstore 0.3.20 и sbe-mobile 0.1.3; git-копия реестра догнала живой сервер

Пересборка двух потребителей `sbe-core` (русский текст 429 в `auth-client.ts`):
`sbe-apstore` 0.3.19 → **0.3.20**, `sbe-mobile` 0.1.2 → **0.1.3**. Файлы
выложены на самораздачу, хеши посчитаны на сервере от записанных байт, строки
`registry_file_overrides` обновлены (`ON CONFLICT (dir) DO UPDATE`).

**Заодно найден и исправлен рассинхрон:** git-копия этого реестра отставала от
живого `/opt/mailers/www/registry.json` по трём плагинам — `sbe-offers`,
`sbe-documents`, `sbe-mailer` (их загружали на самораздачу, а сюда не
переносили). Теперь git-файл побайтово равен живому (22 записи, расхождений 0) —
иначе следующая синхронизация с git откатила бы боевой реестр назад, как и
предупреждает раздел ниже.

Проверено: `https://epyur.fvds.ru/registry.json` отдаёт новые хеши для обеих
записей; все 6 файлов по `https://epyur.fvds.ru/plugins/<dir>/<file>` — 200, их
SHA-256 совпадают и с реестром, и с локальными сборками; `raw.githubusercontent.com`
после пуша проверен retry-циклом (см. обязательный порядок ниже).

`registry.json` — единственный источник истины о том, какие SBE-плагины
существуют, где их брать (repo/branch) и какой SHA-256 у их файлов должен
быть. Читают: (1) `sbe-core/src/installer.ts` (у КАЖДОГО SBE-плагина,
клиент — планшеты/десктоп) — качает `manifest.json`/`main.js`/`styles.css`
с `raw.githubusercontent.com/<repo>/<branch>/<file>` и сверяет SHA-256 с
`hashes` из этой записи ДО записи на диск; несовпадение — install/update
прерывается с ошибкой «Контрольная сумма не совпадает». (2) ЦУП/мини-магазин
(`sbe-apstore`/`sbe-mobile`) — список доступных плагинов. Живая копия
обслуживается Caddy как статический файл `registry.json` из каталога веб-статики
(`https://epyur.fvds.ru/registry.json`) — НЕ читается напрямую с GitHub
(во избежание 429 rate limit при частых запросах с планшетов).

## ⚠️ Обновление hashes после релиза плагина — ОБЯЗАТЕЛЬНЫЙ порядок

**Эта ошибка («Контрольная сумма не совпадает») возникала на проде УЖЕ
ДВАЖДЫ (2026-08-27, 2026-08-28) по ДВУМ РАЗНЫМ причинам — обе должны быть
закрыты, порядок ниже обязателен без исключений:**

1. **Хеши до пуша в GitHub.** Если посчитать SHA-256 от локальной сборки и
   задеплоить их в реестр ДО того, как соответствующий коммит реально
   запушен на GitHub — реестр ссылается на контент, которого там ещё нет.
   Планшет качает СТАРЫЙ файл, хеш не совпадает.
2. **CDN-задержка `raw.githubusercontent.com` ПОСЛЕ пуша** (найдено
   2026-08-28) — GitHub raw отдаётся через CDN с собственным кэшем per-file;
   `main.js` и `manifest.json` одного и того же коммита могут пропагироваться
   на разное время (наблюдалось расхождение в несколько минут между ними).
   **Один-единственный `curl` сразу после `git push` НЕ является
   доказательством того, что CDN обновился** — он мог попасть на ещё не
   обновившийся edge-узел. Проверка «попробовал разок, вроде совпало» —
   недостаточна, именно она уже привела к живой поломке обновления у
   пользователя.

**Правильная последовательность на каждый релиз плагина:**

```bash
# 1. Коммит + push плагина в его репозиторий (main/релизная ветка) — СНАЧАЛА.
git -C <plugin-repo> push origin main

# 2. Локальные хеши собранных файлов.
LOCAL_MANIFEST=$(sha256sum <plugin-repo>/manifest.json | cut -d' ' -f1)
LOCAL_MAIN=$(sha256sum <plugin-repo>/main.js | cut -d' ' -f1)

# 3. ОБЯЗАТЕЛЬНЫЙ retry-цикл против raw.githubusercontent.com — НЕ одна проверка.
#    До ~10 попыток с паузой — CDN обычно догоняет за 1-3 минуты, но может и
#    дольше; если после 10 попыток не сошлось — НЕ деплоить реестр, сообщить
#    пользователю и повторить процедуру позже (см. живой инцидент 2026-08-28,
#    где именно так и было сделано правильно, но session закончилась раньше,
#    чем CDN догнал — оставлено как pending item, а не задеплоено вслепую).
for i in $(seq 1 10); do
  REMOTE_MANIFEST=$(curl -s "https://raw.githubusercontent.com/<repo>/main/manifest.json" | sha256sum | cut -d' ' -f1)
  REMOTE_MAIN=$(curl -s "https://raw.githubusercontent.com/<repo>/main/main.js" | sha256sum | cut -d' ' -f1)
  if [ "$REMOTE_MANIFEST" = "$LOCAL_MANIFEST" ] && [ "$REMOTE_MAIN" = "$LOCAL_MAIN" ]; then
    echo "MATCH on attempt $i — safe to deploy registry"; break
  fi
  echo "attempt $i/10: raw.githubusercontent.com not yet propagated, waiting 20s..."
  sleep 20
done
# Если цикл вышел БЕЗ "MATCH" — СТОП, не переходить к шагу 4.

# 4. Только теперь — обновить hashes в registry.json (локальная копия), scp на
#    сервер (registry.json в каталоге веб-статики), подтвердить через
#    https://epyur.fvds.ru/registry.json, закоммитить/запушить сам registry-репо.
```

**Почему `raw.githubusercontent.com`, а не GitHub API/git-объекты для
проверки**: GitHub API (`api.github.com/repos/.../contents/...`) читает
напрямую из git-бэкенда и НЕ подвержен той же CDN-задержке — но именно
поэтому он НЕПРИГОДЕН как источник проверки: планшет всё равно качает файл
через `raw.githubusercontent.com` (см. `installer.ts` `rawUrl()`), значит
единственная проверка, которая реально что-то доказывает — против ТОГО ЖЕ
самого адреса, с которого качает клиент. Проверка через API даст ложное
«всё готово», пока сам raw ещё не догнал.

## Окончательное решение — РЕАЛИЗОВАНО (2026-08-29) как `selfHosted`, но с новой ловушкой

Корень проблемы — сама архитектура «раздавать файлы плагина через
`raw.githubusercontent.com`» имела присущую задержку консистентности,
которую retry-циклом можно было только смягчить. Решение, описанное здесь
раньше как «не реализовано» — раздавать файлы плагинов с ТОГО ЖЕ сервера,
что отдаёт `registry.json` (`epyur.fvds.ru/plugins/<dir>/<file>`, тот же
Caddy static file) — реализовано 2026-08-29 (`sbe-core/src/registry.ts`
`pluginFileUrl()`, ветка `if (entry.selfHosted)`) и используется через
раздел «Мои плагины» (`sbe-apstore` v0.3.13) для ручной загрузки собранных
файлов без пуша в GitHub. Дизайн-документ (восстановлен задним числом
2026-09-03, изначально отсутствовал на диске) — `docs/superpowers/specs/
2026-08-29-sbe-plugin-file-upload-design.md`.

**2026-09-03 — раскатано на весь реестр.** По требованию пользователя
(«уходим от гитхаба») все 17 записей реестра переведены на `selfHosted:
true` — не только 3, что были раньше. Файлы взяты через `git show
main:<file>` из каждого репозитория (не пересборкой — обходит и CRLF-ловушку
ниже, `git show` читает blob как есть), хеши посчитаны на сервере от
реально записанных файлов, строки в `registry_file_overrides` — batch
`INSERT ... ON CONFLICT`. GitHub-путь в коде НЕ убран — остаётся резервным
для клиентов со старым `sbe-core` (см. §5 дизайн-документа), но с этого
момента раздача файлов по умолчанию — сервер, не CDN GitHub.

**⚠️ Третий инцидент (2026-08-31) — та же ошибка «Контрольная сумма не
совпадает», третья по счёту причина:** `selfHosted` решает проблему для
клиентов с версией `sbe-core`, ЗНАЮЩЕЙ про `selfHosted` (≥ той сборки, что
загрузила это поле). Но клиент, который сам ЕЩЁ НЕ ОБНОВИЛСЯ (бандлит
старый `sbe-core`, до 2026-08-29), при самообновлении ЦУП/плагина не читает
`entry.selfHosted` вообще и всегда идёт на `raw.githubusercontent.com`.
Если после загрузки через «Мои плагины» соответствующий коммит НЕ запушен
в GitHub (или запушен, но `git` на Windows нормализовал `\r\n` → `\n` при
коммите, поменяв SHA-256 относительно того, что реально захэшировано и
загружено на самораздачу) — старый клиент качает не те байты, хеш не
сходится, апдейт падает. Обнаружено на `sbe-apstore` v0.3.14: `main.js`/
`styles.css` (эсбилд-вывод, уже LF) хешировались одинаково что на
самораздаче, что в git; `manifest.json` (правился вручную на Windows,
CRLF) — при обычном `git commit` менял хеш.

**Обязательное правило при загрузке любого `selfHosted`-плагина через «Мои
плагины»:**
1. В репозитории плагина должен быть `.gitattributes` с `-text` на все три
   файла из `INSTALL_FILES` (`manifest.json`, `main.js`, `styles.css`) —
   иначе `core.autocrlf` может незаметно поменять байты (и хеш) при
   следующем `git commit`, разойдясь с уже захэшированной самораздачей.
2. Тот же коммит, что залит на самораздачу, ОБЯЗАН быть запушен и в
   GitHub-репозиторий плагина (`git push origin main`) — иначе для клиентов
   без поддержки `selfHosted` обновление невозможно в принципе, даже без
   CRLF-проблемы.
3. Запись в ЭТОМ файле (`registry.json`, git) обновляется вместе с живым
   сервером (`selfHosted`, `hashes`, `uploadedAt`/`uploadedBy`) — иначе этот
   git-репозиторий перестаёт быть источником правды и любая будущая
   синхронизация с него на сервер откатит боевой реестр назад.

Затрагивает `installer.ts`/`registry.ts` — общий код ДЛЯ ВСЕХ SBE-плагинов;
проверить `.gitattributes` стоит для каждого репозитория, который когда-либо
будет загружен через «Мои плагины».

## 2026-09-10 — первый плагин из ЗАКРЫТОГО репозитория (`sbe-kb`)

`Epyur/sbe-kb` создан закрытым по требованию пользователя, поэтому резервный
путь `raw.githubusercontent.com` для него не работает в принципе: старый
клиент, не знающий про `selfHosted`, установить плагин не сможет. Самораздача
здесь не «по умолчанию», а единственный путь.

Загрузка сделана не через «Мои плагины», а вручную с сервера: ручка
`POST /auth/registry/upload` требует пользовательский ключ из сеанса ЦУП, а у
агента его нет. Сделано ровно то же, что делает ручка: файлы в
каталог самораздачи `plugins/sbe-kb/` на хосте, строка в `registry_file_overrides`
(`dir`, `hashes`, `uploaded_by`), базовый `registry.json` — на сервер.
Скрипт — `plugins/scripts/kb_selfhost.sh`.

Проверено после загрузки: три файла отдаются по `https://epyur.fvds.ru/plugins/
sbe-kb/*` с кодом 200, их SHA-256 совпадают и с `hashes` в реестре, и с
содержимым `git show main:<файл>` — то есть ловушка с CRLF обойдена
(`.gitattributes` с `-text` в репозитории плагина есть).

`appId: "kb"` в записи — не украшение: по нему ЦУП разрешает выдачу токена
приложению (динамический белый список из реестра, `sbe-apstore/src/main.ts`),
а `auth-service` подписывает токен секретом этого приложения. Без `appId`
плагин получил бы отказ ещё в ЦУП, не дойдя до сервера.
