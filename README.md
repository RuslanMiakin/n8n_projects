# n8n workflows

Экспорты workflow для импорта в n8n. Секреты — только через переменные окружения (`$env.*`), не в JSON.

## Kwork — мониторинг проектов

Файл: `Kwork — мониторинг проектов(2).json`

1. Импорт в n8n.
2. Задать переменные из `kwork-monitoring.env.example` (Settings → Environment или `.env` на сервере).
3. Убедиться, что credential **Postgres account** существует (id в JSON должен совпасть с вашим инстансом, иначе перепривязать узлы Postgres в UI).

Два расписания: опрос Kwork (~50 мин), отправка в Telegram (~5 мин).

## parser_news_workflow

Файл: `parser_news_workflow.json`

Три ветки: сбор RSS (50 мин) → LLM + картинка (3 ч) → Telegram (5 мин).

1. Импорт в n8n.
2. Переменные из `parser-news.env.example`.
3. Credentials **Postgres account** и **OpenAI account** — в UI n8n (не в JSON).

После импорта проверьте, что id credentials совпадают с вашим инстансом.

## tg_calendar_workflow_AUTH

Файл: `workspace.json`

Telegram-бот записи на слоты: Google Sheets + Postgres + Calendar.

1. Импорт в n8n.
2. Переменные из `tg-calendar.env.example`.
3. Webhook Telegram: `https://<n8n>/webhook/tg-calendar` (или `TG_CALENDAR_WEBHOOK_PATH`).

Уже был на `$env` — добавлены понятные имена нод, алиасы `TELEGRAM_*`, исправлен лог ошибок в Postgres.
