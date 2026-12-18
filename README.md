Будуємо систему аналізу логів і створення jira issue.
Система складається з декількох сервісів
Сервіси:

1. ../jira-loki - конфігурація grafana loki
2. ../money-tracker - пет-проект
3. ../error-analyzer - аналізує логи і створює jira issue

## NGINX gateway

Gateway запускається у Docker та публікує HTTP-порт `80`:

- `/healthz` — health check самого gateway;
- `/api/*` — Money Tracker API на host-порті `3001`;
- решта запитів — Money Tracker web на host-порті `3000`.

Запуск через Docker Compose:

```bash
docker compose up -d
```

Змінити зовнішній HTTP-порт можна через `GATEWAY_HTTP_PORT`, наприклад:

```bash
GATEWAY_HTTP_PORT=8080 docker compose up -d
```

Конфігурація розрахована на Linux Docker host і використовує
`host.docker.internal:host-gateway`, щоб gateway-контейнер міг звертатися до
застосунків, опублікованих на host-портах `3000` і `3001`.
