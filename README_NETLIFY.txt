NETLIFY DEPLOY (Flask via Netlify Functions)

ВАЖНО:
- Netlify НЕ держит постоянный сервер (gunicorn). Тут запуск идет через serverless function.
- Локальная SQLite на Netlify хранится только во временной папке /tmp и СБРАСЫВАЕТСЯ при перезапуске/скейле.
  Если нужно 100% сохранение навсегда — используй внешнюю БД (Postgres/Supabase/Railway).

ШАГИ:
1) Загрузи проект на GitHub.
2) Netlify -> Add new site -> Import from Git.
3) Build command: (пусто)
4) Publish directory: (пусто)
5) Environment variables (Site settings -> Environment variables):
   - APP_SECRET = любой длинный секрет
   - ADMIN_LOGIN = BOSS
   - ADMIN_PASSWORD = твой_пароль
   (DB_PATH можно не ставить — на Netlify будет /tmp/app.db)

6) Deploy.

Если хочешь сохранение данных — скажи, подключим Postgres (Railway/Supabase) и переделаем под него.
