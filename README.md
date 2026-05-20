# DevOps test task: trusted X-Forwarded-For chain through nginx reverse proxies

Стенд показывает работу цепочки из трех nginx reverse proxy и приложения, которое выводит полученный `X-Forwarded-For`.

## Идея решения

Клиентский `X-Forwarded-For` не используется и не прокидывается дальше как источник истины.

Каждый nginx формирует цепочку из:

1. доверенного внутреннего заголовка `X-Internal-Forwarded-For`, если запрос уже прошел через предыдущий nginx;
2. текущего `$remote_addr`.

Наружу и в приложение отправляется только заново сформированный `X-Forwarded-For`.

## Схема

- `nginx1`: внешний порт `8081`, IP в docker-сети `172.28.0.11`
- `nginx2`: внешний порт `8082`, IP в docker-сети `172.28.0.12`
- `nginx3`: внешний порт `8083`, IP в docker-сети `172.28.0.13`
- `app`: внутренний HTTP-сервер, IP в docker-сети `172.28.0.100`

Поддерживаемые маршруты:

- `localhost:8081/` -> `nginx1` -> `app`
- `localhost:8082/` -> `nginx2` -> `app`
- `localhost:8083/` -> `nginx3` -> `app`
- `localhost:8081/to-nginx2/` -> `nginx1` -> `nginx2` -> `app`
- `localhost:8082/to-nginx3/` -> `nginx2` -> `nginx3` -> `app`
- `localhost:8081/to-nginx2/to-nginx3/` -> `nginx1` -> `nginx2` -> `nginx3` -> `app`

## Запуск

```bash
docker compose up --build -d
```

Проверка контейнеров:

```bash
docker compose ps
```

Остановка:

```bash
docker compose down -v
```

## Протокол тестирования

Во всех примерах ниже первый IP в `X-Forwarded-For` — IP клиента с точки зрения первого nginx. При запуске через Docker Desktop/WSL/Linux это может быть IP docker gateway, например `172.28.0.1` или похожий адрес.

### 1. Запрос через nginx1 напрямую в приложение

```bash
curl -s http://localhost:8081/ | jq
```

Ожидаемо: `x_forwarded_for` содержит только IP клиента.

Пример:

```json
{
  "path": "/",
  "x_forwarded_for": "172.28.0.1",
  "remote_addr": "172.28.0.11"
}
```

### 2. Запрос через nginx2 напрямую в приложение

```bash
curl -s http://localhost:8082/ | jq
```

Ожидаемо: `x_forwarded_for` содержит только IP клиента.

### 3. Запрос через nginx3 напрямую в приложение

```bash
curl -s http://localhost:8083/ | jq
```

Ожидаемо: `x_forwarded_for` содержит только IP клиента.

### 4. Цепочка nginx1 -> nginx2 -> приложение

```bash
curl -s http://localhost:8081/to-nginx2/ | jq
```

Ожидаемо: `x_forwarded_for` содержит IP клиента и IP `nginx1`.

Пример:

```json
{
  "path": "/",
  "x_forwarded_for": "172.28.0.1, 172.28.0.11",
  "remote_addr": "172.28.0.12"
}
```

### 5. Цепочка nginx2 -> nginx3 -> приложение

```bash
curl -s http://localhost:8082/to-nginx3/ | jq
```

Ожидаемо: `x_forwarded_for` содержит IP клиента и IP `nginx2`.

Пример:

```json
{
  "path": "/",
  "x_forwarded_for": "172.28.0.1, 172.28.0.12",
  "remote_addr": "172.28.0.13"
}
```

### 6. Полная цепочка nginx1 -> nginx2 -> nginx3 -> приложение

```bash
curl -s http://localhost:8081/to-nginx2/to-nginx3/ | jq
```

Ожидаемо: `x_forwarded_for` содержит IP клиента, IP `nginx1`, IP `nginx2`.

Пример:

```json
{
  "path": "/",
  "x_forwarded_for": "172.28.0.1, 172.28.0.11, 172.28.0.12",
  "remote_addr": "172.28.0.13"
}
```

### 7. Защита от подставленного клиентом X-Forwarded-For

```bash
curl -s -H 'X-Forwarded-For: 1.1.1.1, 2.2.2.2' http://localhost:8081/to-nginx2/to-nginx3/ | jq
```

Ожидаемо: в ответе нет `1.1.1.1` и `2.2.2.2`.

Пример:

```json
{
  "path": "/",
  "x_forwarded_for": "172.28.0.1, 172.28.0.11, 172.28.0.12",
  "remote_addr": "172.28.0.13"
}
```

### 8. Дополнительная проверка через grep

```bash
curl -s -H 'X-Forwarded-For: 1.1.1.1, 2.2.2.2' http://localhost:8081/to-nginx2/to-nginx3/ | grep -E '1\.1\.1\.1|2\.2\.2\.2' || echo 'OK: spoofed XFF ignored'
```

Ожидаемо:

```text
OK: spoofed XFF ignored
```

## Примерное чистое время выполнения

Около 2 часов: подготовка docker-compose, nginx-конфигов, приложения и ручная проверка curl-командами.
