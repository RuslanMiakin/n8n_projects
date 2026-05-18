# 📅 Telegram Booking Bot (n8n Workflow)

Автоматический Telegram-бот для бронирования слотов (даты и время) через Google Sheets + PostgreSQL + Google Calendar.

---

## 🚀 Возможности

- 🤖 Telegram бот с командами:
  - /start — выбор даты
  - /date — выбор времени
  - /book — бронирование
- 📊 Чтение слотов из Google Sheets
- 💾 Хранение брони в PostgreSQL
- 📅 Создание событий в Google Calendar
- 🔐 Защищённый webhook (secret token)
- ❌ Обработка ошибок и дублей

---

## 🏗 Архитектура

Webhook → Auth → Parse → Command Router → Booking Logic → Telegram

---

## ⚙️ Технологии

- n8n
- Telegram Bot API
- Google Sheets
- PostgreSQL
- Google Calendar

---

## 🔄 Workflow логика

### 1. Webhook
- Принимает события от Telegram
- Проверяет secret token

### 2. Парсинг
- Извлекает:
  - chat_id
  - текст команды

---

### 3. Команды

#### /start
- Показывает доступные даты

#### /date YYYY-MM-DD
- Показывает доступные слоты на дату

#### /book YYYY-MM-DD HH:mm
- Создаёт бронь

---

### 4. Бронирование

- Проверка:
  - слот не занят
- Если свободен:
  - запись в PostgreSQL
  - обновление Google Sheets (BRONED)
  - создание события в Google Calendar
  - ответ пользователю

- Если занят:
  - сообщение об ошибке

---

## 🗄 Структура БД

Таблица: bookings

- slot_time (datetime)
- user_id
- status
- created_at

---

## 📊 Google Sheets

Колонки:

- Date
- time
- status
- System (уникальный ключ)

---

## 🔐 ENV переменные

```env
# Telegram
TELEGRAM_BOT_TOKEN=
TELEGRAM_WEBHOOK_SECRET=

# Google
GOOGLE_SHEETS_DOCUMENT_ID=
GOOGLE_SHEETS_GID=
GOOGLE_CALENDAR_ID=

# Credentials IDs
N8N_GOOGLE_API_CRED_ID=
N8N_GOOGLE_CALENDAR_CRED_ID=
N8N_POSTGRES_CRED_ID=

# Optional
http_proxy=
KWORK_HTTP_PROXY=
```

---

## 🛠 Как запустить

1. Импортируй workflow в n8n
2. Настрой credentials:
   - Google Sheets
   - Google Calendar
   - PostgreSQL
3. Установи webhook в Telegram
4. Добавь ENV переменные
5. Активируй workflow

---

## 📬 Результат

Telegram бот для записи на слоты (даты/время) с календарём 📅
