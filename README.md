# Postman-коллекции для API Яндекса

В папке девять независимых коллекций, собранных из официальной документации.

| # | API | Документация | Запросов |
|---|-----|--------------|----------|
| 1 | **Яндекс 360 для бизнеса** | <https://yandex.ru/dev/api360/doc/ru/> | 130 |
| 2 | **Яндекс Трекер** | <https://yandex.ru/support/tracker/ru/api-ref/about-api> | 174 |
| 3 | **Яндекс Формы** | <https://yandex.ru/support/forms/ru/api-ref/> | 81 |
| 4 | **Яндекс Телемост** | <https://yandex.ru/dev/telemost/doc/ru/> | 9 |
| 5 | **Яндекс Вики** | <https://yandex.ru/support/wiki/ru/api-ref/> | 47 |
| 6 | **Яндекс Диск (REST)** | <https://yandex.ru/dev/disk/poligon/> | 22 |
| 7 | **Яндекс 360 SCIM** | <https://yandex.ru/support/yandex-360/business/admin/ru/scim-setup> | 15 |
| 8 | **Яндекс Мессенджер (Bot API)** | <https://yandex.ru/dev/messenger/doc/ru/> | 28 |
| 9 | **Яндекс Календарь (CalDAV)** | <https://yandex.ru/support/yandex-360/customers/calendar/web/ru/sync/sync-desktop> | 15 |

## Файлы

| Файл | Что это |
|------|---------|
| `yandex_360_api.postman_collection.json` | Коллекция запросов Яндекс 360 (130 запросов, 28 папок) |
| `yandex_360_api.postman_environment.json` | Окружение Яндекс 360 (21 переменная) |
| `yandex_tracker_api.postman_collection.json` | Коллекция запросов Яндекс Трекера (174 запроса, 30 папок) |
| `yandex_tracker_api.postman_environment.json` | Окружение Яндекс Трекера (42 переменные) |
| `yandex_forms_api.postman_collection.json` | Коллекция запросов Яндекс Форм (81 запрос, 14 папок) |
| `yandex_forms_api.postman_environment.json` | Окружение Яндекс Форм (13 переменных) |
| `yandex_telemost_api.postman_collection.json` | Коллекция запросов Яндекс Телемоста (9 запросов, 3 папки) |
| `yandex_telemost_api.postman_environment.json` | Окружение Яндекс Телемоста (4 переменные) |
| `yandex_wiki_api.postman_collection.json` | Коллекция запросов Яндекс Вики (47 запросов, 10 папок) |
| `yandex_wiki_api.postman_environment.json` | Окружение Яндекс Вики (11 переменных) |
| `yandex_disk_api.postman_collection.json` | Коллекция запросов Яндекс Диска (22 запроса, 5 папок) |
| `yandex_disk_api.postman_environment.json` | Окружение Яндекс Диска (3 переменные) |
| `yandex_scim_api.postman_collection.json` | Коллекция запросов Яндекс 360 SCIM (15 запросов, 3 папки) |
| `yandex_scim_api.postman_environment.json` | Окружение Яндекс 360 SCIM (5 переменных) |
| `yandex_messenger_api.postman_collection.json` | Коллекция запросов Яндекс Мессенджера (28 запросов, 7 папок) |
| `yandex_messenger_api.postman_environment.json` | Окружение Яндекс Мессенджера (2 переменные) |
| `yandex_caldav.postman_collection.json` | Коллекция запросов Яндекс Календаря CalDAV (15 запросов, 4 папки) |
| `yandex_caldav.postman_environment.json` | Окружение Яндекс Календаря CalDAV (6 переменных) |
| `_raw/` | Исходная документация (`llms-full.txt`, OpenAPI-спека и др.), из которой всё сгенерировано |

> Файлы `Yandex360_cloud-api.*` — более ранняя частичная заготовка, к этим коллекциям не относятся.

## Как импортировать (для каждой коллекции)

1. Postman → **Import** → перетащите пару файлов `*_collection.json` и `*_environment.json`.
2. Справа вверху выберите соответствующее окружение.
3. Откройте окружение и заполните значения (см. ниже), затем запускайте запросы.

## Общие принципы (одинаковы в обеих коллекциях)

- **Авторизация** настроена на уровне коллекции (**Authorization → API Key**), заголовок
  `Authorization: OAuth {{oauthToken}}` добавляется автоматически ко всем запросам.
- **Query-параметры**: включены все поддерживаемые; **необязательные по умолчанию отключены**
  (снят флажок), обязательные включены.
- **Path-параметры** подставляются переменными окружения (`{{orgId}}`, `{{issueId}}`, …).
- **Тело запроса** приведено JSON-шаблоном из документации; какие поля обязательны — в описании запроса.
- В поле **Description** каждого запроса продублированы метод, URL и список параметров.

---

## 1. Яндекс 360 для бизнеса

- Два хоста (оба поддерживаются):
  - `{{cloudBaseUrl}}` = `https://cloud-api.yandex.net` — актуальный;
  - `{{baseUrl}}` = `https://api360.yandex.net` — устаревший, но полностью рабочий.
- Коллекция разбита на две группы: **① Актуальный API** (31 запрос) и **② Справочник API** (99 запросов).
- Заполните минимум: `oauthToken`, `orgId`. [Как получить токен](https://yandex.ru/dev/api360/doc/ru/access).

## 2. Яндекс Трекер

- Хост: `{{baseUrl}}` = `https://api.tracker.yandex.net/v3`.
- Кроме токена, Трекер требует заголовок организации — он добавлен в каждый запрос:
  - `X-Org-ID: {{orgId}}` — для организаций **Яндекс 360** (включён по умолчанию);
  - `X-Cloud-Org-ID: {{cloudOrgId}}` — для **Yandex Identity Hub** (добавлен, но отключён — включите при необходимости; тогда токен передавайте как `Bearer <IAM-токен>`).
- 30 папок: задачи и их под-ресурсы (комментарии, чеклисты, связи, файлы, переходы, учёт времени),
  массовые операции, фильтры, поля, сущности (проекты/портфели/цели), очереди, рабочие процессы,
  автодействия, триггеры, компоненты, макросы, доски/колонки/спринты, дашборды, справочники,
  импорт, пользователи, отсутствия.
- Заполните минимум: `oauthToken`, `orgId`. [Доступ к API Трекера](https://yandex.ru/support/tracker/ru/api-ref/access).

## 3. Яндекс Формы

- Хост: `{{baseUrl}}` = `https://api.forms.yandex.net/v1`.
- Авторизация: `Authorization: OAuth {{oauthToken}}` (на уровне коллекции).
- **Обязательный заголовок организации** добавлен в каждый запрос:
  - `X-Org-Id: {{orgId}}` — для организаций **Яндекс 360** (включён по умолчанию);
  - `X-Cloud-Org-Id: {{cloudOrgId}}` — для **Yandex Identity Hub / Yandex Cloud** (добавлен, но отключён — включите при необходимости; токен тогда можно передавать как `Bearer <IAM-токен>`).
- 14 папок: формы, заполнение формы, вопросы, условия показа, ответы, файлы, изображения,
  наборы ключей, группы действий, условия групп действий, действия, интеграции и запуски,
  операции, пользователи.
- Заполните минимум: `oauthToken`, `orgId` и нужные идентификаторы (`surveyId`, `questionId` и т. д.).
  [Доступ к API Форм](https://yandex.ru/support/forms/ru/api-ref/access).

## 4. Яндекс Телемост

- Хост: `{{baseUrl}}` = `https://cloud-api.yandex.net/v1/telemost-api`.
- Авторизация: `Authorization: OAuth {{oauthToken}}` (на уровне коллекции). Токену нужны OAuth-скоупы
  с префиксом `telemost-api:` (указаны в описании каждого запроса).
- Сгенерировано из официальной OpenAPI-спецификации (`_raw/telemost-openapi.yaml`).
- 3 папки: видеовстречи и трансляции, список соорганизаторов, настройки по умолчанию.
- Ограничение: API доступно только пользователям Яндекс 360 для бизнеса с аккаунтами на домене организации.
- Заполните минимум: `oauthToken`, `conferenceId`, `orgId`.
  [Доступ к API Телемоста](https://yandex.ru/dev/telemost/doc/ru/access).

## 5. Яндекс Вики

- Хост: `{{baseUrl}}` = `https://api.wiki.yandex.net/v1`.
- Авторизация: `Authorization: OAuth {{oauthToken}}` (на уровне коллекции).
- **Обязательный заголовок организации** добавлен в каждый запрос:
  - `X-Org-Id: {{orgId}}` — для организаций **Яндекс 360** (включён по умолчанию);
  - `X-Cloud-Org-Id: {{cloudOrgId}}` — для **Yandex Identity Hub** (добавлен, но отключён).
- 10 папок: страницы, файлы страниц, доступы к страницам, ресурсы, комментарии, таблицы (grids),
  сессии загрузки, операции, поиск, пользователи.
- Заполните минимум: `oauthToken`, `orgId` и нужные идентификаторы (`pageId`, `gridId`, `commentId` и т. д.).
  [Доступ к API Вики](https://yandex.ru/support/wiki/ru/api-ref/access).

## 6. Яндекс Диск (REST API)

- Хост: `{{baseUrl}}` = `https://cloud-api.yandex.net/v1/disk`.
- Авторизация: `Authorization: OAuth {{oauthToken}}` (на уровне коллекции). Заголовок организации **не нужен** —
  это пользовательский API (токен привязан к аккаунту пользователя).
- 5 папок: метаданные Диска, файлы и папки (resources), публичные ресурсы, Корзина, операции.
- Особенность: почти все параметры — **query-параметры**; пути к файлам задаются в формате `disk:/...`
  (в Корзине — `trash:/...`). Обязательные (`path`, `from`, `url`, `public_key`) включены, остальные отключены.
- Заполните минимум: `oauthToken` (и `operationId` для проверки статуса операций).

## 7. Яндекс 360 SCIM (провижининг пользователей и групп)

- Хост: `{{baseUrl}}` = `https://{{domainId}}.scim-api.passport.yandex.net/v2`
  (идентификатор домена — **поддомен**, задаётся переменной `domainId`).
- Авторизация: `Authorization: Bearer {{scimToken}}` (тип **Bearer Token** на уровне коллекции — не OAuth!).
- Протокол SCIM 2.0. 3 папки: пользователи (CRUD + PatchOp), группы (CRUD + PatchOp), служебные эндпоинты
  (ServiceProviderConfig, ResourceTypes, Schemas).
- Тела запросов — по стандарту SCIM 2.0 (`urn:ietf:params:scim:...`), включая формат PatchOp.
- Заполните минимум: `domainId`, `scimToken`; для операций с ресурсами — `userId`, `groupId`.
- Токен и идентификатор домена берутся в кабинете организации:
  [Настройка SCIM](https://yandex.ru/support/yandex-360/business/admin/ru/scim-setup).

> Хост и авторизация подтверждены по документации Яндекс 360. Набор методов Users/Groups и служебные
> эндпоинты приведены по стандарту SCIM 2.0 (в справке Яндекса напрямую показаны список пользователей и PATCH).

## 8. Яндекс Мессенджер (Bot API)

- Хост: `{{baseUrl}}` = `https://botapi.messenger.yandex.net/bot/v1`.
- Авторизация: все операции — от лица бота по OAuth-токену: `Authorization: OAuth {{oauthToken}}`
  (на уровне коллекции). Заполните `oauthToken`.
- 7 папок: бот (self), чаты и каналы, пользователи, сообщения, реакции, опросы, обновления.
- Три типа тела запроса:
  - **JSON** (`application/json`) — большинство методов;
  - **multipart/form-data** — отправка файлов/изображений/альбомов (поле файла, напр. `document`,
    нужно выбрать вручную во вкладке **Body → form-data**);
  - **query-параметры** — часть GET-методов.
- Необязательные query-параметры и поля form-data по умолчанию отключены. Тела JSON — примеры из документации.

## 9. Яндекс Календарь (CalDAV)

- Хост: `{{baseUrl}}` = `https://caldav.yandex.ru`. Папка календарей — `/calendars/{{login}}/`.
- Это **не REST, а протокол CalDAV** (RFC 4791 поверх WebDAV/HTTP): методы `PROPFIND`, `REPORT`,
  `MKCALENDAR`, `PROPPATCH`, `PUT`, `DELETE`, `OPTIONS`. Тела — XML (WebDAV/CalDAV) и iCalendar (события).
- Авторизация: **Basic** (на уровне коллекции) — логин `{{login}}` и **пароль приложения** `{{appPassword}}`
  (создаётся в Яндекс ID → «Пароли приложений», тип «Календарь»; при 2FA обязателен).
- 4 папки: обнаружение (principal, список календарей), календари (свойства/создание/переименование/удаление),
  чтение событий (calendar-query, multiget, sync-collection, free-busy), изменение событий (PUT/DELETE .ics).
- Заполните: `login`, `appPassword`, `calendarId` (имя коллекции календаря — берётся из ответа «список календарей»),
  `eventUid` (имя .ics-файла события).
- Заголовки: `Depth` (0/1) для PROPFIND/REPORT; `Content-Type` — `application/xml` для WebDAV и `text/calendar` для событий.

> CalDAV — стандарт; точный набор поддерживаемых REPORT-запросов зависит от реализации Яндекса,
> базовые PROPFIND / calendar-query / PUT / DELETE поддерживаются.
