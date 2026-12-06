# Быстрый старт

Установка из релизного архива: Rust toolchain и исходники не нужны. Требуется только Docker с Compose.

> **Внимание**
>
> Стабильных релизов пока нет. Пока не вышел первый релиз `v*.*.*`, скачивать нечего: нужные файлы лежат в репозитории (`deploy/docker-compose.yml`, `deploy/.env.example` и `deploy/nginx/`), а образы являются сборками для разработки (`:dev`, `:sha-<short sha>`).

## 1-3. Установите и запустите

Скачивание релизного архива, настройка `.env` и запуск `docker compose up -d` описаны на одной странице: [Установка через Docker Compose](install-docker-compose). Каждая переменная описана в разделе [Переменные окружения](configure-environment).

## 4. Направьте трафик

Направьте домены подписки в Nginx на порт `3020` и откройте API управления по HTTPS. См. [интеграцию с Remnawave](integrate-remnawave) и [TLS](integrate-tls).

## 5. Заблокируйте устройство

```bash
curl -X POST https://gateway-api.example.com/api/v1/devices/block \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"shortId":"synthetic123","hwid":"synthetic-device-01","reason":"internal only","expiresAt":null}'
```

Устройство увидит заглушку после следующего обновления подписки. См. [API](api).

> **Примечание**
>
> Удалите `MANAGEMENT_API_TOKEN` из `.env` после запуска шлюза: он нужен только для инициализации пустой установки. См. [Аутентификация](api-authentication).

