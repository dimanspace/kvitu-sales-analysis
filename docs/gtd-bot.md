# 🤖 GTD Telegram Bot — актуальная документация

> Обновлено: **2026-06-11**
> Источники (Notion, workspace «Dmitry Kuzovliev's Space HQ»):
> - «GTD Telegram Bot — Технический план разработки» (29.05.2026)
> - «Хранитель важной информации» → «GTD-бот — прод-статус» (09.06.2026)
> - «Модернизация бота — все задачи» (10.06.2026) — актуальный бэклог
> - «План внедрения 3 агентов — v1» (01.06.2026) — стратегический сдвиг
>
> Где план и реальность расходятся — приоритет у прод-статуса (раздел [As-built](#as-built-vs-план)).
>
> ⚠️ В Notion есть задача **TSK-241 «📝 Написать документацию на текущего бота»**
> (P2, дедлайн 11.06.2026) — страница пока пустая. Этот файл закрывает её по сути.

---

## 1. Что это

Telegram-бот, который принимает любое пересланное (или обычное) сообщение,
понимает — задача это или нет, ищет дубликаты в Notion, задаёт GTD-вопросы
и создаёт/обновляет задачу в базе **GTD Inbox (bot)**.

Пайплайн: **приём → классификация → извлечение задачи → дедуп → запись в Notion**.

---

## 2. Прод-статус (As-built, 09.06.2026)

Бот **развёрнут и работает в проде**. Финальная архитектура проще первоначального плана.

### Бот
- Telegram: **@heavy_nexus_bot** («GTD Assistant Bot»).
- Режим: **long-polling** (НЕ webhook). Домен и SSL не используются, DNS не требуется.
- Доступ: whitelist — только Telegram `user_id 258107578` (Дмитрий).
- Токен — в `/opt/bots/.env` на сервере (значение хранить в 1Password).

### Сервер (Hetzner Cloud)
| Параметр | Значение |
|---|---|
| Имя (в индексе) | `gtd-bot-prod` (проект `gtd-bot`) |
| Тип | CPX22 — 2 vCPU AMD / 4 GB RAM / 80 GB SSD |
| Локация | Helsinki 🇫🇮 (eu-central) |
| Public IPv4 | `157.180.118.43` |
| SSH | пользователь **`deploy`**, вход по ключу `~/.ssh/id_ed25519` |
| Стоимость | ~$9.49 / мес |

> ⚠️ Требует сверки: в индексе указаны `gtd-bot-prod` / `Ubuntu 24.04`, в рабочих
> заметках фигурировали `ubuntu-4gb-hel1-1` / `Ubuntu 26.04`.

### Стек на сервере (`/opt/bots`, Docker Compose)
Контейнеры: **`bot`**, **`worker`**, **`redis`**, **`chroma`**.
Наружу порты не публикуются. Деплой — `bootstrap.sh`.

### Внешние сервисы и ключи (значения — только в 1Password / `.env`)
- **Anthropic API** (console.anthropic.com, dimanspace@gmail.com)
  - `claude-sonnet-4-6` — тяжёлые шаги (вопросы, финализация, арбитраж дублей)
  - `claude-haiku-4-5-20251001` — классификация / извлечение
- **Notion-интеграция** «Telegram bot notion-claude» (internal), права read/insert/update
  на базу «GTD Inbox (bot)».

### Данные и код
- База задач: **GTD Inbox (bot)** (Notion).
- Дедуп — Chroma (внутри стека).
- Исходники: `Nexus/gtd-bot` (Mac) + `/opt/bots` (сервер).

### Открытые TODO
- [ ] Перевыпустить засветившиеся ключи (bot token, Anthropic, Notion) и обновить `.env`.
- [ ] Сверить имя сервера и версию ОС с реальностью.

---

## 3. Общая логика работы

```mermaid
flowchart TD
  A["Пользователь пересылает сообщение"] --> B["Сохранить raw_message + link_to_chat"]
  B --> C{"Claude: это задача?"}
  C -->|Нет| Z1["Ответить: сохранить как inbox-заметку?"]
  C -->|Да| D["Извлечь кандидат-задачу: title, desc, keywords"]
  D --> E["Поиск дубликатов в Notion (hybrid)"]
  E --> F{"Найдены похожие?"}
  F -->|Да| G["Показать топ-5 + inline-кнопки"]
  G --> H{"Действие?"}
  H -->|Обновить| I["updatePage()"]
  H -->|Объединить| J["Мердж в существующую"]
  H -->|Игнорировать| Z2["Конец"]
  H -->|Создать новую| K
  F -->|Нет| K["GTD-вопросы 1–3 шт"]
  K --> L["Claude: финальная структура задачи"]
  L --> M["createPage() в Notion"]
  M --> N["Ответить ссылкой"]
  I --> N
  J --> N
```

---

## 4. Стек и выбор библиотек

| Компонент | Библиотека | Почему |
|---|---|---|
| Python | 3.11+ | asyncio + typing |
| Telegram | **aiogram 3.x** | async, FSM «из коробки» |
| Notion | **notion-client** (+ httpx для Search API) | официальный SDK |
| Claude | **anthropic** (офиц. SDK) | `tool_use` для structured output |
| Состояние диалога | **Redis** (aiogram FSM storage) | TTL, persistence, параллельные диалоги |
| Схожесть текстов | **sentence-transformers** (paraphrase-multilingual-MiniLM) | RU + UA, 384-дим векторы |
| Векторный индекс | **Chroma** (локально) | под одного пользователя достаточно |
| Очередь фоновых задач | **arq** (Redis) | переиндексация Notion в фоне |
| Конфиг | **pydantic-settings** + `.env` | типизированный конфиг |
| Логи | **structlog** + **sentry-sdk** | JSON-логи + ошибки в Sentry |
| Деплой | Docker + docker-compose | 1 контейнер бота + redis + chroma |

---

## 5. Архитектура

```mermaid
flowchart LR
  TG["Telegram"] <--> BOT["aiogram\nrouters + FSM"]
  BOT --> SVC["Services Layer"]
  SVC --> CL["Claude (anthropic)"]
  SVC --> NT["Notion API (notion-client)"]
  SVC --> VEC["Vector Index (Chroma)"]
  SVC --> RD["Redis (FSM + cache)"]
  WRK["arq worker"] --> NT
  WRK --> VEC
```

**Слои:**
- **Handlers** — роутинг сообщений и callback-кнопок, без бизнес-логики.
- **Services** — `TaskService`, `NotionService`, `DedupService`, `ClaudeService`, `DialogService`.
- **Repositories** — тонкие обёртки над Notion SDK и Chroma.
- **Schemas (pydantic)** — все DTO и выходы Claude.
- **Workers** — фоновые задачи (реиндексация, retry-очереди).

---

## 6. Структура проекта

```
gtd_bot/
├── app/
│   ├── bot.py                # entrypoint: Dispatcher + routers
│   ├── config.py             # pydantic Settings
│   ├── handlers/
│   │   ├── start.py
│   │   ├── inbox.py          # обработка forward / text
│   │   ├── dedup_choice.py   # callback inline-кнопок
│   │   └── gtd_questions.py  # FSM уточняющих вопросов
│   ├── services/             # claude.py, notion.py, dedup.py, dialog.py
│   ├── schemas/              # task.py, claude_io.py
│   ├── repositories/         # notion_repo.py, vector_repo.py
│   ├── prompts/              # classify.md, extract.md, gtd_questions.md, finalize.md
│   ├── workers/              # reindex.py
│   └── utils/                # logging.py, errors.py, normalize.py
├── tests/
├── docker-compose.yml
├── Dockerfile
├── pyproject.toml
└── .env.example
```

---

## 7. Схема базы «GTD Inbox (bot)» в Notion

| Поле | Тип | Назначение |
|---|---|---|
| Название | Title | Короткая формулировка (next action) |
| Описание | Rich text | Контекст / детали |
| Статус | Status | Inbox / Next / Waiting / Someday / Done |
| Приоритет | Select | P0–P3 |
| Контекст | Multi-select | @calls / @errands / @writing / @home / @beauty / @kvity… |
| Дата (due/scheduled) | Date | Дедлайн или «сделать к…» |
| Ссылка на сообщение | URL | `https://t.me/c/<chat_id>/<msg_id>` или deep-link |
| Исходный текст | Rich text | `raw_message` — источник истины для индекса |
| Источник | Select | tg_forward / tg_text / tg_voice |
| Автор оригинала | Rich text | Имя из `forward_from` |
| Дата создания | Created time | Авто |
| Embedding ID | Rich text | UUID в Chroma (синхронизация) |

---

## 8. Поиск дубликатов — гибридный алгоритм

Notion Search ищет по тексту, но не понимает семантику → гибрид
**lexical (Notion) + semantic (embeddings)**.

1. Нормализация текста (lower-case, без эмоджи, коллапс пробелов).
2. **Lexical search** (Notion Query DB API): по «Название» (топ-3 ключевых слова)
   и «Исходный текст», объединить, дедуп по id.
3. **Semantic search** (Chroma): `embed(title + "\n" + description)`, `top_k=20`.
4. **Reranking**: `0.4 * lexical + 0.6 * semantic`.
5. **Пороги**:
   - `score ≥ 0.85` — высокая вероятность дубликата → показать пользователю;
   - `0.60 ≤ score < 0.85` — «похожие», показать как опции;
   - `< 0.60` — сразу создавать новую.
6. Спорные случаи → Claude как арбитр (`arbiter.md`): топ-5 кандидатов + новая
   формулировка → `is_duplicate_of: page_id | null`.

---

## 9. FSM диалога

```python
class InboxFSM(StatesGroup):
    awaiting_dedup_choice = State()
    asking_gtd_questions  = State()
    awaiting_merge_target = State()
```

В `state.data`: `raw_text`, `source_link`, `forward_meta`, `extract`,
`candidates`, `questions_pending`, `answers`.

**Storage:** prod — `RedisStorage.from_url(REDIS_URL)`, TTL 24 ч
(брошенные диалоги авто-чистятся); dev — `MemoryStorage()`.

---

## 10. Интеграция с Claude

| Промпт | Цель | Модель (as-built) |
|---|---|---|
| `classify.md` | Задача / не задача + keywords | `claude-haiku-4-5-20251001` |
| `extract.md` | title / description / context / due | `claude-haiku-4-5-20251001` |
| `gtd_questions.md` | 1–3 умных вопроса по недостающим полям | `claude-sonnet-4-6` |
| `finalize.md` | Сборка финального TaskDraft + next action | `claude-sonnet-4-6` |
| `arbiter.md` (опц.) | Решить спорный дубликат | `claude-sonnet-4-6` |

Structured output — через `tool_use` с `tool_choice={"type":"tool", ...}`.

**Приоритет GTD-вопросов** (Claude выбирает 1–3 из недостающих):
Next Action → правило 2 минут → делегация → контекст → due → проект
(Beauty / Квіти / Tesla Weld / Анатомі / Личное).

---

## 11. Edge cases

| Сценарий | Обработка |
|---|---|
| Фото/файл без текста | Просить описать действие; файл — во вложение |
| Голосовое | Whisper → текст → пайплайн |
| Длинный форвард с N задачами | `extract` возвращает `tasks: list[...]`, обрабатываем каждую |
| Брошенный диалог | FSM TTL 24 ч → авто-создать в Inbox без уточнений |
| Claude rate-limit / 5xx | tenacity retry (exp backoff ×3) → fallback «создать как Inbox» |
| Notion 409 | retry + idempotency по `external_id` (hash сообщения) |
| Два одинаковых форварда | кэш `hash(text)` в Redis 60 с → ранний выход |
| Дубликат в archived | пометка 📜, предложить воскресить |
| Рассинхрон Chroma/Notion | cron раз в сутки: full reindex |
| Юзер не в whitelist | `ALLOWED_USER_IDS` → вежливый отказ |

---

## 12. Реиндексация Notion → Chroma

- Начальная — разовая прогонка всех страниц базы.
- Инкремент — `arq` cron @ 03:00, фильтр `last_edited_time > cursor`, cursor в Redis.
- При создании/обновлении из бота — синхронный `chroma.upsert` сразу.

---

## 13. Деплой и конфиг

`docker-compose` сервисы: `bot`, `worker` (`arq app.workers.reindex.WorkerSettings`),
`redis` (с volume), `chroma` (с volume).

`.env` (значения — в 1Password):
`TELEGRAM_BOT_TOKEN`, `ANTHROPIC_API_KEY`, `NOTION_API_KEY`, `NOTION_DB_ID`,
`REDIS_URL`, `CHROMA_URL`, `ALLOWED_USER_IDS`, `SENTRY_DSN`.

**Обработка ошибок:** декоратор `@safe` на handler'ах (лог в Sentry + ласковый
fallback пользователю); `tenacity` поверх Claude/Notion/Chroma; idempotency
`hash(user_id + text + forward_date)`.

---

## 14. Метрики успеха

- Фальш-положительные дубликаты ≤ 5%.
- Пропущенные реальные дубли ≤ 10%.
- Время от форварда до «Создал: …» ≤ 8 с.
- Доля задач с 0 уточняющих вопросов ≥ 40%.

---

## 15. Роадмэп v2

- Авто-маршрутизация к проектам по ключевым словам.
- Извлечение стейкхолдеров (Яна, Слава, Наташа) из `forward_from`.
- Weekly Review: воскресная рассылка inbox на разбор.
- Кнопка «2-минутное действие сделано» → сразу Done.
- Интеграция с Notion Calendar (слоты «Моё действие (дата)» → события).

---

## 16. Актуальный бэклог модернизации (10.06.2026)

Из страницы «Модернизация бота — все задачи». Это то, что делается прямо сейчас, —
поверх работающего прод-бота.

### Критический путь (P0)
- **TSK-260 · Переработать механику вывода новых задач** (дедлайн 11.06).
  Сейчас бот выводит все задачи подряд, включая повторяющиеся → нужен
  механизм фильтрации/дедупликации на выводе, чтобы показывались только реально новые.
- **Добавить все проекты в бот при создании задачи** (P0) — полный список проектов
  в выборе при создании.

### Улучшения интерфейса (новые inline-кнопки)
- 📥 «В инбокс» (в удалённых) · ⬆️ «Повысить важность» (в удалённых)
- ⏰ «Дедлайнер» · 📁 «Проектер» · 🤝 «Стейкхолдер» · 🚦 «Статусер»
- 📊 «Сводка по проектам» · 📅 «Аналитика по дням»

### Документация
- **TSK-241 · Написать документацию на текущего бота** (P2, дедлайн 11.06) — этот файл.
- TODO: добавить ссылки на рабочее пространство, коннекторы и служебные БД.

---

## 17. Стратегический контекст: бот vs «3 агента»

Согласно «Плану внедрения 3 агентов — v1» (01.06.2026), часть функций GTD-бота
переносится на **Claude Projects + Notion-коннектор** (агенты пишут в Notion сами,
без кастомного бота):

| Агент | Роль | Перекрывает в боте |
|---|---|---|
| 1. Операционный диспетчер | Inbox → атомарная задача в «Задачи все» с дедупом | фаза 2 (GTD-флоу, дубликаты) |
| 2. Отчёт владельцу | недельный статус-отчёт под тон владельца | weekly review |
| 3. Коммерческий аналитик | RFM по выгрузке KeyCRM → «Отчёты» | — (новое) |

**Решение (День 10 плана):** фазы **2 (GTD-флоу, дубликаты, weekly review)** и
**3 (Planner/Classifier/Summarizer)** GTD-бота ставятся **на паузу** — их делают
Агенты 1 и 2. В боте остаётся приём входящих, создание/обновление задач и UI-кнопки
(раздел 16). В базе «ИИ-Агенты» дубли переводятся в Pause/Done.

> Практический вывод: разделы 8–12 этого документа описывают **спроектированную**
> логику бота; часть дедупа/ревью де-факто уходит в агентов Claude. Перед доработкой
> бота сверяйся с базой «ИИ-Агенты», чтобы не дублировать.

---

## As-built vs план

| Аспект | План (29.05) | Реальность (09.06) |
|---|---|---|
| Кол-во ботов | многоагентная схема / 3 бота | **один бот** @heavy_nexus_bot |
| Транспорт | webhook (опц.) | **long-polling**, без домена/SSL |
| LLM | упоминался OpenAI GPT-4/Whisper в индексе | **Anthropic Claude** (sonnet-4-6 / haiku-4-5) для пайплайна |
| Сервер | — | Hetzner CPX22, Helsinki, `157.180.118.43` |
| Доступ | `ALLOWED_USER_IDS` | whitelist на 1 user_id (258107578) |

> Голос (Whisper) и мульти-задачные форварды — в плане; статус в проде уточнить.
