# Kwork — мониторинг проектов (n8n)

Workflow для автоматического опроса новых проектов на [Kwork](https://kwork.ru) и уведомлений в Telegram.

**Файл экспорта:** [`monitoring_kwork_worflow.json`](./monitoring_kwork_worflow.json)

## Что делает

1. **Каждые ~50 мин** — запрос проектов по API Kwork (с фильтрами), сохранение новых в PostgreSQL (`marketplace_listings`).
2. **Кэш токена** — сессия в таблице `kwork_tokens`; при истечении — `signIn` и запись нового токена.
3. **Каждые ~5 мин** — выборка записей без Telegram, отправка в чат, пометка `tg_posted = true`.

Дедупликация «на лету» — через `workflow static data` (уже виденные `project id` в рамках инстанса n8n).

## Требования

- n8n (self-hosted или cloud с доступом к Environment variables)
- PostgreSQL с таблицами:
  - `kwork_tokens` (`token`, `expires_at`, `created_at`, …)
  - `marketplace_listings` (`external_id`, `title`, `price`, `tg_posted`, …)
- Доступ к `api.kwork.ru` (при необходимости — HTTP-прокси)
- Telegram-бот и chat id

## Установка

1. Импортировать `monitoring_kwork_worflow.json` в n8n (**Workflows → Import from file**).
2. Задать переменные окружения (см. [`.env.example`](./.env.example)) в **Settings → Environment** или в `.env` на сервере n8n.
3. В UI перепривязать credential **Postgres account** на всех Postgres-нодах, если id в JSON не совпадает с вашим инстансом.
4. Активировать workflow.

## Переменные окружения

| Переменная | Обязательно | Описание |
|------------|-------------|----------|
| `KWORK_LOGIN` | да | Логин Kwork |
| `KWORK_PASSWORD` | да | Пароль |
| `KWORK_API_BASIC` | да | Base64 от `mobile_api:SECRET` (без префикса `Basic `) |
| `TELEGRAM_BOT_TOKEN` | да | Токен бота |
| `TELEGRAM_CHAT_ID` | да | ID чата/группы |
| `KWORK_HTTP_PROXY` | нет | Прокси для Kwork/Telegram (`http://user:pass@host:port`) |
| `http_proxy` | нет | Общий прокси (fallback) |
| `KWORK_CATEGORIES` | нет | ID категорий через запятую (по умолчанию `37,38,41`) |
| `KWORK_PRICE_FROM` | нет | Мин. цена (по умолчанию `10000`) |
| `KWORK_PRICE_TO` | нет | Макс. цена |
| `KWORK_HIRING_FROM` | нет | Мин. % найма исполнителя |
| `KWORK_MAX_OFFERS` | нет | Макс. откликов (по умолчанию `5`) |
| `KWORK_PAGE` | нет | Страница API (по умолчанию `1`) |

`KWORK_API_BASIC`:

```bash
echo -n 'mobile_api:ВАШ_СЕКРЕТ' | base64
```

## Схема потока

```
[50 мин] → Настройки → токен из БД → жив? ─┬─ да  → Kwork: проекты → новые → INSERT
                                          └─ нет → signIn → сохранить токен ─┘

[5 мин] → SELECT (tg_posted=false) → текст → Telegram → UPDATE tg_posted
```

## Безопасность

- Секреты **не хранятся** в JSON workflow — только `$env.*`.
- Не коммитьте `.env` с реальными значениями (см. `.gitignore` в корне `n8n_workspaces`).
- После утечки старого экспорта смените пароль Kwork, токен бота и ключи прокси.

## Ручной запуск

Нода **Запуск вручную** — тот же путь, что и по расписанию 50 мин (без ветки Telegram).

## Устранение неполадок

| Симптом | Проверить |
|---------|-----------|
| `signIn не вернул token` | `KWORK_LOGIN` / `KWORK_PASSWORD`, прокси |
| 401 / 403 Kwork API | `KWORK_API_BASIC`, актуальность mobile API secret |
| `TELEGRAM_CHAT_ID не задан` | переменная в Environment |
| Postgres error | credential, миграции таблиц |
| Дубликаты в TG | `tg_posted`, ветка «5 минут» активна |

## Лицензия / использование

Приватный workflow; распространение — на ваше усмотрение.
