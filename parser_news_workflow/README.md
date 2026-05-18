# 🧠 AI News → Telegram (n8n Workflow)

Автоматический пайплайн для сбора AI/Tech новостей, генерации контента через LLM и публикации в Telegram.

---

## 🚀 Возможности

- 📡 Парсинг RSS (Planet AI, InfoQ, The Verge)
- 🧹 Нормализация данных
- 💾 Сохранение в PostgreSQL
- 🤖 Генерация постов через OpenAI
- 🖼️ Генерация мем-картинок (если нет изображения)
- ☁️ Загрузка в Supabase Storage
- 📲 Автопостинг в Telegram

---

## 🏗 Архитектура

RSS → Normalize → Postgres → LLM → Image → Storage → Telegram

---

## ⚙️ Технологии

- n8n
- OpenAI (LLM + Image)
- PostgreSQL
- Supabase
- Telegram Bot API

---

## 🔄 Workflow этапы

### 1. Сбор новостей
- RSS читается каждые **50 минут**

### 2. Обработка
- Проверка:
  - не FINAL
  - есть текст
- Генерация поста через LLM

### 3. Генерация контента

LLM возвращает JSON:

[
  {
    "external_id": "id",
    "title": "Заголовок",
    "text": "Текст поста"
  }
]

### 4. Картинка
- Генерируется, если отсутствует

### 5. Хранение
- Upload в Supabase
- Сохранение URL в БД

### 6. Публикация
- Telegram (photo + caption)

---

## 🧪 Триггеры

| Интервал | Действие |
|--------|--------|
| 50 мин | Парсинг RSS |
| 3 часа | Обработка LLM |
| 5 мин | Публикация |

---

## 🔐 ENV переменные

# RSS
NEWS_RSS_PLANET_AI=
NEWS_RSS_INFOQ=
NEWS_RSS_VERGE=

# Supabase
SUPABASE_URL=
SUPABASE_SERVICE_KEY=
SUPABASE_STORAGE_BUCKET=news_images

# Telegram
TELEGRAM_BOT_TOKEN=
NEWS_TELEGRAM_CHAT_ID=

# Optional
KWORK_HTTP_PROXY=

---

## 🗄 Структура БД

Таблица: news_items

Основные поля:

- external_id
- title
- raw_text
- processed_text
- image_url
- status
- created_at
- updated_at

---

## 📊 Статусы

- created — новость добавлена  
- model_text_success — текст сгенерирован  
- model_image_created — картинка создана  
- FINAL — опубликовано  

---

## 🛠 Как запустить

1. Импортируй workflow в n8n
2. Настрой credentials:
   - PostgreSQL
   - OpenAI
3. Добавь ENV переменные
4. Активируй workflow

---

## 📬 Результат

Автоматический Telegram канал с AI новостями + мемами 🚀
