# Issue tracker: YouGile

Задачи и спеки этого репозитория живут в YouGile, проект **MUL** («Мультиагент»), доска **«Агенты»**. Все операции — через MCP-сервер `yougile` (`mcp__yougile__*`), не через CLI.

Проект: `b6914590-25ec-4046-bfc5-5914b0b05531`, префикс `MUL` (id задач вида `MUL-123`).
Пользователю показывать `taskId` (`MUL-123`), в вызовы инструментов передавать технический UUID.

## Колонки

| Назначение | Колонка (id) |
| --- | --- |
| новые тикеты от `/to-spec`, `/to-tickets` | Бэклог `04558330-eb2f-4bb9-8004-70c8fc9ecc27` |
| в работе | В работе `c7911d96-390b-4d9e-a260-cbdd69debbe9` |
| ревью (`/code-review`) | Ревью `180de5e2-53c2-40ec-a494-aeaf7002f955` |
| тесты | Тестирование `6bd97624-e75d-4300-a5f2-271cc2250a0e` |
| карты `/wayfinder` | Вехи `79bc4afc-226b-4347-a8da-45598622070c` |
| готово | Готово `ebcdeaf6-340a-4473-9fae-f1a6ded8dbc7` |

## Соглашения

- **Создать задачу**: `manage_tasks`, `id: null`, обязательны `title` и `columnId`. Каждый элемент обязан содержать все поля (неиспользуемые — `null`), до 100 за вызов, больший массив отклоняется целиком. `description` — markdown. Цвет — `primary`, если не сказано иное.
- **Прочитать**: `get_task_data` (принимает полную ссылку или короткий id `MUL-123`).
- **Список / фильтры**: `search_tasks`. Все параметры strict, неиспользуемые — `null`. Фильтры: `projectId` (id или префикс), `boardId`, `columnId`, `assignedUserIds`, `stickerId` + `stickerState`, `deadlineFrom/To`, `createdFrom/To`, `complete`, `archived`, `titleContains`; сортировка `sortBy`/`sortOrder`; постранично `cursor` → `nextCursor`. `query_tasks` работает только при открытой вкладке YouGile — предпочитать `search_tasks`.
- **Комментарий**: `send_chat_message`, `chatId` = UUID задачи. `text` — без разметки (markdown/HTML не форматируются), оформление — в `textHtml`. Упоминания: `[!mention:<user-id>!]`.
- **Взять в работу (claim)**: `set_assigned`, `addMode: 'add'`, `users` — id через запятую. По умолчанию Денис Емельянов `b47c0311-7907-4e9f-a7e9-ca1733c35692`.
- **Закрыть**: `manage_tasks` с `complete: true` (при необходимости — перенос в «Готово»).
- **История**: `get_task_history` (по задаче), `get_event_history` (по компании).
- **Дубли перед заводом задачи**: `grep_company_entities` — regex-поиск по всем сущностям компании.
- **Метки и статусы**: стикеры. `list_stickers` (можно по доске), `set_sticker`. `availableStates` бывает `numeric`, `any-text` или список строк.

## Блокировки

Нативного отношения зависимостей среди доступных инструментов нет. Блокировка записывается строкой в начале `description` дочерней задачи:

```
Blocked by: MUL-12, MUL-14
```

Задача разблокирована, когда все перечисленные у неё задачи закрыты (`complete: true`). Фронт — открытые, разблокированные, без исполнителя задачи в колонке «Бэклог», по возрастанию `taskId`.

## Операции wayfinding (для `/wayfinder`)

- **Карта**: одна задача в колонке **Вехи**, `title` = название усилия, в описании секции Destination / Notes / Decisions so far / Not yet specified / Out of scope.
- **Дочерний тикет**: **подзадача** карты (`create_new_subtask`, `get_task_subtasks`, `change_task_subtasks`). Тип хранится стикером `Wayfinder` со состояниями `map` / `research` / `prototype` / `grilling` / `task`.
- **Claim**: `set_assigned` до начала любой работы.
- **Резолюция**: ответ через `send_chat_message` → `manage_tasks` (`complete: true`) → строка-указатель (гист + ссылка) в «Decisions so far» карты.

## When a skill says «publish to the issue tracker»

Создать задачу в колонке «Бэклог» доски «Агенты» через `manage_tasks`; спеку — туда же, с состоянием `ready-for-agent` стикера `Triage`, тикеты — её подзадачами.

## When a skill says «fetch the relevant ticket»

Прочитать через `get_task_data` по `taskId` или UUID.
