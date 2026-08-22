# CONTEXT TRANSFER — всё для продолжения локально

> Один самодостаточный файл. Прочитал его (или дал прочитать локальному Claude) и можешь
> продолжать разработку у себя на компе, без облачной сессии.
> Дата: 2026-08-22. Стиль: без длинных тире.
> Аудитория файла: ты и твой локальный Claude Code.

---

## 0. TL;DR — что делать первым

1. Склонируй репозиторий и переключись на рабочую ветку (раздел 7.1).
2. Получи бесплатный `BOT_TOKEN` у @BotFather (раздел 7.3).
3. Собери бот-версию v1 по скелету из раздела 9 (код готов к копированию), запусти локально одной командой.
4. Прогони цикл на 3 живых людях (заявка → выдача → фидбек через 7 дней → отметка «сдвинулось»). Это прямое требование NFR §5: если руками не поедет, платформа не спасёт.

Всё бесплатно, без покупок и без карты: бот на long-polling живёт на твоём компе, база SQLite, домен и хостинг не нужны (почему — раздел 4).

---

## 1. История проекта (три смены концепции)

Важно понимать эволюцию, потому что артефакты разных этапов лежат рядом и их легко перепутать.

- **Этап 1. «Красный кит».** Образовательная соцсеть с обучением как игрой: курсы-игры, XP, стрики, соцсеть, маркетплейс, рекрутинг для HR, знакомства 18+. По этому этапу сделаны: PDF-описание, промпт для Claude Design, кликабельный прототип (7 экранов, задеплоен). Сейчас это «конечная точка», не первая версия.
- **Этап 2. Смена гипотезы (Никита, MVP v0.1 «контур удержания»).** Отказ от геймификации: удерживает не механика, а живой человек, который регулярно спрашивает, и платят именно за это. MVP = цель + чек-ины + живой наставник в Telegram.
- **Этап 3. Текущая рамка — платформа «случая».** Продукт не про домен, а про метод: взять чужую буксующую систему, назвать поломку, сделать так, чтобы поехало. Базовая сущность одна: **Случай**. Домен (предпринимательство или трейдинг) сознательно НЕ выбран, платформа обязана пережить оба. Это то, что мы проектируем сейчас.

Четыре документа этапа 3 (источник требований):
- `MAP.md` — оглавление.
- `PLATFORM_NFR.md` — ЕДИНСТВЕННЫЙ источник требований. Всё, что противоречит ему, устарело.
- `WORK_UNIT.md` — единица работы «Разбор» (один запрос, ~5 часов, выдача в персональный канал, фидбек на 7-й день, цена 8000 рублей, доведение не входит).
- `BRIEF.md` — КОНТЕКСТ, не требования. Есть зачёркнутое и снятое, не воскрешать.

---

## 2. Что строим сейчас (рамка, сжато из NFR)

Платформа под метод из 8 шагов, но система нужна ровно на трёх: шаг 3 (зафиксировать один вопрос), шаг 7 (сохранить выдачу), шаг 8 (фидбек через неделю и счёт результата). Остальное — живая работа человека, в систему не переносится.

Блок «Приоритет» (NFR §5), который и есть скоуп разработки:
1. `C1 + C2 + C3` — принять человека, зафиксировать один вопрос, сохранить выдачу.
2. `C4 + C5 + A3` — фидбек через неделю и счёт результата (доля дошедших до фидбека, доля сдвинувшихся). **Первая ценность платформы — сделать этот счёт возможным.**
3. `C6` — онбординг из готового FAQ.

Жёсткие требования NFR, которые нельзя нарушать:
- Домен-агностичность: сущность `Случай`, ни «сделки», ни «проекта».
- Аутентификация только через Telegram, храним ник и tg-id, больше ПДн нет.
- Доступ из РФ без VPN обязателен (прецедент: Cloudflare Workers режется DPI).
- Мобильный веб в приоритете, мобильного приложения нет.
- Платежи внешней ссылкой, встроенного биллинга нет.
- Файлы и видео на внешнем хостинге, платформа держит только ссылки и таймкоды.
- Содержание случая приватно по умолчанию.
- Ежедневный бэкап, потеря архива выдач критична.
- Роль ведущего передаётся: система работает без конкретного человека (прошлый проект закрылся, потому что роль не передавалась).
- Никакого ИИ вместо наставника. AI это инструмент, не тема.

Масштаб (проектная вилка): MAU 10–50 на старте, до 300 в рабочем режиме. Нагрузка тактовая (пик в день выдачи и день фидбека), но в абсолюте это единицы запросов в секунду и меньше 1 ГБ данных за годы. Всё, что сложнее одного сервера и одной БД, — избыточно.

---

## 3. Что уже есть и где лежит

**Репозиторий (durable, на GitHub):** https://github.com/Egor-Nikolaev/krasny-kit

| Ветка | Что внутри |
|-------|------------|
| `main` | Кликабельный прототип «Красный кит» (`index.html`), HANDOFF.md прототипа, `.env.example` |
| `system-design/case-platform` | Систем-дизайн платформы случая: `docs/SYSTEM_DESIGN_case-platform.md` (и этот файл) |

**Ключевые файлы этапа 3 (требования Никиты):** `MAP.md`, `PLATFORM_NFR.md`, `WORK_UNIT.md`, `BRIEF.md` — лежат у тебя (присылались в диалог). Держи их рядом с кодом, `PLATFORM_NFR.md` — источник истины.

**Артефакты этапа 1 (Красный кит), если понадобятся:** `krasny_kit.pdf` (vision), `PROMPT__ClaudeDesign_krasny-kit.md/.docx`, `MVP__krasny-kit.md`, `mvp-spec.skill`, прототип `index.html` (две версии: базовая и в стиле Notion). Прототип задеплоен в репо, живая ссылка после включения Pages: https://egor-nikolaev.github.io/krasny-kit/

**Полный систем-дизайн:** `docs/SYSTEM_DESIGN_case-platform.md` в ветке `system-design/case-platform`. Здесь его сжатая версия, для деталей и обоснований смотри туда.

---

## 4. Решение: строим бесплатно и локально, бот-первым

Ключевой трюк, снимающий разом деньги и «доступ из РФ без VPN»:

Ограничение RU-хостинга касается **веб-страницы** (Mini App), которую устройство открывает в браузере (её и резал DPI). Но **сам Telegram-бот наружу ничего не публикует**: на long-polling он сам звонит на `api.telegram.org`, забирает апдейты и отвечает. Пользователь всё время внутри Telegram, а Telegram в РФ работает без VPN.

Следствия:
- Публичный URL и домен НЕ нужны. RU-VPS не нужен. DPI не мешает.
- Бот запускается где угодно, в том числе на твоём компе. Соединение исходящее.
- Весь блок «Приоритет» делается сообщениями бота с кнопками, без единой веб-страницы.

Красивую веб-морду (Mini App, домен, RU-хостинг, бэкапы в облако) откладываем до после пилота. Это ровно то, что просит NFR §5: сначала цикл на трёх людях, потом платформа.

**Бесплатный стек v1 (0 рублей, без карты):**
- Бот крутится на твоём компе (Mac/ноут/Raspberry Pi). Нужен только Python и интернет. Минус: онлайн, пока комп включён. Для пилота нормально.
- База: SQLite (файл, без сервиса).
- Бэкап: копия файла БД раз в день в приватный git-репозиторий или Google Drive.
- Напоминания: тот же процесс бота, простой цикл-поллер.
- Токен бота: бесплатно у @BotFather, без карты. Единственное обязательное.
- LLM: не нужен; если позже — бесплатные модели OpenRouter.

Когда деньги реально понадобятся: только для публичной веб-морды Mini App, доступной из РФ, и домена с хостингом 24/7. После пилота.

---

## 5. Систем-дизайн, сжато

Полная версия с альтернативами по каждому выбору: `docs/SYSTEM_DESIGN_case-platform.md`.

Рекомендованный стек (v1, бесплатный/локальный вариант в скобках):
- Рантайм: Python, `aiogram` v3 (бот) + простой асинхронный поллер напоминаний в одном процессе.
- Данные: SQLite (для локального пилота). Для будущей платформы — PostgreSQL.
- Фронт: пока никакого. Всё в сообщениях бота. Позже — Telegram Mini App.
- Файлы/видео/оплата: только внешние ссылки. Выдача в персональный Telegram-канал.
- Напоминания: поллер из БД раз в минуту, идемпотентный (переживает рестарт).
- Бэкап: копия файла SQLite по расписанию.

Отказы и как их держим:
- Пропуск напоминания на 7-й день: поллер из БД + догон просроченных на старте + идемпотентность по `sent_at`.
- Падение процесса: перезапуск руками/скриптом; на компе достаточно.
- Потеря БД: ежедневная копия файла (архив выдач критичен). Раз в месяц проверять, что копия открывается.
- Молчание ведущего ломает гипотезу быстрее, чем молчание участника: табло A3 подсвечивает просрочки.

---

## 6. Модель данных (домен-агностичная)

```
User        id · tg_id · tg_username · display_name · timezone · role · status · created_at
            role in {participant, host, operator}   status in {active, paused, left}

Case        id · participant_id -> User · intake_text (C1) · question (сужённый, шаг 3)
            status · host_id -> User · channel_url (персональный канал выдачи)
            created_at · accepted_at · delivered_at · feedback_due_at · feedback_at · moved (bool)
            status in {new, accepted, in_work, delivered, feedback_pending, closed, declined}

Delivery    id · case_id -> Case · body (план/разбор, текст) · links (json: [{url,label,timecode}])
            created_at · host_id

Feedback    id · case_id -> Case · result in {done, not_done, partial} · obstacle_text · moved (bool) · created_at

Reminder    id · case_id -> Case · kind in {feedback_d7, other} · fire_at · sent_at · status
```

Заметки:
- «Персональный канал выдачи» = приватный Telegram-канал участника, платформа хранит только `channel_url`.
- Рекуррентного «ритма» нет: цикл это заявка -> выдача -> фидбек через 7 дней на один случай. Напоминание одноразовое.
- `moved` (сдвинулось) — главная метрика продукта, агрегируется в табло A3.

---

## 7. Локальный запуск: пошагово

### 7.1 Склонировать репозиторий и ветку

```bash
git clone https://github.com/Egor-Nikolaev/krasny-kit.git
cd krasny-kit
git checkout system-design/case-platform
```

Код бота будешь класть в подпапку `bot/` этой ветки (структура в разделе 9).

### 7.2 Python-окружение

```bash
cd bot                      # создашь эту папку по разделу 9
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 7.3 Токен бота (бесплатно, без карты)

1. В Telegram открой @BotFather.
2. `/newbot`, задай имя и username.
3. Скопируй выданный токен вида `1234567890:AA...`.
4. Положи его в `.env` (раздел 8), НЕ в git.

Свой tg-id (чтобы бот знал, что ты ведущий): напиши @userinfobot, он пришлёт твой numeric id. Впиши его в `HOST_IDS`.

### 7.4 Запуск

```bash
python main.py
```

Бот поднимется на long-polling, напиши ему `/start` в Telegram. Комп должен быть включён и с интернетом.

---

## 8. Секреты (.env)

Файл `bot/.env`, в `.gitignore`, значения только локально. Пример:

```
BOT_TOKEN=сюда_токен_от_botfather
HOST_IDS=твой_numeric_tg_id,второй_ведущий_если_есть
DB_PATH=case_platform.sqlite3
TZ_DEFAULT=Europe/Moscow
FEEDBACK_DELAY_DAYS=7
```

Никаких других секретов для v1 не нужно (нет облака, нет домена, нет платёжного ключа). Платёжную ссылку добавишь позже строкой `PAYMENT_URL=...`, когда появится.

---

## 9. Скелет бот-версии v1 (готов к копированию)

Структура:

```
bot/
├── requirements.txt
├── .env               (не коммитить)
├── .env.example
├── db.py              (SQLite: схема и helpers)
├── main.py            (aiogram: хендлеры + поллер напоминаний)
└── faq.py             (тексты онбординга C6)
```

### 9.1 requirements.txt

```
aiogram==3.13.1
aiosqlite==0.20.0
python-dotenv==1.0.1
```

### 9.2 .env.example

```
BOT_TOKEN=
HOST_IDS=
DB_PATH=case_platform.sqlite3
TZ_DEFAULT=Europe/Moscow
FEEDBACK_DELAY_DAYS=7
```

### 9.3 db.py

```python
import aiosqlite, json, datetime as dt

SCHEMA = """
CREATE TABLE IF NOT EXISTS users(
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  tg_id INTEGER UNIQUE NOT NULL,
  tg_username TEXT,
  display_name TEXT,
  timezone TEXT DEFAULT 'Europe/Moscow',
  role TEXT DEFAULT 'participant',   -- participant | host | operator
  status TEXT DEFAULT 'active',
  created_at TEXT NOT NULL
);
CREATE TABLE IF NOT EXISTS cases(
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  participant_id INTEGER NOT NULL REFERENCES users(id),
  intake_text TEXT,
  question TEXT,
  status TEXT DEFAULT 'new',         -- new|accepted|in_work|delivered|feedback_pending|closed|declined
  host_id INTEGER REFERENCES users(id),
  channel_url TEXT,
  created_at TEXT NOT NULL,
  accepted_at TEXT, delivered_at TEXT,
  feedback_due_at TEXT, feedback_at TEXT,
  moved INTEGER
);
CREATE TABLE IF NOT EXISTS deliveries(
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  case_id INTEGER NOT NULL REFERENCES cases(id),
  body TEXT, links TEXT,             -- links = json
  created_at TEXT NOT NULL,
  host_id INTEGER REFERENCES users(id)
);
CREATE TABLE IF NOT EXISTS feedback(
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  case_id INTEGER NOT NULL REFERENCES cases(id),
  result TEXT, obstacle_text TEXT, moved INTEGER,
  created_at TEXT NOT NULL
);
CREATE TABLE IF NOT EXISTS reminders(
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  case_id INTEGER NOT NULL REFERENCES cases(id),
  kind TEXT DEFAULT 'feedback_d7',
  fire_at TEXT NOT NULL,
  sent_at TEXT,
  status TEXT DEFAULT 'pending'      -- pending | sent
);
"""

def now():
    return dt.datetime.utcnow().isoformat()

async def init(path):
    db = await aiosqlite.connect(path)
    db.row_factory = aiosqlite.Row
    await db.executescript(SCHEMA)
    await db.commit()
    return db

async def get_or_create_user(db, tg_id, username, name):
    cur = await db.execute("SELECT * FROM users WHERE tg_id=?", (tg_id,))
    row = await cur.fetchone()
    if row:
        return row
    await db.execute(
        "INSERT INTO users(tg_id,tg_username,display_name,created_at) VALUES(?,?,?,?)",
        (tg_id, username, name, now()))
    await db.commit()
    cur = await db.execute("SELECT * FROM users WHERE tg_id=?", (tg_id,))
    return await cur.fetchone()
```

### 9.4 faq.py

```python
# C6: онбординг. Замени текст на содержимое kb/faq-onboarding.md, когда будет под рукой.
ONBOARDING = (
    "Это контур разбора одного случая.\n\n"
    "Как это работает:\n"
    "1. Ты приходишь с ОДНИМ понятным запросом.\n"
    "2. Ведущий разбирает его и отдаёт тебе выдачу: план и разбор ошибок.\n"
    "3. Через неделю бот спросит, что сдвинулось.\n\n"
    "Доведение не входит: после выдачи мяч у тебя.\n\n"
    "Нажми «Оставить заявку», чтобы начать."
)
```

### 9.5 main.py

```python
import asyncio, os, json, datetime as dt
from dotenv import load_dotenv
from aiogram import Bot, Dispatcher, F
from aiogram.filters import Command
from aiogram.fsm.context import FSMContext
from aiogram.fsm.state import State, StatesGroup
from aiogram.types import (Message, CallbackQuery,
    InlineKeyboardMarkup, InlineKeyboardButton)
import db as dbm

load_dotenv()
TOKEN = os.environ["BOT_TOKEN"]
HOST_IDS = {int(x) for x in os.getenv("HOST_IDS","").split(",") if x.strip()}
DB_PATH = os.getenv("DB_PATH","case_platform.sqlite3")
FB_DAYS = int(os.getenv("FEEDBACK_DELAY_DAYS","7"))

bot = Bot(TOKEN)
dp = Dispatcher()
DB = None  # set in main()

def is_host(tg_id): return tg_id in HOST_IDS

class Intake(StatesGroup):
    waiting_text = State()
class Deliver(StatesGroup):
    waiting_body = State()

# ---------- УЧАСТНИК ----------
@dp.message(Command("start"))
async def start(m: Message):
    await dbm.get_or_create_user(DB, m.from_user.id, m.from_user.username, m.from_user.full_name)
    from faq import ONBOARDING
    kb = InlineKeyboardMarkup(inline_keyboard=[[
        InlineKeyboardButton(text="Оставить заявку", callback_data="intake")]])
    await m.answer(ONBOARDING, reply_markup=kb)

@dp.callback_query(F.data == "intake")
async def intake_start(c: CallbackQuery, state: FSMContext):
    await state.set_state(Intake.waiting_text)
    await c.message.answer("С чем пришёл? Опиши одним сообщением, один запрос.")
    await c.answer()

@dp.message(Intake.waiting_text)
async def intake_save(m: Message, state: FSMContext):
    user = await dbm.get_or_create_user(DB, m.from_user.id, m.from_user.username, m.from_user.full_name)
    await DB.execute(
        "INSERT INTO cases(participant_id,intake_text,status,created_at) VALUES(?,?,?,?)",
        (user["id"], m.text, "new", dbm.now()))
    await DB.commit()
    await state.clear()
    await m.answer("Заявка принята. Ведущий разберёт и вернётся с выдачей.")
    for hid in HOST_IDS:
        try:
            await bot.send_message(hid, f"Новая заявка от {m.from_user.full_name}:\n\n{m.text}")
        except Exception:
            pass

@dp.message(Command("mycases"))
async def mycases(m: Message):
    user = await dbm.get_or_create_user(DB, m.from_user.id, m.from_user.username, m.from_user.full_name)
    cur = await DB.execute("SELECT id,question,intake_text,status,moved FROM cases WHERE participant_id=? ORDER BY id DESC", (user["id"],))
    rows = await cur.fetchall()
    if not rows:
        return await m.answer("Пока нет случаев. Нажми /start чтобы оставить заявку.")
    lines = []
    for r in rows:
        title = r["question"] or r["intake_text"] or ""
        moved = "сдвинулось" if r["moved"] == 1 else ("не сдвинулось" if r["moved"] == 0 else "")
        lines.append(f"#{r['id']} [{r['status']}] {title[:60]} {moved}")
    await m.answer("Твои случаи:\n" + "\n".join(lines))

# ---------- ВЕДУЩИЙ ----------
@dp.message(Command("queue"))   # A3 табло
async def queue(m: Message):
    if not is_host(m.from_user.id):
        return
    cur = await DB.execute("SELECT status, COUNT(*) c FROM cases GROUP BY status")
    by = {r["status"]: r["c"] for r in await cur.fetchall()}
    cur = await DB.execute("SELECT COUNT(*) c FROM cases WHERE feedback_at IS NOT NULL")
    reached = (await cur.fetchone())["c"]
    cur = await DB.execute("SELECT COUNT(*) c FROM cases WHERE moved=1")
    moved = (await cur.fetchone())["c"]
    cur = await DB.execute("SELECT id,intake_text FROM cases WHERE status='new' ORDER BY id")
    new_cases = await cur.fetchall()
    txt = ["ТАБЛО",
           f"по статусам: {by}",
           f"дошли до фидбека: {reached}",
           f"сдвинулось: {moved}",
           "", "новые заявки:"]
    for r in new_cases:
        txt.append(f"#{r['id']} {(r['intake_text'] or '')[:60]}")
    txt.append("\nВыдать: /deliver <id>")
    await m.answer("\n".join(txt))

@dp.message(Command("deliver"))   # шаг 7, C3
async def deliver_start(m: Message, state: FSMContext):
    if not is_host(m.from_user.id):
        return
    parts = m.text.split()
    if len(parts) < 2:
        return await m.answer("Формат: /deliver <id случая>")
    await state.set_state(Deliver.waiting_body)
    await state.update_data(case_id=int(parts[1]))
    await m.answer("Пришли текст выдачи одним сообщением (план + разбор ошибок).")

@dp.message(Deliver.waiting_body)
async def deliver_save(m: Message, state: FSMContext):
    data = await state.get_data()
    case_id = data["case_id"]
    host = await dbm.get_or_create_user(DB, m.from_user.id, m.from_user.username, m.from_user.full_name)
    due = (dt.datetime.utcnow() + dt.timedelta(days=FB_DAYS)).isoformat()
    await DB.execute("INSERT INTO deliveries(case_id,body,links,created_at,host_id) VALUES(?,?,?,?,?)",
                     (case_id, m.text, json.dumps([]), dbm.now(), host["id"]))
    await DB.execute("UPDATE cases SET status='delivered', delivered_at=?, feedback_due_at=?, host_id=? WHERE id=?",
                     (dbm.now(), due, host["id"], case_id))
    await DB.execute("INSERT INTO reminders(case_id,kind,fire_at,status) VALUES(?,?,?,?)",
                     (case_id, "feedback_d7", due, "pending"))
    await DB.commit()
    await state.clear()
    # уведомить участника
    cur = await DB.execute("SELECT u.tg_id FROM cases c JOIN users u ON u.id=c.participant_id WHERE c.id=?", (case_id,))
    row = await cur.fetchone()
    if row:
        try:
            await bot.send_message(row["tg_id"], f"Твоя выдача по случаю #{case_id} готова:\n\n{m.text}")
        except Exception:
            pass
    await m.answer(f"Выдача сохранена, фидбек запланирован на +{FB_DAYS} дней.")

# ---------- ФИДБЕК (C4) ----------
def fb_kb(case_id):
    return InlineKeyboardMarkup(inline_keyboard=[[
        InlineKeyboardButton(text="Сделал", callback_data=f"fb:{case_id}:done"),
        InlineKeyboardButton(text="Частично", callback_data=f"fb:{case_id}:partial"),
        InlineKeyboardButton(text="Не сделал", callback_data=f"fb:{case_id}:not_done"),
    ]])

@dp.callback_query(F.data.startswith("fb:"))
async def feedback(c: CallbackQuery):
    _, cid, result = c.data.split(":")
    cid = int(cid)
    moved = 1 if result in ("done", "partial") else 0
    await DB.execute("INSERT INTO feedback(case_id,result,moved,created_at) VALUES(?,?,?,?)",
                     (cid, result, moved, dbm.now()))
    await DB.execute("UPDATE cases SET status='closed', feedback_at=?, moved=? WHERE id=?",
                     (dbm.now(), moved, cid))
    await DB.commit()
    await c.message.answer("Записал. Спасибо за ответ.")
    await c.answer()

# ---------- ПОЛЛЕР НАПОМИНАНИЙ (шаг 8) ----------
async def reminder_loop():
    while True:
        try:
            nowiso = dt.datetime.utcnow().isoformat()
            cur = await DB.execute(
                "SELECT r.id, r.case_id, u.tg_id FROM reminders r "
                "JOIN cases c ON c.id=r.case_id JOIN users u ON u.id=c.participant_id "
                "WHERE r.status='pending' AND r.fire_at<=?", (nowiso,))
            due = await cur.fetchall()
            for r in due:
                try:
                    await bot.send_message(r["tg_id"],
                        f"Прошла неделя по случаю #{r['case_id']}. Что получилось?",
                        reply_markup=fb_kb(r["case_id"]))
                    await DB.execute("UPDATE reminders SET status='sent', sent_at=? WHERE id=?",
                                     (dbm.now(), r["id"]))
                    await DB.execute("UPDATE cases SET status='feedback_pending' WHERE id=?", (r["case_id"],))
                    await DB.commit()
                except Exception:
                    pass
        except Exception:
            pass
        await asyncio.sleep(60)

async def main():
    global DB
    DB = await dbm.init(DB_PATH)
    asyncio.create_task(reminder_loop())
    await dp.start_polling(bot)

if __name__ == "__main__":
    asyncio.run(main())
```

Это рабочий скелет ядра «Приоритет» на боте: онбординг C6, заявка C1, карточка/список C5, выдача C3, фидбек C4 через 7 дней, табло A3 со счётом результата. Что дополнить локально (отдай своему Claude): сужение вопроса ведущим (A2, команда `/narrow`), отказ-с-вариантами, карточка одного случая `/case <id>`, ссылка на персональный канал в выдаче, пауза, редактирование. Модель и потоки под это уже заложены в схеме.

### 9.6 Бэкап (бесплатно)

Раз в день копируй файл БД. Простейший вариант — cron/launchd или строка при старте:

```bash
cp case_platform.sqlite3 "backups/case_$(date +%F).sqlite3"
```

Раз в неделю клади копию в приватный git-репозиторий или Google Drive. Проверяй раз в месяц, что копия открывается: архив выдач критичен.

---

## 10. Что нужно поднять тебе (для будущей платформы, не для v1)

Для локального бот-пилота нужен только бесплатный `BOT_TOKEN`. Всё ниже — потом, когда пилот докажет цикл:
- RU-VPS/облако и домен `.ru` на тебя (для веб-морды Mini App, доступной из РФ без VPN).
- Object storage под бэкапы + офлайн-копия.
- Платёжная ссылка (самозанятость).
- Проверка «открывается из РФ без VPN» смоук-тестом с РФ-устройства (это приёмочный шаг, не допущение).

Не мочь из облачной сессии: провижн облака, регистрация домена, токен бота, проверка РФ-доступа. Всё это делается на твоей стороне.

---

## 11. Журнал решений

- Знакомства только 18+, несовершеннолетние изолированы (иначе блок сторов и юр-риски). [этап 1]
- Наблюдение работодателей прозрачное и по согласию, не скрытое (GDPR/152-ФЗ). [этап 1]
- Гипотеза сменилась: удерживает живой человек, а не геймификация. XP/стрики/бейджи запрещены как антитезис. [этап 2]
- Продукт про метод, не про домен. Сущность одна: `Случай`. Столп (предпринимательство/трейдинг) не выбран, платформа переживает оба. [этап 3]
- Платформа нужна только на шагах 3, 7, 8. Остальное — живая работа. [NFR §1]
- v1 делаем бот-первым на long-polling: снимает деньги и RU-DPI разом. Веб Mini App позже. [решение 2026-08-22]
- Локальный бесплатный стек: бот на своём компе + SQLite + копия файла в бэкап. [решение 2026-08-22]
- Сначала цикл руками на 3 людях (форма + таблица + напоминалка), потом код. [NFR §5]

---

## 12. Грабли и тупики (не повторять)

- Облачная сессия Claude — удалённый Linux-контейнер, не твой Mac: пути `/Users/...` недоступны, локальные скиллы (`/handoff`, `/pack`, `/project-kickoff`, `/system-design` и т.д.) в ней отсутствуют, Obsidian MCP не подключён. Всё это работает только у тебя локально. Из облака артефакты отдаются файлами и пушем в git.
- GitHub MCP в облачной сессии не создаёт репозитории (403) и ограничен скоупом: репо создаётся вручную, добавляется в сессию, потом пуш. `gh` CLI в сессии нет.
- Cloudflare Workers / US-edge режется DPI, из РФ без VPN не открывается: на критическом пути не использовать. Для бота это неактуально (long-polling, исходящее соединение).
- `unzip` падает на кириллических именах: распаковка через Python `zipfile`.
- Экспорт `.dc.html` из Claude Design НЕ самодостаточен (React/Babel с unpkg + support.js): для деплоя брать standalone или пересобирать в один inline-HTML. [этап 1]
- Не смешивать данные прошлого продукта (Trade Therapy) и замеры чужой площадки: разные популяции (BRIEF §5, §12).
- BRIEF.md — контекст, не требования: зачёркнутое и снятое не воскрешать.

---

## 13. Открытые вопросы

Продуктовые (на стороне Никиты, не блокируют локальный старт кода):
- Столп: предпринимательство или трейдинг (влияет на то, кому предлагать, не на архитектуру).
- Цена (метод оказан бесплатно 4 раза, цена не подтверждена; проверенный потолок подписки 3000 рублей, разовый разбор 8000 рублей).
- Откуда первые 5–10 участников (офлайн-контур закрывается 05.09, замены нет). Это блокер запуска продукта, но не блокер написания кода.

Технические:
- Проверка «из РФ без VPN» для будущей веб-морды — смоук-тест с РФ-устройства.
- Postgres managed против SQLite+Litestream при переходе с пилота на платформу.
- Как создаётся персональный канал выдачи (руками ведущего или ботом).

---

## 14. Индекс всех документов проекта

Требования (этап 3, источник истины у тебя): `PLATFORM_NFR.md`, `WORK_UNIT.md`, `MAP.md`, `BRIEF.md`.
Систем-дизайн: `docs/SYSTEM_DESIGN_case-platform.md` (ветка `system-design/case-platform`).
Этот transfer-файл: `docs/CONTEXT_TRANSFER_локальная-разработка.md` (та же ветка) плюс копия у тебя.
Артефакты этапа 1 (Красный кит): `krasny_kit.pdf`, `PROMPT__ClaudeDesign_krasny-kit.md/.docx`, `MVP__krasny-kit.md`, `mvp-spec.skill`, прототип `index.html` (обычный и Notion-стиль), `HANDOFF.md`.
Репозиторий: https://github.com/Egor-Nikolaev/krasny-kit

Как продолжить локально с этого файла: открой его у себя, дай прочитать локальному Claude Code вместе с `PLATFORM_NFR.md`, и попроси собрать `bot/` по разделу 9, затем расширять по разделу 9.5.
