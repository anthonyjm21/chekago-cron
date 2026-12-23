# chekago-cron

Cron externo de la API de ChekaGo (GitHub Actions; repo público = minutos ilimitados).

- `cron.yml`: `POST /internal/tick` cada 10 min (06:00–21:59 Lima) y `POST /internal/maintenance` a las 03:00 Lima.
- `keepalive.yml`: vuelve a habilitar los horarios cada mes (GitHub los apaga tras 60 días sin actividad).

El token va en el secreto `INTERNAL_CRON_TOKEN` (el mismo valor que en Render). Nada secreto en este repo.
Ejecutar a mano: Actions → ChekaGo cron → Run workflow.
