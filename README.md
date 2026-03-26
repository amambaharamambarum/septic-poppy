# Effective Mobile Web Application

Простое веб-приложение с Python backend и Nginx reverse proxy.

## Архитектура

```
┌─────────┐    ┌──────────────┐    ┌───────────────┐
│ Client  │───▶│   nginx :80  │───▶│ backend :8080 │
└─────────┘    └──────────────┘    └───────────────┘
```

- **nginx**: Reverse proxy, принимает HTTP-запросы на порту 80
- **backend**: Python HTTP-сервер, слушает порт 8080 (доступен только внутри Docker-сети)

## Запуск

```bash
docker-compose up -d --build
```

## Проверка

```bash
curl http://localhost
```

Ожидаемый ответ:
```
Hello from Effective Mobile!
```

## Остановка

```bash
docker-compose down
```

## Технологии

- Python 3.11
- Nginx
- Docker / Docker Compose
