# StreamRush — Railway Deployment

## Обязательные переменные окружения в Railway

| Переменная | Описание |
|---|---|
| `DATABASE_URL` | Строка подключения к PostgreSQL (Railway выставляет автоматически при добавлении Postgres) |
| `TELEGRAM_BOT_TOKEN` | Токен бота от @BotFather |
| `APP_URL` | Публичный URL приложения, например `https://streamrush.railway.app` |
| `BOT_USERNAME` | Юзернейм бота без @, например `StreamRushBot` |

## Деплой

1. Загрузи папку в GitHub репозиторий
2. В Railway: New Project → Deploy from GitHub repo
3. Добавь PostgreSQL: New → Database → Add PostgreSQL
4. Перейди в Variables, добавь `TELEGRAM_BOT_TOKEN`, `APP_URL`, `BOT_USERNAME`
5. После деплоя настрой webhook: POST `https://your-app.railway.app/api/payments/setup-webhook`

Таблицы создаются автоматически при первом запуске.
