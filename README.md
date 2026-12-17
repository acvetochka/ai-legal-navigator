# Техническая документация: Globex Legal Assistant

**Workflow:** `180926_Kuznietsova_RAG`  
**Платформа:** n8n  
**Интеграции:** Telegram, OpenRouter, OpenAI Embeddings, Qdrant, Google Sheets, Google Drive, Gmail  
**Версия документа:** 1.1  
**Язык:** русский  
**Основание:** JSON-экспорт workflow, предоставленный пользователем.

> Документация описывает фактическую конфигурацию workflow. Учебные PDF и содержимое юридического handbook не использовались как источник архитектурных сведений.

## 1. Назначение и границы workflow

Workflow реализует Telegram-бота Globex Legal Assistant. Он принимает сообщения сотрудников, проверяет доступ, анализирует юридический запрос с помощью AI Agent и выполняет один из трёх сценариев:

- **A — информационный ответ:** отправляет ответ и сведения об источнике.
- **B — подготовка письма:** формирует проект письма, при необходимости получает вложение, запрашивает согласование и затем отправляет письмо либо создаёт черновик согласно текущим соединениям.
- **C — эскалация / недостаточно данных:** записывает вопрос и причину в Google Sheets и уведомляет пользователя.

Дополнительно workflow ведёт реестр сотрудников, использует Qdrant для поиска по базе знаний и Google Drive для хранения файлов.

## 2. Сводка конфигурации

| Параметр                          | Значение                              |
| --------------------------------- | ------------------------------------- |
| Имя workflow                      | `180926_Kuznietsova_Project3_RAG`     |
| Платформа                         | n8n                                   |
| Количество узлов                  | 41                                    |
| Триггер                           | `Telegram Trigger`                    |
| Состояние в экспортированном JSON | Неактивен (`active = false`)          |
| Коллекция Qdrant                  | `legal-navi`                          |
| Параметр поиска Qdrant            | `topK = 5`                            |
| Модель AI Agent                   | `openai/gpt-4o-mini` через OpenRouter |

## 3. Архитектура и общий сценарий

### 3.1. Диаграмма верхнего уровня

```mermaid
flowchart TD
    TG[Telegram Trigger] --> ACCESS[Проверка сотрудника<br/>Google Sheets: Employees]
    ACCESS --> EXISTS{Telegram ID найден?}
    EXISTS -- Нет --> CREATE[Создать запись<br/>status = inactive]
    CREATE --> DENY[Уведомление: доступ запрещён]
    EXISTS -- Да --> ACTIVE{status = active?}
    ACTIVE -- Нет --> DENY
    ACTIVE -- Да --> AGENT[AI Agent]
    AGENT <--> QDRANT[(Qdrant<br/>legal-navi)]
    AGENT --> PARSER[Structured Output Parser]
    PARSER --> MAP[RenameFields]
    MAP --> ROUTE{Маршрут}
    ROUTE -- A --> ANSWER[Send answer<br/>Telegram]
    ROUTE -- B --> FILE{Требуется вложение?}
    FILE -- Да --> GETFILE[Получить или запросить файл]
    GETFILE --> DRIVE[(Google Drive)]
    FILE -- Нет --> APPROVAL[Запрос согласования<br/>Telegram]
    DRIVE --> APPROVAL
    APPROVAL --> DECISION{Решение}
    DECISION -- Approve --> SEND[Отправить Gmail]
    DECISION -- Reject --> DRAFT[Создать Gmail draft]
    DECISION -- Timeout --> TIMEOUT[Уведомление о тайм-ауте]
    SEND --> SENT[Уведомление об отправке]
    DRAFT --> REJECTED[Уведомление об отклонении]
    ROUTE -- C --> LOG[Запись эскалации<br/>Google Sheets]
    LOG --> NOANSWER[Уведомление: ответ не найден]
```

### 3.2. Основные этапы

| Этап                 | Узлы / сервисы                                                 | Результат                                                                          |
| -------------------- | -------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| Вход                 | `Telegram Trigger`                                             | Получено сообщение; текст берётся из `message.text` или `message.caption`.         |
| Проверка доступа     | `Check Employee Access`, `isTelegramIdExist`, `isStatusActive` | Проверено наличие Telegram ID и активный статус.                                   |
| AI-анализ            | `AI Agent`, OpenRouter, Qdrant, Embeddings                     | Определены содержание запроса, найденные фрагменты и маршрут A/B/C.                |
| Структурирование     | `Structured Output Parser`, `RenameFields`                     | Результат приведён к полям, используемым следующими узлами.                        |
| Маршрутизация        | `Switch`                                                       | Выбран сценарий A, B или C.                                                        |
| Файлы и согласование | Telegram, Google Drive, `Switch1`                              | При необходимости получен файл и обработано решение согласующего.                  |
| Завершение           | Gmail, Telegram, Google Sheets                                 | Отправлено письмо, создан черновик, записана эскалация или отправлено уведомление. |

## 4. Проверка доступа пользователя

`Telegram Trigger` принимает входящее сообщение. Узел `Check Employee Access` ищет пользователя в Google Sheets: документ `Telegram-access`, лист `Employees`. Идентификатор берётся из `message.from.id`.

Далее выполняются проверки:

1. Если Telegram ID не найден, `Create Employee Record` добавляет пользователя с неактивным статусом.
2. Если запись найдена, `isStatusActive` проверяет значение `status`.
3. Если статус не `active`, `Notify - Access Denied` отправляет отказ.
4. Только активный сотрудник проходит к AI Agent.

Самостоятельной активации пользователя workflow не выполняет: статус должен быть изменён в таблице.

**Поля реестра сотрудников, используемые workflow:** Telegram ID, статус, имя, username, подразделение и должность. В конфигурации поиска имя колонки отображается как `telegram_id  ` — с завершающими пробелами.

## 5. Обработка запроса AI Agent

AI Agent получает текст Telegram-сообщения: сначала `message.text`, а при его отсутствии — `message.caption`.

В качестве языковой модели используется `openai/gpt-4o-mini` через OpenRouter. Для поиска по базе знаний агенту доступен `Qdrant Vector Store1` в режиме `retrieve-as-tool`:

- коллекция: `legal-navi`;
- количество извлекаемых результатов: `topK = 5`;
- embeddings: узел `Embeddings OpenAI2`.

Системная инструкция задаёт роль Globex Legal Assistant, ограничения юридической компетенции, правила использования найденных источников и маршрутизацию A/B/C. По инструкции агент должен опираться на найденные фрагменты Qdrant, не заполнять пробелы выдуманными юридическими сведениями и не придумывать контакты, сроки, суммы или полномочия.

История диалога используется как контекст, но не заменяет новый поиск по базе знаний.

## 6. Контракт выходных данных

`Structured Output Parser` формирует структурированный результат. Затем `RenameFields` переносит поля из `$json.output` в корень JSON. Эти значения используются узлами маршрутизации, Telegram, Google Sheets, Google Drive и Gmail.

| Поле                  | Тип     | Назначение                                                    |
| --------------------- | ------- | ------------------------------------------------------------- |
| `route`               | string  | Маршрут `A`, `B` или `C`.                                     |
| `confidence`          | number  | Уверенность классификации.                                    |
| `answer`              | string  | Ответ пользователю.                                           |
| `reason`              | string  | Причина выбора маршрута.                                      |
| `source_summary`      | string  | Краткие сведения об источнике или указание, что он не найден. |
| `requires_action`     | boolean | Признак необходимости дальнейшего действия.                   |
| `attachment_required` | boolean | Требуется ли документ.                                        |
| `to`                  | string  | Адрес получателя, если он подтверждён.                        |
| `subject`             | string  | Тема письма.                                                  |
| `body`                | string  | Текст письма, включая подпись.                                |
| `department`          | string  | Подразделение получателя.                                     |

**Замечание по схеме:** `RenameFields` дополнительно маппит `escalation_required` из `$json.output.escalation_required`, однако это поле отсутствует в описанной JSON-схеме `Structured Output Parser`. Его наличие в результате не гарантировано.

## 7. Маршрутизация A / B / C

### 7.1. Маршрут A — информационный ответ

При `route = A` узел `Switch` направляет результат в `Send answer`. Пользователю отправляются `answer` и `source_summary`.

Согласно инструкции AI Agent, для маршрута A `requires_action = false`, `attachment_required = false`, а поля `to`, `subject` и `body` должны быть пустыми. Для короткого или неоднозначного запроса допускается один уточняющий вопрос.

### 7.2. Маршрут B — подготовка и отправка письма

При `route = B` выполнение переходит к `IsAttachmentRequired`.

- Если `attachment_required = false`, workflow переходит к запросу согласования.
- Если `attachment_required = true`, проверяется наличие документа в исходном Telegram-сообщении. При отсутствии документа бот запрашивает его отдельным сообщением.

AI Agent формирует тему и текст письма, а также значения `to` и `department` на основании доступных данных. В тело письма включается подпись сотрудника с использованием `name`, `position` и `department` из `Check Employee Access`.

Маршрут B не отправляет письмо немедленно: сначала выполняется согласование через Telegram `sendAndWait`.

### 7.3. Маршрут C — недостаточно информации

При `route = C` узел `Log Legal Escalations` записывает в Google Sheets дату/время, исходный вопрос и `reason`. Затем `Notify - No Answer Found` уведомляет пользователя.

В системной инструкции AI Agent для C предусмотрена фиксированная формулировка `answer`, однако текст Telegram-узла содержит расширенное сообщение. Фактически пользователь получает текст, заданный в `Notify - No Answer Found`.

## 8. Обработка вложений

Обработка вложений запускается только для маршрута B и при `attachment_required = true`.

```mermaid
flowchart TD
    START[IsAttachmentRequired = true] --> CHECK{В исходном сообщении<br/>есть message.document.file_id?}
    CHECK -- Да --> TGFILE[Get a file]
    TGFILE --> MAP1[Map Initial File]
    CHECK -- Нет --> ASK[Upload a document<br/>Telegram sendAndWait]
    ASK --> GOT{Файл получен?}
    GOT -- Да --> MAP2[Map Follow-up File]
    GOT -- Нет / timeout --> TIMEOUT[Notify - File Upload Timeout]
    MAP1 --> UPLOAD[Upload file]
    MAP2 --> UPLOAD
    UPLOAD --> DRIVE[(Google Drive)]
    DRIVE --> URL[Format File URL]
    URL --> APPROVAL[Request Email Approval]
```

Особенности текущей реализации:

- `IsAttachmentExist` проверяет только `message.document.file_id`.
- Фото, голосовые сообщения и другие типы вложений этим условием не считаются документом.
- Если документ уже приложен, `Get a file` получает его из Telegram; имя берётся из `message.document.file_name`.
- Если файла нет, `Upload a document` запрашивает его через Telegram-форму `sendAndWait`. В форме предусмотрено обязательное поле и один файл.
- `Upload file` загружает файл в Google Drive, в папку, заданную настройкой узла (`legal-drive`).
- `Format File URL` форматирует ссылку `webViewLink` для отображения в сообщении согласования.
- При истечении ожидания отправляется `Notify - File Upload Timeout`.

## 9. Согласование и отправка email

`Request Email Approval` отправляет согласующему сведения о запросе: подразделение, адресата, тему, текст письма, `source_summary` и ссылку на вложение, если оно загружено. Используется Telegram `sendAndWait` с вариантами «Отправить» и «Отклонить».

### 9.1. Диаграмма решения согласующего

```mermaid
flowchart TD
    REQUEST[Request Email Approval] --> SWITCH{Switch1:<br/>data.approved}
    SWITCH -- true --> HEAD[GetDepartmentHead]
    HEAD --> FILEOK{Файл существует?}
    FILEOK -- Да --> DOWNLOAD[Download file]
    DOWNLOAD --> SENDATT[Send a message with File]
    FILEOK -- Нет --> SEND[Send a message]
    SENDATT --> SENT[Notify - Email Sent]
    SEND --> SENT
    SWITCH -- false --> FILE_REJ{Файл существует?}
    FILE_REJ -- Да --> DOWNLOAD_REJ[Download file1]
    DOWNLOAD_REJ --> DRAFTATT[Create a draft with File]
    FILE_REJ -- Нет --> DRAFT[Create a draft]
    DRAFTATT --> REJECTED[Notify - Email Rejected]
    DRAFT --> REJECTED
    SWITCH -- нет ответа --> TIMEOUT[Notify - Approval Timeout]
```

### 9.2. Ветки согласования

| Результат            | Текущая последовательность                                                  | Результат                                                            |
| -------------------- | --------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `approved = true`    | `GetDepartmentHead` → проверка файла → отправка Gmail с файлом или без него | Письмо отправляется; пользователь получает уведомление.              |
| `approved = false`   | Проверка файла → создание Gmail-черновика с файлом или без него             | Создаётся черновик; пользователь получает уведомление об отклонении. |
| Нет ответа / timeout | `Notify - Approval Timeout`                                                 | Пользователь уведомляется; письмо не отправляется.                   |

`GetDepartmentHead` ищет запись в листе `Departments` документа `Telegram-access` по `department` из `Check Employee Access`. Из найденной строки используются `head_name` и `head_position` для блока согласования в письме.

**Важное расхождение:** в Gmail-узлах `SendTo` задан статический адрес `testcalendarua@gmail.com`. Поле `to`, сформированное AI Agent и отображаемое в карточке согласования, не используется как фактический адрес назначения в `Send a message` и `Send a message with File`.

## 10. Интеграции и хранилища

| Сервис                        | Использование                                                              | Ключевые данные / настройки                                                                         |
| ----------------------------- | -------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Telegram Bot                  | Приём сообщений, проверка доступа, запрос файла, согласование, уведомления | `message.text`, `message.caption`, `message.from.id`, `message.chat.id`, `message.document.file_id` |
| Google Sheets — `Employees`   | Реестр сотрудников и проверка доступа                                      | `telegram_id`, `status`, `name`, `username`, `department`, `position`                               |
| Google Sheets — `Departments` | Поиск руководителя подразделения                                           | `department`, `head_name`, `head_position`                                                          |
| Qdrant                        | Векторный поиск                                                            | Коллекция `legal-navi`, `topK = 5`                                                                  |
| OpenAI Embeddings             | Векторизация запроса                                                       | Credential OpenAI                                                                                   |
| OpenRouter                    | Языковая модель и structured output                                        | `openai/gpt-4o-mini`                                                                                |
| Google Drive                  | Хранение и скачивание файлов                                               | Папка `legal-drive`, `webViewLink`, Drive file ID                                                   |
| Gmail                         | Отправка писем и создание черновиков                                       | `subject`, `body`, бинарные вложения; получатель сейчас статический                                 |

## 11. Реестр узлов

### Вход и доступ

| Узел                     | Назначение                                                |
| ------------------------ | --------------------------------------------------------- |
| `Telegram Trigger`       | Получает входящие Telegram-сообщения.                     |
| `Check Employee Access`  | Ищет Telegram ID в листе Employees.                       |
| `isTelegramIdExist`      | Проверяет, найдена ли запись.                             |
| `isStatusActive`         | Проверяет статус `active`.                                |
| `Create Employee Record` | Создаёт запись нового пользователя с неактивным статусом. |
| `Notify - Access Denied` | Уведомляет об отсутствии активного доступа.               |

### AI и маршрутизация

| Узел                       | Назначение                                                                       |
| -------------------------- | -------------------------------------------------------------------------------- |
| `AI Agent`                 | Анализирует запрос, обращается к поиску и формирует структурированный результат. |
| `OpenRouter Chat Model1`   | Языковая модель AI Agent.                                                        |
| `Qdrant Vector Store1`     | Поиск в коллекции `legal-navi`.                                                  |
| `Embeddings OpenAI2`       | Создание embeddings для Qdrant.                                                  |
| `Structured Output Parser` | Структурирует результат AI Agent.                                                |
| `OpenRouter Chat Model`    | Модель, подключённая к structured parser.                                        |
| `RenameFields`             | Переносит поля `output` в корень JSON.                                           |
| `Switch`                   | Разветвляет выполнение по маршруту A/B/C.                                        |
| `Send answer`              | Отправляет ответ и источник пользователю.                                        |
| `Log Legal Escalations`    | Записывает эскалацию в Google Sheets.                                            |
| `Notify - No Answer Found` | Уведомляет об отсутствии ответа.                                                 |

### Вложения

| Узел                           | Назначение                                                 |
| ------------------------------ | ---------------------------------------------------------- |
| `IsAttachmentRequired`         | Проверяет `attachment_required`.                           |
| `IsAttachmentExist`            | Проверяет наличие документа в исходном Telegram-сообщении. |
| `Get a file`                   | Получает Telegram-файл.                                    |
| `Upload a document`            | Запрашивает файл у пользователя через Telegram.            |
| `isFileAttached`               | Проверяет наличие файла в результате формы.                |
| `Map Initial File`             | Формирует имя для исходного вложения.                      |
| `Map Follow-up File`           | Формирует имя для файла, полученного после запроса.        |
| `Upload file`                  | Загружает файл в Google Drive.                             |
| `Format File URL`              | Форматирует ссылку Google Drive.                           |
| `Notify - File Upload Timeout` | Сообщает об истечении ожидания файла.                      |

### Согласование и Gmail

| Узел                        | Назначение                                           |
| --------------------------- | ---------------------------------------------------- |
| `Request Email Approval`    | Отправляет запрос на согласование и ожидает решение. |
| `Switch1`                   | Разветвляет результат на approve/reject/timeout.     |
| `GetDepartmentHead`         | Получает данные руководителя подразделения.          |
| `isFileExist`               | Проверяет наличие файла в ветке отправки.            |
| `Download file`             | Скачивает файл из Drive для отправки.                |
| `Send a message with File`  | Отправляет Gmail с вложением.                        |
| `Send a message`            | Отправляет Gmail без вложения.                       |
| `Notify - Email Sent`       | Уведомляет пользователя об отправке.                 |
| `isFileExist1`              | Проверяет наличие файла в ветке отклонения.          |
| `Download file1`            | Скачивает файл для создания черновика.               |
| `Create a draft with File`  | Создаёт Gmail-черновик с вложением.                  |
| `Create a draft`            | Создаёт Gmail-черновик без вложения.                 |
| `Notify - Email Rejected`   | Уведомляет пользователя об отклонении.               |
| `Notify - Approval Timeout` | Уведомляет об отсутствии решения согласующего.       |

## 12. Ошибки, тайм-ауты и ограничения

| Ситуация                                   | Поведение workflow                                                               |
| ------------------------------------------ | -------------------------------------------------------------------------------- |
| Пользователь отсутствует в Employees       | Создаётся запись `inactive`; доступ не предоставляется.                          |
| Пользователь найден, но статус не `active` | Отправляется уведомление об отказе в доступе.                                    |
| Требуемое вложение не поступило вовремя    | Отправляется `Notify - File Upload Timeout`; согласование не продолжается.       |
| Согласующий не ответил                     | Отправляется `Notify - Approval Timeout`; email не отправляется.                 |
| Согласующий отклонил запрос                | По текущим соединениям создаётся Gmail-черновик, затем отправляется уведомление. |
| Поиск не дал достаточной информации        | Маршрут C записывает вопрос и причину в Google Sheets и уведомляет пользователя. |

## 13. Параметры сопровождения

Для эксплуатации необходимо поддерживать в актуальном состоянии:

- лист `Employees`: Telegram ID, статус, имя, должность и подразделение сотрудников;
- лист `Departments`: соответствие подразделений руководителям и корректные `head_name` / `head_position`;
- коллекцию Qdrant `legal-navi`: актуальность индексированных материалов и метаданных;
- credentials n8n для Telegram, Google Sheets, Google Drive, Gmail, OpenAI и OpenRouter;
- папку Google Drive `legal-drive`: права на загрузку и чтение;
- Telegram-согласование: корректный chat ID согласующего и доступность `sendAndWait`.

## 14. Контрольные сценарии тестирования

|    № | Сценарий                                 | Ожидаемый результат по конфигурации                                            |
| ---: | ---------------------------------------- | ------------------------------------------------------------------------------ |
|    1 | Пользователь отсутствует в Employees     | Создаётся запись `inactive`; приходит отказ в доступе.                         |
|    2 | Пользователь найден, `status = inactive` | Приходит отказ в доступе.                                                      |
|    3 | Пользователь `active`, маршрут A         | Ответ и `source_summary` отправляются в Telegram.                              |
|    4 | Маршрут C                                | Вопрос и `reason` записываются в журнал; отправляется уведомление.             |
|    5 | Маршрут B, `attachment_required = false` | Сразу отправляется запрос на согласование.                                     |
|    6 | Маршрут B, файл уже приложен             | Файл загружается в Drive и добавляется в карточку согласования.                |
|    7 | Маршрут B, файл отсутствует              | Бот запрашивает файл; при тайм-ауте сообщает о необходимости повторить запрос. |
|    8 | Согласование approve                     | Отправляется email с файлом или без него; пользователь получает подтверждение. |
|    9 | Согласование reject                      | По текущим соединениям создаётся черновик; пользователь получает уведомление.  |
|   10 | Нет ответа согласующего                  | Отправляется уведомление о тайм-ауте; email не отправляется.                   |

---

**Примечание:** описание отражает конфигурацию предоставленного JSON-экспорта, а не результат тестового запуска в n8n.
