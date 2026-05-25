# Effective Mobile — DevOps Test Assignment

## Запуск

```bash
docker compose up -d --build
```

## Проверка

```bash
curl http://localhost
# Hello from Effective Mobile!
```

## Остановка

```bash
docker compose down
```

## Архитектура

```
Client
  │
  ▼ :80
┌─────────────────────┐
│  nginx (em-nginx)   │  ← публичный вход, порт 80 проброшен на хост
└─────────────────────┘
  │ proxy_pass :8080
  ▼ (internal network)
┌─────────────────────┐
│ backend (em-backend)│  ← Python http.server, порт наружу не открыт
└─────────────────────┘
```

Nginx принимает HTTP-запросы на порт 80 и проксирует их на backend-сервис внутри изолированной docker-сети `internal`. Backend слушает порт 8080, но **не публикует** его на хост — доступ только через nginx.

## Технологии

- Python 3.12-alpine — backend (http.server)
- nginx 1.27-alpine — reverse proxy
- Docker / Docker Compose
