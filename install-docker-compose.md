# Установка через Docker Compose

Шлюз ставится как отдельный Compose-стек (шлюз, PostgreSQL, Valkey) рядом с Remnawave и подключается к сети Remnawave, чтобы ходить в Subscription Page. Нужен только Docker с Compose.

## Установка скриптом

Самый короткий путь: скрипт `install.sh` готовит каталог с Compose-стеком, `.env` и конфигом Nginx для домена API управления. Сертификат для домена скрипт ищет на сервере и, если не нашёл, предлагает выпустить его (Let's Encrypt, certbot). Если Nginx Remnawave настроен по частой схеме [`upstream json`](#вариант-upstream-json), скрипт готовит его изменение и **только после подтверждения** запускает шлюз и переключает Nginx на него, предварительно сохранив копию конфига (см. [Переключение Nginx скриптом](#переключение-nginx-скриптом)). Без подтверждения ничего не запускается и Nginx не меняется.

> **Внимание**
>
> Стабильных релизов пока нет. До первого релиза скрипт сам переключается на сборку `:dev` (только для тестирования) и громко об этом предупреждает. Скачайте его из ветки `dev`.

Сначала скачайте и прочитайте скрипт, затем запустите:

```bash
curl -fsSLO https://raw.githubusercontent.com/tr1gl1de/remnawave-subscription-gateway/dev/deploy/install.sh
less install.sh
sudo bash install.sh
```

После первого релиза скрипт берётся по адресу `https://github.com/tr1gl1de/remnawave-subscription-gateway/releases/latest/download/install.sh` (он входит в `SHA256SUMS` релиза). Скрипт спросит только домен API управления; всё остальное определяется автоматически. Без вопросов: `sudo bash install.sh --api-domain gateway-api.example.com --yes`. Вывод скрипта выбирается на русском или английском (`--lang`), в терминале он цветной; `NO_COLOR` и `--no-color` цвета отключают, а в логах и пайпах их нет никогда.

### Параметры

| Параметр | По умолчанию | Назначение |
|---|---|---|
| `--api-domain` | спрашивается | Домен API управления (например `gateway-api.example.com`), строгая проверка формата. |
| `--dir` | `/opt/subscription-gateway` | Каталог установки. Если он существует и не пуст, нужен `--force`. |
| `--channel release\|dev` | `release` | Файлы последнего релиза с проверкой `SHA256SUMS`. Если релиза ещё нет, автоматический переход на `dev` (только для тестирования). Явный `--channel release` не переходит на `dev`. |
| `--version X.Y.Z` | последний | Конкретный релиз. |
| `--remnawave-dir` | `/opt/remnawave`, если там есть `.env` | Откуда читать `CUSTOM_SUB_PREFIX` и искать сертификаты. |
| `--fail-closed` | выключено | `FAIL_OPEN_ENABLED=false`, см. [Политика при сбоях](configure-outage-policy). |
| `--force` | выключено | Переустановка в существующий каталог: compose-файл и конфиг Nginx перезаписываются, **`.env` никогда не перезаписывается**. |
| `--dry-run` | выключено | Только показать, что было бы сделано. |
| `--issue-cert` / `--no-issue-cert` | спрашивается | Выпустить сертификат Let's Encrypt для домена без вопроса / никогда не предлагать. С `--yes` выпуск идёт только с `--issue-cert`. |
| `--email` | спрашивается | E-mail для certbot. Пустой ответ с подтверждением даёт `--register-unsafely-without-email`. |
| `--webroot PATH` | нет | Выпуск через `certbot --webroot`; ваш Nginx должен отдавать `/.well-known/acme-challenge/` из `PATH`. Без него используется `--standalone` при свободном порте 80. |
| `--staging` | выключено | Тестовый CA Let's Encrypt (сертификат не доверенный). |
| `--lang ru\|en` | выбор при старте | Язык вывода. В терминале скрипт сначала предлагает `1) Русский  2) English` (по умолчанию по локали, Enter принимает), без терминала берёт язык локали молча. |
| `--no-color` | выключено | Вывод без цветов. Цвета включаются только в терминале и отключаются переменной `NO_COLOR` и `TERM=dumb`. |
| `--upgrade` | выключено | Обновить существующую установку из `--dir` (нужны `docker-compose.yml` и `.env`): резервные копии `docker-compose.yml`, `.env` и `nginx/gateway-api.conf` с суффиксом `.bak-<UTC-время>`, новый `docker-compose.yml`, в `.env` меняется только `GATEWAY_IMAGE`, недостающие ключи из нового `.env.example` дописываются с комментарием `# added by install.sh --upgrade`. Домен не спрашивается, ничего не запускается и не перезапускается. Работает с `--version`, `--channel`, `--dir`, `--force`, `--dry-run`; `dev` только явным `--channel dev` (автоматического перехода нет). Если образ уже целевой, ничего не меняется (кроме `--force`). Не сочетается с `--api-domain`, `--issue-cert`, `--fail-closed`, `--switch-nginx`, `--rollback-nginx`; Nginx при обновлении не трогается. Подробности: [Обновление скриптом](operate-upgrades#обновление-скриптом). |
| `--switch-nginx` | спрашивается | Переключить Nginx Remnawave на шлюз (только вариант `upstream json`). В терминале скрипт всё равно показывает разницу и спрашивает; без терминала (`--yes`, cron, пайп) переключение идёт **только** с этим флагом. На существующей установке без `--api-domain` выполняет только шаг Nginx (как `--upgrade`, домен берётся из `MANAGEMENT_TRUSTED_HOSTS`). См. [Переключение Nginx скриптом](#переключение-nginx-скриптом). |
| `--no-switch-nginx` | выключено | Не задавать вопрос о переключении: изменения только подготавливаются в `nginx/remnawave-nginx.conf.gateway` и `nginx/remnawave-nginx.diff`. |
| `--rollback-nginx` | выключено | Вернуть конфиг Nginx Remnawave, который был до первого переключения скриптом: показывает разницу, спрашивает (без терминала нужен `--yes`), восстанавливает файл на месте, `nginx -t`, перезагрузка Nginx. Шлюз не останавливается. Работает с `--dir` и `--dry-run`. |
| `--yes` | выключено | Без вопросов: значения по умолчанию, ошибка, если не указан домен. |

### Что делает скрипт

- Проверяет Docker, `docker compose` v2, `curl`, `openssl`, `sha256sum`.
- Скачивает `docker-compose.yml` и `.env.example`, создаёт `.env` (права 600, каталог 700) со случайным `POSTGRES_PASSWORD`, доменом в `MANAGEMENT_TRUSTED_HOSTS` и закреплённым образом.
- Определяет сеть `remnawave-network`, контейнер `*subscription-page*` (адрес и порт) и `CUSTOM_SUB_PREFIX` из `.env` Remnawave. Если вариантов несколько (контейнеры, сертификаты), в терминале показывает нумерованный выбор, Enter принимает лучший.
- Пишет `nginx/gateway-api.conf`: сервер домена управления (только `/api/v1/`, `limit_req`, проксирование на `127.0.0.1:3021`, остальное `404`).
- Проверяет `docker compose config -q`.
- Находит конфиг Nginx Remnawave и, если он в варианте `upstream json`, готовит его изменение и спрашивает, применить ли его сейчас ([Переключение Nginx скриптом](#переключение-nginx-скриптом)).
- Выводит следующие шаги: сертификат (если не найден), запуск шлюза, переключение Nginx одной командой (если оно подготовлено, но не применено) или вручную (если конфиг не распознан), после переключения — проверку подписки и команду отката.

Чего скрипт **не делает**: не меняет файлы Remnawave, кроме конфига Nginx в распознанном варианте и только после подтверждения; не трогает Nginx другой структуры (для него печатается ссылка на [ручное переключение](#4-переключите-nginx-remnawave-на-шлюз), а эталонный блок API лежит в `nginx/gateway-api.conf`); не останавливает Nginx; не ставит пакеты.

### Переключение Nginx скриптом

Скрипт автоматизирует только [вариант `upstream json`](#вариант-upstream-json): в конфиге Nginx Remnawave есть `upstream json { server 127.0.0.1:3010; }`, а `location /` блока `server` подписок содержит `proxy_pass http://json;`, `proxy_read_timeout`, `proxy_intercept_errors on;` и `error_page ... @redirect;` ровно по одному разу. При любой другой структуре скрипт ничего не меняет и не пишет, а печатает причину и ссылку на [ручное переключение](#4-переключите-nginx-remnawave-на-шлюз). Он ничего не угадывает.

1. **Поиск.** Запущенный контейнер, в имени которого есть `nginx` и который монтирует файл в `/etc/nginx/conf.d/*.conf` или `/etc/nginx/nginx.conf` (`docker inspect`, раздел `Mounts`); запасной вариант — `<каталог Remnawave>/nginx.conf`, если его монтирует ровно один контейнер Nginx. Контейнер должен работать в сети хоста (`network_mode: host`), иначе `127.0.0.1` в upstream указывал бы внутрь контейнера, и автоматическое переключение не выполняется. Nginx, установленный прямо на хост (не в Docker), скрипт не переключает.
2. **Подготовка** (оригинал только читается). В каталоге установки появляются `nginx/remnawave-nginx.conf.gateway` (весь новый конфиг) и `nginx/remnawave-nginx.diff` (разница). Изменения те же, что в [варианте `upstream json`](#вариант-upstream-json): для fail-closed (`FAIL_OPEN_ENABLED=false`) нет `backup` и стоит `proxy_next_upstream off`. Блок `server` для API управления добавляется перед блоком с `default_server` (или в конец), только если для домена найден сертификат и он виден внутри контейнера Nginx через его монтирования (например, `/opt/remnawave/ssl` → `/etc/nginx/ssl`); если это тот же файл, что у домена подписок, его строки `ssl_*` копируются как есть. Иначе блок API не добавляется, скрипт предупреждает, и его остаётся добавить из `nginx/gateway-api.conf` вручную. Изменённые места помечены комментариями `# remnawave-subscription-gateway: …`: повторный запуск видит их и ничего не меняет.
3. **Вопрос.** В терминале скрипт показывает разницу и спрашивает `Переключить Nginx Remnawave на шлюз сейчас? [y/N]` (по умолчанию «нет»). Без терминала переключение идёт только с `--switch-nginx`; `--no-switch-nginx` пропускает вопрос.
4. **Шлюз должен быть готов**: `curl -fsS http://127.0.0.1:3021/readyz`. Если он не запущен, скрипт спрашивает `Запустить шлюз сейчас (docker compose up -d)? [Y/n]` и ждёт готовности до 60 секунд. Если шлюз так и не готов, Nginx не меняется.
5. **Сначала копия**: `<конфиг>.pre-gateway-<UTC-время>` (`cp -p`), путь записывается в `.nginx-backup` каталога установки. Если запись уже есть, откат по-прежнему ведёт к первой копии — конфигу до первого запуска скрипта.
6. **Замена на месте**: новый конфиг записывается в тот же файл (тот же inode, владелец и права; одиночный файл, смонтированный в контейнер, нельзя заменять переименованием).
7. **Проверка**: `docker exec <контейнер> nginx -t`. Если она не прошла, оригинал сразу возвращается из копии, Nginx не перезагружается, скрипт печатает вывод `nginx -t` и завершается с ошибкой. Если прошла — `nginx -s reload`.
8. В конце скрипт печатает команду проверки подписки через шлюз и команду отката.

Отложенное переключение и откат:

```bash
sudo bash install.sh --switch-nginx      # подготовить заново, показать разницу, спросить, переключить
sudo bash install.sh --rollback-nginx    # вернуть конфиг до первого переключения, nginx -t, reload
```

Обе команды принимают `--dir`, если установка не в `/opt/subscription-gateway`. Откат показывает разницу «сейчас → копия» и спрашивает подтверждение (без терминала нужен `--yes`); шлюз он не останавливает. Если `nginx -t` не проходит уже после восстановления (значит, сама копия не подходит текущему Nginx), скрипт громко сообщает об этом, оставляет файл восстановленным и Nginx не перезагружает. После успешного отката запись `.nginx-backup` переименовывается в `.nginx-backup.rolled-back-<время>`. `--upgrade` Nginx никогда не трогает.

### Поиск сертификата

Поиск только читает. Если установлен `certbot`, разбирается вывод `certbot certificates` (имя, домены, срок, пути); независимо от него просматриваются `/etc/letsencrypt/live/*/fullchain.pem` и типичные каталоги Remnawave (через `openssl x509 -ext subjectAltName -enddate`), поэтому работает и без certbot. Подходит сертификат с точным совпадением SAN или с `*.родитель`, закрывающим ровно одну метку (RFC 6125: `*.example.com` подходит `gateway-api.example.com`, но не `a.b.example.com`). Просроченные пропускаются, выбирается самый поздний срок. Найденные пути подставляются в `nginx/gateway-api.conf`; если сертификата нет и выпуск пропущен, там стоит `CHANGE_ME`, а скрипт печатает команду `certbot certonly`.

### Выпуск сертификата

Если подходящего сертификата нет, скрипт спросит `Выпустить сертификат Let's Encrypt для <домен>? [Y/n]` (только одиночный домен, HTTP-01; wildcard требует DNS-проверки и остаётся ручным: `certbot certonly --manual --preferred-challenges dns`). Перед выпуском проверяется, что домен резолвится в адрес этого сервера (`getent` и `ip addr`, без внешних сервисов); иначе предупреждение и вопрос с ответом «нет» по умолчанию. Если `certbot` не установлен, скрипт покажет команду установки (`apt`/`dnf`), но сам пакеты не ставит. Если порт 80 свободен, используется `--standalone`. Если он занят (например, Nginx Remnawave), скрипт ничего не останавливает: передайте `--webroot PATH` или выпустите сертификат вручную и запустите скрипт снова. Ключ нигде не выводится. После успеха в `nginx/gateway-api.conf` подставляются пути `/etc/letsencrypt/live/<домен>/`.

Дальше можно продолжить [ручной установкой](#готовый-docker-composeyml) или использовать то, что подготовил скрипт.

## Ручная установка

Есть два варианта:

- **[Готовый `docker-compose.yml`](#готовый-docker-composeyml)** — один файл, образ уже подставлен, `.env` не нужен. Скопируйте, замените пароль и домен, запустите, затем [переключите Nginx Remnawave](#4-переключите-nginx-remnawave-на-шлюз).
- **[Файлы релиза с `.env`](#файлы-релиза-с-env)** — compose-файл и `.env` из релиза, все настройки в `.env`. Удобнее для обновлений.

## Готовый `docker-compose.yml`

> **Внимание**
>
> Стабильных релизов пока нет, поэтому в примере стоит образ `:dev` — только для тестирования. После первого релиза в этом примере будет закреплён номер последней версии.

```yaml
# Remnawave Subscription Gateway: ready-to-copy, self-contained compose file (no .env needed).
#
# 1. Save as /opt/subscription-gateway/docker-compose.yml
# 2. Generate the database password (replaces both CHANGE_ME_DB_PASSWORD placeholders):
#      sed -i "s/CHANGE_ME_DB_PASSWORD/$(openssl rand -hex 32)/g" docker-compose.yml
# 3. Replace gateway-api.example.com with your management API domain and check the
#    Remnawave values marked "Remnawave" below.
# 4. docker compose up -d
#
# Pin a released version in production (the release checklist keeps this tag current).
# Never run `docker compose down -v` on an installation with data: it deletes the volumes.
# Every variable: docs/configure/environment.md

x-logging: &logging
  logging:
    driver: json-file
    options: {max-size: 20m, max-file: '3'}

services:
  gateway:
    image: ghcr.io/tr1gl1de/remnawave-subscription-gateway:0.1.0
    restart: unless-stopped
    <<: *logging
    environment:
      BIND_HOST: 0.0.0.0
      SUBSCRIPTION_PORT: 3020
      MANAGEMENT_PORT: 3021
      DATABASE_URL: postgresql://gateway:CHANGE_ME_DB_PASSWORD@postgres:5432/gateway
      REDIS_URL: redis://valkey:6379/0
      # Remnawave: the Subscription Page container on the Remnawave network.
      REMNAWAVE_SUBSCRIPTION_URL: http://remnawave-subscription-page:3010
      # Remnawave: the same value as CUSTOM_SUB_PREFIX, if you set one; empty otherwise.
      SUBSCRIPTION_PATH_PREFIX: ''
      # Host names Nginx uses for the management API (loopback is always allowed).
      MANAGEMENT_TRUSTED_HOSTS: gateway-api.example.com
      # true: proxy to Remnawave when storage is down; false: answer 503.
      FAIL_OPEN_ENABLED: 'true'
      AUTO_MIGRATE: 'true'
      LOG_LEVEL: info
    # Loopback only: Nginx on the host reaches these.
    ports: ['127.0.0.1:3020:3020', '127.0.0.1:3021:3021']
    networks: [gateway-private, remnawave-network]
    # No depends_on on purpose: the gateway serves (fail-open/closed) even when storage is down.
    healthcheck:
      test: ['CMD', 'curl', '-fsS', '-o', '/dev/null', 'http://127.0.0.1:3021/healthz']
      interval: 15s
      timeout: 3s
      retries: 3
      start_period: 20s

  postgres:
    image: postgres:18.6
    restart: unless-stopped
    <<: *logging
    environment:
      POSTGRES_USER: gateway
      POSTGRES_DB: gateway
      POSTGRES_PASSWORD: CHANGE_ME_DB_PASSWORD
      TZ: UTC
    volumes: [pg-data:/var/lib/postgresql]
    networks: [gateway-private]
    healthcheck:
      test: ['CMD', 'pg_isready', '-U', 'gateway', '-d', 'gateway']
      interval: 5s
      timeout: 3s
      retries: 5

  valkey:
    image: valkey/valkey:9.1.2-alpine
    restart: unless-stopped
    <<: *logging
    command: ['valkey-server', '--appendonly', 'yes', '--appendfsync', 'everysec', '--maxmemory', '64mb', '--maxmemory-policy', 'allkeys-lru']
    volumes: [valkey-data:/data]
    networks: [gateway-private]
    healthcheck:
      test: ['CMD', 'valkey-cli', 'ping']
      interval: 5s
      timeout: 3s
      retries: 5

networks:
  gateway-private: {internal: true}
  # Remnawave: the existing Remnawave network (check with `docker network ls`).
  remnawave-network:
    external: true
    name: remnawave-network

volumes:
  pg-data:
  valkey-data:
```

### 1. Сохраните файл и задайте пароль

```bash
mkdir -p /opt/subscription-gateway && cd /opt/subscription-gateway
curl -fsSL -o docker-compose.yml \
  https://raw.githubusercontent.com/tr1gl1de/remnawave-subscription-gateway/dev/deploy/docker-compose.example.yml
# Один и тот же случайный пароль подставится и в DATABASE_URL, и в POSTGRES_PASSWORD:
sed -i "s/CHANGE_ME_DB_PASSWORD/$(openssl rand -hex 32)/g" docker-compose.yml
chmod 600 docker-compose.yml
```

Или просто скопируйте файл выше в `/opt/subscription-gateway/docker-compose.yml` и выполните ту же команду `sed`.

### 2. Сверьте значения Remnawave

В файле строки, которые зависят от вашей установки Remnawave, помечены комментарием `Remnawave`:

| Параметр | Что указать | Как проверить |
|---|---|---|
| `REMNAWAVE_SUBSCRIPTION_URL` | адрес контейнера Subscription Page в сети Remnawave, обычно `http://remnawave-subscription-page:3010` | `docker ps --format '{{.Names}}' \| grep subscription` |
| `SUBSCRIPTION_PATH_PREFIX` | то же значение, что `CUSTOM_SUB_PREFIX` в `.env` Remnawave; пусто, если префикс не задан | `grep CUSTOM_SUB_PREFIX /opt/remnawave/.env` (путь к вашей установке) |
| `networks.remnawave-network.name` | имя Docker-сети Remnawave, обычно `remnawave-network` | `docker network ls \| grep remnawave` |
| `MANAGEMENT_TRUSTED_HOSTS` | ваш домен API управления вместо `gateway-api.example.com` | — |

`FAIL_OPEN_ENABLED` задаёт поведение при недоступном хранилище: `true` — проксировать в Remnawave, `false` — отвечать `503` (см. [Политика при сбоях](configure-outage-policy)). Остальные переменные можно добавить в `environment:`, они описаны в разделе [Переменные окружения](configure-environment).

### 3. Запустите и проверьте

```bash
cd /opt/subscription-gateway   # каталог шлюза
docker compose config -q && docker compose up -d
docker compose ps
curl -fsS http://127.0.0.1:3021/healthz     # liveness
curl -fsS http://127.0.0.1:3021/readyz      # JSON: schemaReady, managementReady
docker compose exec gateway gateway token:create   # токен API управления, показывается один раз
```

Миграции выполняются автоматически при старте. Никогда не выполняйте `docker compose down -v` на установке с данными: это удалит тома.

### 4. Переключите Nginx Remnawave на шлюз

Сам Remnawave (панель, ноды, Subscription Page) не меняется, адреса подписок у пользователей остаются прежними. Меняется только Nginx: домен подписок теперь проксируется в шлюз (`127.0.0.1:3020`), а Subscription Page остаётся запасным сервером.

**Какой файл менять.** Это `nginx.conf` вашей установки Remnawave, тот файл, который смонтирован в контейнер Nginx. В [эталонном примере](https://github.com/tr1gl1de/remnawave-subscription-gateway/tree/dev/examples/remnawave) он лежит рядом с `docker-compose.yml` Remnawave и подключён строкой `./nginx.conf:/etc/nginx/conf.d/default.conf:ro` в контейнер `remnawave-nginx`; каталог установки на вашем сервере в документации не фиксируется. Найти файл можно так (подставьте имя вашего контейнера Nginx, его видно в `docker ps`):

```bash
docker inspect <контейнер-nginx> --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{"\n"}}{{end}}'
```

В строке с `.../conf.d/default.conf` (или с вашим `nginx.conf`) слева стоит путь на сервере. Сначала сделайте резервную копию: `cp -a nginx.conf nginx.conf.pre-gateway`.

Если подписки в вашем `nginx.conf` идут через `upstream json { server 127.0.0.1:3010; }` (частая конфигурация Subscription Page), сразу переходите к [варианту с `upstream json`](#вариант-upstream-json) — там правки короче, и их может сделать [скрипт установки](#переключение-nginx-скриптом).

**Что изменить.** Ниже разница между типичным `nginx.conf` Remnawave и тем же файлом после подключения шлюза в режиме fail-open (красные строки `-` удаляются, зелёные `+` добавляются; номера строк у вас будут другими):

1. Upstream подписок: вместо одного `subscription_page` (`127.0.0.1:3010`) объявлен `subscription_gateway`: сначала шлюз `127.0.0.1:3020`, а Subscription Page (`3010`) оставлена запасным сервером (`backup`). Там же добавлены upstream `gateway_management` (порт управления `3021`) и зона `limit_req_zone gateway_api` для ограничения частоты запросов к API.
2. В `location /` домена подписок `proxy_pass` теперь указывает на `http://subscription_gateway`.
3. В том же `location` заданы короткие таймауты и `proxy_next_upstream error timeout` с двумя попытками (при сбое шлюза запрос уходит на запасной сервер), `proxy_intercept_errors` выключен, а перехват ошибок через `error_page ... @redirect` и сам `location @redirect` удалены: ответы шлюза должны доходить до клиента как есть.
4. В конце файла добавлен новый блок `server` для домена API управления (`gateway-api.example.com`): он отдаёт только `/api/v1/` и проксирует в `127.0.0.1:3021`. Замените домен и пути сертификата на свои.

```diff
--- a/nginx.conf
+++ b/nginx.conf
@@ -13,7 +13,13 @@
     "REPLACE_WITH_RANDOM_GATE" "panel_gate=REPLACE_WITH_RANDOM_GATE; Path=/; HttpOnly; Secure; SameSite=Strict; Max-Age=31536000";
 }
 upstream remnawave { server 127.0.0.1:3000; }
-upstream subscription_page { server 127.0.0.1:3010; keepalive 32; }
+upstream subscription_gateway {
+    server 127.0.0.1:3020 max_fails=1 fail_timeout=5s;
+    server 127.0.0.1:3010 backup;
+    keepalive 32;
+}
+upstream gateway_management { server 127.0.0.1:3021; keepalive 16; }
+limit_req_zone $binary_remote_addr zone=gateway_api:10m rate=20r/s;
 log_format subscription_safe '$remote_addr $request_method $status $request_time';
 server {
     listen 443 ssl;
@@ -60,7 +66,7 @@
     access_log /var/log/nginx/access.log subscription_safe;
     # Error logs may still contain request URI; restrict access and retention.
     location / {
-        proxy_pass http://subscription_page;
+        proxy_pass http://subscription_gateway;
         proxy_http_version 1.1;
         proxy_set_header Host $host;
         proxy_set_header Connection "";
@@ -69,10 +75,39 @@
         proxy_set_header X-Forwarded-Proto $scheme;
         proxy_set_header X-Forwarded-Host $host;
         proxy_set_header X-Forwarded-Port $server_port;
-        proxy_read_timeout 60s;
-        proxy_intercept_errors on;
-        error_page 400 404 500 502 @redirect;
+        proxy_connect_timeout 1s;
+        proxy_read_timeout 15s;
+        proxy_next_upstream error timeout;
+        proxy_next_upstream_tries 2;
+        proxy_intercept_errors off;
     }
-    location @redirect { return 444; }
 }
 server { listen 443 ssl default_server; server_name _; ssl_reject_handshake on; }
+
+server {
+    listen 443 ssl;
+    http2 on;
+    server_name gateway-api.example.com;
+    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
+    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
+    client_max_body_size 256k;
+    access_log /var/log/nginx/access.log subscription_safe;
+    location /api/v1/ {
+        # Optional: allow 203.0.113.10; deny all;
+        limit_req zone=gateway_api burst=40 nodelay;
+        limit_req_status 429;
+        proxy_pass http://gateway_management;
+        proxy_http_version 1.1;
+        proxy_set_header Host $host;
+        proxy_set_header Connection "";
+        proxy_set_header Authorization $http_authorization;
+        proxy_set_header X-Real-IP $remote_addr;
+        proxy_set_header X-Forwarded-For $remote_addr;
+        proxy_set_header X-Forwarded-Proto $scheme;
+        proxy_connect_timeout 2s;
+        proxy_read_timeout 10s;
+        proxy_intercept_errors off;
+        proxy_next_upstream off;
+    }
+    location / { return 404; }
+}
```

Для режима fail-closed (блокировки не обходятся) отличия такие: в `subscription_gateway` нет запасного сервера `127.0.0.1:3010`, а вместо `proxy_next_upstream error timeout` и `proxy_next_upstream_tries` стоит `proxy_next_upstream off`. Выбор режима и его связь с `FAIL_OPEN_ENABLED` описаны в [Политике при сбоях](configure-outage-policy).

<details><summary>Разница для режима fail-closed</summary>

```diff
--- a/nginx.conf
+++ b/nginx.conf
@@ -13,7 +13,12 @@
     "REPLACE_WITH_RANDOM_GATE" "panel_gate=REPLACE_WITH_RANDOM_GATE; Path=/; HttpOnly; Secure; SameSite=Strict; Max-Age=31536000";
 }
 upstream remnawave { server 127.0.0.1:3000; }
-upstream subscription_page { server 127.0.0.1:3010; keepalive 32; }
+upstream subscription_gateway {
+    server 127.0.0.1:3020 max_fails=1 fail_timeout=5s;
+    keepalive 32;
+}
+upstream gateway_management { server 127.0.0.1:3021; keepalive 16; }
+limit_req_zone $binary_remote_addr zone=gateway_api:10m rate=20r/s;
 log_format subscription_safe '$remote_addr $request_method $status $request_time';
 server {
     listen 443 ssl;
@@ -60,7 +65,7 @@
     access_log /var/log/nginx/access.log subscription_safe;
     # Error logs may still contain request URI; restrict access and retention.
     location / {
-        proxy_pass http://subscription_page;
+        proxy_pass http://subscription_gateway;
         proxy_http_version 1.1;
         proxy_set_header Host $host;
         proxy_set_header Connection "";
@@ -69,10 +74,38 @@
         proxy_set_header X-Forwarded-Proto $scheme;
         proxy_set_header X-Forwarded-Host $host;
         proxy_set_header X-Forwarded-Port $server_port;
-        proxy_read_timeout 60s;
-        proxy_intercept_errors on;
-        error_page 400 404 500 502 @redirect;
+        proxy_connect_timeout 1s;
+        proxy_read_timeout 15s;
+        proxy_next_upstream off;
+        proxy_intercept_errors off;
     }
-    location @redirect { return 444; }
 }
 server { listen 443 ssl default_server; server_name _; ssl_reject_handshake on; }
+
+server {
+    listen 443 ssl;
+    http2 on;
+    server_name gateway-api.example.com;
+    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
+    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
+    client_max_body_size 256k;
+    access_log /var/log/nginx/access.log subscription_safe;
+    location /api/v1/ {
+        # Optional: allow 203.0.113.10; deny all;
+        limit_req zone=gateway_api burst=40 nodelay;
+        limit_req_status 429;
+        proxy_pass http://gateway_management;
+        proxy_http_version 1.1;
+        proxy_set_header Host $host;
+        proxy_set_header Connection "";
+        proxy_set_header Authorization $http_authorization;
+        proxy_set_header X-Real-IP $remote_addr;
+        proxy_set_header X-Forwarded-For $remote_addr;
+        proxy_set_header X-Forwarded-Proto $scheme;
+        proxy_connect_timeout 2s;
+        proxy_read_timeout 10s;
+        proxy_intercept_errors off;
+        proxy_next_upstream off;
+    }
+    location / { return 404; }
+}
```

</details>

<details><summary>Полный nginx.conf после изменений (fail-open)</summary>

```nginx
server_names_hash_bucket_size 64;
ssl_protocols TLSv1.2 TLSv1.3;
gzip_vary on;
gzip_proxied any;
gzip_types application/json application/javascript text/plain text/css;
map $http_upgrade $connection_upgrade { default upgrade; "" close; }
# Illustrative access gate only, not a substitute for application authentication.
map $cookie_panel_gate $auth_cookie { default 0; "REPLACE_WITH_RANDOM_GATE" 1; }
map $arg_panel_gate $auth_query { default 0; "REPLACE_WITH_RANDOM_GATE" 1; }
map "$auth_cookie$auth_query" $authorized { default 0; ~1 1; }
map $arg_panel_gate $set_cookie_header {
    default "";
    "REPLACE_WITH_RANDOM_GATE" "panel_gate=REPLACE_WITH_RANDOM_GATE; Path=/; HttpOnly; Secure; SameSite=Strict; Max-Age=31536000";
}
upstream remnawave { server 127.0.0.1:3000; }
upstream subscription_gateway {
    server 127.0.0.1:3020 max_fails=1 fail_timeout=5s;
    server 127.0.0.1:3010 backup;
    keepalive 32;
}
upstream gateway_management { server 127.0.0.1:3021; keepalive 16; }
limit_req_zone $binary_remote_addr zone=gateway_api:10m rate=20r/s;
log_format subscription_safe '$remote_addr $request_method $status $request_time';
server {
    listen 443 ssl;
    http2 on;
    server_name panel.example.com;
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    access_log off;
    add_header Set-Cookie $set_cookie_header;
    location / {
        if ($authorized = 0) { return 444; }
        proxy_pass http://remnawave;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;
        proxy_read_timeout 60s;
    }
    location ^~ /oauth2/ {
        if ($arg_code = "") { return 444; }
        if ($arg_state = "") { return 444; }
        proxy_pass http://remnawave;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;
    }
}
server {
    listen 443 ssl;
    http2 on;
    server_name sub.example.com sub-alt.example.com;
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    gzip on;
    access_log /var/log/nginx/access.log subscription_safe;
    # Error logs may still contain request URI; restrict access and retention.
    location / {
        proxy_pass http://subscription_gateway;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header Connection "";
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;
        proxy_connect_timeout 1s;
        proxy_read_timeout 15s;
        proxy_next_upstream error timeout;
        proxy_next_upstream_tries 2;
        proxy_intercept_errors off;
    }
}
server { listen 443 ssl default_server; server_name _; ssl_reject_handshake on; }

server {
    listen 443 ssl;
    http2 on;
    server_name gateway-api.example.com;
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    client_max_body_size 256k;
    access_log /var/log/nginx/access.log subscription_safe;
    location /api/v1/ {
        # Optional: allow 203.0.113.10; deny all;
        limit_req zone=gateway_api burst=40 nodelay;
        limit_req_status 429;
        proxy_pass http://gateway_management;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header Connection "";
        proxy_set_header Authorization $http_authorization;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 2s;
        proxy_read_timeout 10s;
        proxy_intercept_errors off;
        proxy_next_upstream off;
    }
    location / { return 404; }
}
```

</details>

<details><summary>Полный nginx.conf после изменений (fail-closed)</summary>

```nginx
server_names_hash_bucket_size 64;
ssl_protocols TLSv1.2 TLSv1.3;
gzip_vary on;
gzip_proxied any;
gzip_types application/json application/javascript text/plain text/css;
map $http_upgrade $connection_upgrade { default upgrade; "" close; }
# Illustrative access gate only, not a substitute for application authentication.
map $cookie_panel_gate $auth_cookie { default 0; "REPLACE_WITH_RANDOM_GATE" 1; }
map $arg_panel_gate $auth_query { default 0; "REPLACE_WITH_RANDOM_GATE" 1; }
map "$auth_cookie$auth_query" $authorized { default 0; ~1 1; }
map $arg_panel_gate $set_cookie_header {
    default "";
    "REPLACE_WITH_RANDOM_GATE" "panel_gate=REPLACE_WITH_RANDOM_GATE; Path=/; HttpOnly; Secure; SameSite=Strict; Max-Age=31536000";
}
upstream remnawave { server 127.0.0.1:3000; }
upstream subscription_gateway {
    server 127.0.0.1:3020 max_fails=1 fail_timeout=5s;
    keepalive 32;
}
upstream gateway_management { server 127.0.0.1:3021; keepalive 16; }
limit_req_zone $binary_remote_addr zone=gateway_api:10m rate=20r/s;
log_format subscription_safe '$remote_addr $request_method $status $request_time';
server {
    listen 443 ssl;
    http2 on;
    server_name panel.example.com;
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    access_log off;
    add_header Set-Cookie $set_cookie_header;
    location / {
        if ($authorized = 0) { return 444; }
        proxy_pass http://remnawave;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;
        proxy_read_timeout 60s;
    }
    location ^~ /oauth2/ {
        if ($arg_code = "") { return 444; }
        if ($arg_state = "") { return 444; }
        proxy_pass http://remnawave;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;
    }
}
server {
    listen 443 ssl;
    http2 on;
    server_name sub.example.com sub-alt.example.com;
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    gzip on;
    access_log /var/log/nginx/access.log subscription_safe;
    # Error logs may still contain request URI; restrict access and retention.
    location / {
        proxy_pass http://subscription_gateway;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header Connection "";
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;
        proxy_connect_timeout 1s;
        proxy_read_timeout 15s;
        proxy_next_upstream off;
        proxy_intercept_errors off;
    }
}
server { listen 443 ssl default_server; server_name _; ssl_reject_handshake on; }

server {
    listen 443 ssl;
    http2 on;
    server_name gateway-api.example.com;
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    client_max_body_size 256k;
    access_log /var/log/nginx/access.log subscription_safe;
    location /api/v1/ {
        # Optional: allow 203.0.113.10; deny all;
        limit_req zone=gateway_api burst=40 nodelay;
        limit_req_status 429;
        proxy_pass http://gateway_management;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header Connection "";
        proxy_set_header Authorization $http_authorization;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 2s;
        proxy_read_timeout 10s;
        proxy_intercept_errors off;
        proxy_next_upstream off;
    }
    location / { return 404; }
}
```

</details>

#### Вариант: `upstream json`

Частая конфигурация Subscription Page: Nginx работает в сети хоста, а домен подписок проксируется в `upstream json`:

```nginx
upstream json {
    server 127.0.0.1:3010;
}
```

Эти правки скрипт установки умеет сделать сам: с копией оригинала, подтверждением, `nginx -t`, автоматическим возвратом при ошибке и командой отката (`sudo bash install.sh --switch-nginx`, подробнее в разделе [Переключение Nginx скриптом](#переключение-nginx-скриптом)). Ниже то же самое для ручного переключения.

Блок `server` домена подписок почти не меняется, правки в трёх местах (домены и пути сертификата ниже — примеры, подставьте свои). Строки `# remnawave-subscription-gateway: …` — комментарии-метки, по которым скрипт узнаёт уже применённое изменение; при ручной правке их можно не добавлять:

1. **`upstream json`**: первым сервером становится шлюз `127.0.0.1:3020`, Subscription Page `127.0.0.1:3010` остаётся запасным (`backup`). Если шлюз недоступен, подписки продолжают работать напрямую, но без блокировок (fail-open). Для fail-closed уберите строку с `backup`.
2. **`location /` домена подписок**: всё до `proxy_send_timeout` остаётся как было; `proxy_read_timeout 60s`, `proxy_intercept_errors on` и `error_page ... @redirect` заменяются короткими таймаутами, `proxy_next_upstream error timeout` и `proxy_intercept_errors off`. Блок `location @redirect` можно оставить — он просто перестаёт использоваться.
3. **Новый `server` для API управления** (`gateway-api.example.com` → `127.0.0.1:3021`, только `/api/v1/`). Если ваш сертификат выпущен на `*.example.com`, используйте его же: проверить можно командой `openssl x509 -in fullchain.pem -noout -ext subjectAltName` (нужна строка `DNS:*.example.com`). Для домена API нужна DNS-запись на этот сервер и `MANAGEMENT_TRUSTED_HOSTS=gateway-api.example.com` в настройках шлюза.

```diff
--- a/nginx.conf
+++ b/nginx.conf
@@ -3,7 +3,10 @@
 map $http_upgrade $connection_upgrade { default upgrade; "" close; }

 upstream json {
-    server 127.0.0.1:3010;
+    # remnawave-subscription-gateway: the gateway first, Subscription Page as backup (fail-open)
+    server 127.0.0.1:3020 max_fails=1 fail_timeout=5s;
+    server 127.0.0.1:3010 backup;
+    keepalive 32;
 }

 server {
@@ -28,9 +31,12 @@
         proxy_set_header X-Forwarded-Host $host;
         proxy_set_header X-Forwarded-Port $server_port;
         proxy_send_timeout 60s;
-        proxy_read_timeout 60s;
-        proxy_intercept_errors on;
-        error_page 400 404 500 502 @redirect;
+        # remnawave-subscription-gateway: gateway responses reach the client unchanged (no error_page @redirect)
+        proxy_connect_timeout 1s;
+        proxy_read_timeout 15s;
+        proxy_next_upstream error timeout;
+        proxy_next_upstream_tries 2;
+        proxy_intercept_errors off;
     }

     location @redirect {
@@ -38,6 +44,37 @@
     }
 }

+# remnawave-subscription-gateway: management API, only /api/v1/ to 127.0.0.1:3021
+server {
+    server_name gateway-api.example.com;
+    listen 443 ssl;
+    http2 on;
+
+    ssl_certificate "/etc/nginx/ssl/example.com/fullchain.pem";
+    ssl_certificate_key "/etc/nginx/ssl/example.com/privkey.pem";
+    ssl_trusted_certificate "/etc/nginx/ssl/example.com/fullchain.pem";
+
+    client_max_body_size 256k;
+
+    location /api/v1/ {
+        proxy_pass http://127.0.0.1:3021;
+        proxy_http_version 1.1;
+        proxy_set_header Host $host;
+        proxy_set_header Connection "";
+        proxy_set_header X-Real-IP $remote_addr;
+        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
+        proxy_set_header X-Forwarded-Proto $scheme;
+        proxy_connect_timeout 2s;
+        proxy_read_timeout 10s;
+        proxy_intercept_errors off;
+        proxy_next_upstream off;
+    }
+
+    location / {
+        return 404;
+    }
+}
+
 server {
     listen 443 ssl default_server;
     server_name _;
```

<details><summary>Полный пример после изменений (`upstream json`)</summary>

```nginx
# A common Remnawave Subscription Page setup: Nginx on the host network, `upstream json`.
# Only the parts that matter for the gateway are shown; keep your panel server blocks as they are.
map $http_upgrade $connection_upgrade { default upgrade; "" close; }

upstream json {
    # remnawave-subscription-gateway: the gateway first, Subscription Page as backup (fail-open)
    server 127.0.0.1:3020 max_fails=1 fail_timeout=5s;
    server 127.0.0.1:3010 backup;
    keepalive 32;
}

server {
    server_name sub.example.com;
    listen 443 ssl;
    http2 on;
    gzip on;

    ssl_certificate "/etc/nginx/ssl/example.com/fullchain.pem";
    ssl_certificate_key "/etc/nginx/ssl/example.com/privkey.pem";
    ssl_trusted_certificate "/etc/nginx/ssl/example.com/fullchain.pem";

    location / {
        proxy_http_version 1.1;
        proxy_pass http://json;
        proxy_set_header Host $host;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;
        proxy_send_timeout 60s;
        # remnawave-subscription-gateway: gateway responses reach the client unchanged (no error_page @redirect)
        proxy_connect_timeout 1s;
        proxy_read_timeout 15s;
        proxy_next_upstream error timeout;
        proxy_next_upstream_tries 2;
        proxy_intercept_errors off;
    }

    location @redirect {
        return 444;
    }
}

# remnawave-subscription-gateway: management API, only /api/v1/ to 127.0.0.1:3021
server {
    server_name gateway-api.example.com;
    listen 443 ssl;
    http2 on;

    ssl_certificate "/etc/nginx/ssl/example.com/fullchain.pem";
    ssl_certificate_key "/etc/nginx/ssl/example.com/privkey.pem";
    ssl_trusted_certificate "/etc/nginx/ssl/example.com/fullchain.pem";

    client_max_body_size 256k;

    location /api/v1/ {
        proxy_pass http://127.0.0.1:3021;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header Connection "";
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 2s;
        proxy_read_timeout 10s;
        proxy_intercept_errors off;
        proxy_next_upstream off;
    }

    location / {
        return 404;
    }
}

server {
    listen 443 ssl default_server;
    server_name _;
    ssl_reject_handshake on;
}
```

</details>

Порядок: резервная копия `nginx.conf` → `docker compose up -d` шлюза и `curl -fsS http://127.0.0.1:3021/readyz` → проверка своей подписки через шлюз `curl -sS -o /dev/null -w '%{http_code}\n' -H 'User-Agent: Happ/1.0' http://127.0.0.1:3020/<shortUuid>` (ожидается `200`) → правки → `nginx -t && nginx -s reload`. Откат: верните копию `nginx.conf.pre-gateway` и снова `nginx -t && nginx -s reload`.

Проверьте и примените: `nginx -t && nginx -s reload` (если Nginx работает в контейнере, выполните то же через `docker exec <контейнер-nginx>`, например `docker exec remnawave-nginx nginx -t`).

Порядок проверки до переключения, откат и пояснения к конфигурациям описаны в разделе [Интеграция с Remnawave](integrate-remnawave); сертификаты — в разделе [TLS](integrate-tls).

## Файлы релиза с `.env`

### Требования

- Docker с плагином Compose.
- Работающая установка Remnawave, Docker-сеть которой видна в `docker network ls` (по умолчанию `remnawave-network`).
- Домен для API управления (например, `gateway-api.example.com`), см. [TLS](integrate-tls).

### 1. Скачайте файлы релиза

После первого стабильного релиза файлы релиза всегда доступны под фиксированными именами по адресу `https://github.com/tr1gl1de/remnawave-subscription-gateway/releases/latest/download/`:

| Файл | Содержимое |
|---|---|
| `remnawave-subscription-gateway.tar.gz` | Архив: `docker-compose.yml`, `.env.example` (в нём `GATEWAY_IMAGE` уже закреплён на версии этого релиза), `nginx/` и `openapi/`. |
| `docker-compose.yml` | Только Compose-файл. |
| `.env.example` | Только шаблон переменных окружения. |
| `SHA256SUMS` | Контрольные суммы перечисленных файлов. |

```bash
mkdir -p /opt/subscription-gateway && cd /opt/subscription-gateway
BASE=https://github.com/tr1gl1de/remnawave-subscription-gateway/releases/latest/download
curl -fsSLO "$BASE/remnawave-subscription-gateway.tar.gz"
curl -fsSLO "$BASE/SHA256SUMS"
sha256sum --ignore-missing -c SHA256SUMS
tar -xzf remnawave-subscription-gateway.tar.gz --strip-components=1
```

Если нужны только два файла, скачайте `docker-compose.yml` и `.env.example` таким же образом вместо архива и выполните ту же проверку `sha256sum`.

#### До первого стабильного релиза

Возьмите файлы из ветки `dev` и используйте образ `dev`. Это только для тестирования:

```bash
mkdir -p /opt/subscription-gateway && cd /opt/subscription-gateway
BASE=https://raw.githubusercontent.com/tr1gl1de/remnawave-subscription-gateway/dev/deploy
curl -fsSLO "$BASE/docker-compose.yml"
curl -fsSLO "$BASE/.env.example"
```

Затем задайте в `.env` `GATEWAY_IMAGE=ghcr.io/tr1gl1de/remnawave-subscription-gateway:dev`. Теги `dev` и `sha-*` нельзя использовать в продакшене.

### 2. Настройте `.env`

```bash
cp .env.example .env && chmod 600 .env
openssl rand -hex 32     # POSTGRES_PASSWORD
openssl rand -hex 32     # optional MANAGEMENT_API_TOKEN (bootstrap only)
```

Отредактируйте `.env`: задайте `GATEWAY_IMAGE` (в продакшене закреплённую версию), `POSTGRES_PASSWORD` (пароля по умолчанию нет; Valkey работает без пароля в приватной сети), `REMNAWAVE_NETWORK` и `REMNAWAVE_SUBSCRIPTION_URL`, если они отличаются от значений по умолчанию, а также `MANAGEMENT_TRUSTED_HOSTS` с вашим доменом API. Каждая переменная описана в разделе [Переменные окружения](configure-environment).

Убедитесь, что сеть Remnawave существует под именем из `REMNAWAVE_NETWORK`:

```bash
docker network ls | grep remnawave-network
```

#### `docker-compose.yml`

```yaml
# Remnawave Subscription Gateway: independent stack, separate from the Remnawave compose.
# Usage: cp .env.example .env && edit .env && docker compose up -d
# Never run `docker compose down -v` on an installation with data: it deletes the volumes.
x-logging: &logging
  logging:
    driver: json-file
    options: {max-size: 20m, max-file: '3'}

services:
  gateway:
    image: ${GATEWAY_IMAGE:?set GATEWAY_IMAGE in .env}
    restart: unless-stopped
    <<: *logging
    env_file: .env
    environment:
      BIND_HOST: 0.0.0.0
      SUBSCRIPTION_PORT: 3020
      MANAGEMENT_PORT: 3021
      # Built from POSTGRES_PASSWORD so the secret lives in one place. Set DATABASE_URL in .env for an external DB.
      DATABASE_URL: ${DATABASE_URL:-postgresql://gateway:${POSTGRES_PASSWORD:?set POSTGRES_PASSWORD}@postgres:5432/gateway}
      REDIS_URL: ${REDIS_URL:-redis://valkey:6379/0}
    # Loopback only: Nginx on the host (or in host network mode) reaches these.
    ports: ['127.0.0.1:3020:3020', '127.0.0.1:3021:3021']
    networks: [gateway-private, remnawave-network]
    # No depends_on on purpose: the gateway must start and serve (fail-open/closed) even when storage is down.
    healthcheck:
      test: ['CMD', 'curl', '-fsS', '-o', '/dev/null', 'http://127.0.0.1:3021/healthz']
      interval: 15s
      timeout: 3s
      retries: 3
      start_period: 20s

  postgres:
    image: postgres:18.6
    restart: unless-stopped
    <<: *logging
    environment:
      POSTGRES_USER: gateway
      POSTGRES_DB: gateway
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?set POSTGRES_PASSWORD in .env}
      TZ: UTC
    volumes: [pg-data:/var/lib/postgresql]
    networks: [gateway-private]
    healthcheck:
      test: ['CMD', 'pg_isready', '-U', 'gateway', '-d', 'gateway']
      interval: 5s
      timeout: 3s
      retries: 5

  valkey:
    image: valkey/valkey:9.1.2-alpine
    restart: unless-stopped
    <<: *logging
    command: ['valkey-server', '--appendonly', 'yes', '--appendfsync', 'everysec', '--maxmemory', '64mb', '--maxmemory-policy', 'allkeys-lru']
    volumes: [valkey-data:/data]
    networks: [gateway-private]
    healthcheck:
      test: ['CMD', 'valkey-cli', 'ping']
      interval: 5s
      timeout: 3s
      retries: 5

networks:
  # internal: no external routing; postgres and valkey are unreachable from outside.
  gateway-private: {internal: true}
  # Pre-existing Remnawave network, needed to reach the Subscription Page.
  remnawave-network:
    external: true
    name: ${REMNAWAVE_NETWORK:-remnawave-network}

volumes:
  pg-data:
  valkey-data:
```

#### `.env.example`

```bash
# Remnawave Subscription Gateway: copy to .env (chmod 600) and edit. Never commit .env.
# Values below are the gateway's own defaults unless marked REQUIRED.

# --- Image (REQUIRED) ---------------------------------------------------------
# Pin a version tag in production (e.g. :0.1.0); release bundles come with this line already
# pinned to their version. :dev and :sha-<short sha> are development builds for testing only.
GATEWAY_IMAGE=ghcr.io/tr1gl1de/remnawave-subscription-gateway:VERSION

# --- Remnawave topology -------------------------------------------------------
# Name of the existing Remnawave docker network (docker network ls).
REMNAWAVE_NETWORK=remnawave-network
# Where the real Subscription Page listens, reachable from the gateway container.
REMNAWAVE_SUBSCRIPTION_URL=http://remnawave-subscription-page:3010
# Mirror of Remnawave CUSTOM_SUB_PREFIX if you use one (for example: sub). Empty = none.
SUBSCRIPTION_PATH_PREFIX=

# --- Secrets (REQUIRED) -------------------------------------------------------
# Generate: openssl rand -hex 32   (hex only: safe inside a URL, no escaping needed)
POSTGRES_PASSWORD=REPLACE_WITH_OPENSSL_RAND_HEX_32
# DATABASE_URL is derived in docker-compose.yml from POSTGRES_PASSWORD, equivalent to:
#   postgresql://gateway:<POSTGRES_PASSWORD>@postgres:5432/gateway
# Set DATABASE_URL / REDIS_URL here only to use external storage (then the bundled service is unused).
# DATABASE_URL=
# REDIS_URL=redis://valkey:6379/0

# Optional bootstrap token (min 32 chars: openssl rand -hex 32). Leave empty and create the
# first token with `docker compose exec gateway gateway token:create` instead.
MANAGEMENT_API_TOKEN=

# --- Outage policy ------------------------------------------------------------
# true: unknown block decision -> proxy to Remnawave (users stay connected).
# false: unknown decision -> 503. Management/token endpoints always fail closed.
FAIL_OPEN_ENABLED=true
# Request with a malformed HWID header: passthrough (default) or enforce.
MALFORMED_HWID_POLICY=passthrough
# Add a marker header to blocked responses.
BLOCKED_MARKER_HEADER=true
# Placeholder format rules checked before the built-in Remnawave defaults; mirror custom
# panel response rules here. Formats: base64, raw, xray-json, mihomo, singbox. Empty = built-ins only.
# CLIENT_FORMAT_RULES='[{"pattern":"^happ","format":"xray-json"}]'
CLIENT_FORMAT_RULES=

# --- Startup ------------------------------------------------------------------
# Run pending migrations in the background on start. Upgrades need no manual step.
AUTO_MIGRATE=true

# --- Cache --------------------------------------------------------------------
L1_CACHE_TTL_SECONDS=5
L1_CACHE_MAX_ENTRIES=100000
L2_CACHE_TTL_SECONDS=60

# --- Storage timeouts and limits ----------------------------------------------
VALKEY_TIMEOUT_MS=100
DATABASE_TIMEOUT_MS=200
DATABASE_MAX_CONNECTIONS=5
LOOKUP_DEADLINE_MS=300
CIRCUIT_BREAKER_FAILURES=5
CIRCUIT_BREAKER_COOLDOWN_MS=5000

# --- Upstream (Remnawave Subscription Page) -----------------------------------
UPSTREAM_CONNECT_TIMEOUT_MS=2000
UPSTREAM_REQUEST_TIMEOUT_MS=10000
UPSTREAM_MAX_BODY_BYTES=1048576

# --- Observability and docs ---------------------------------------------------
LOG_LEVEL=info
# /metrics is served on the management port; never expose it publicly through Nginx.
METRICS_ENABLED=true
OPENAPI_UI_ENABLED=false
# Host names Nginx forwards to the management API (comma-separated). Loopback is always allowed.
MANAGEMENT_TRUSTED_HOSTS=gateway-api.example.com

# --- Ports / bind: set by docker-compose.yml, change them there ---------------
# BIND_HOST=0.0.0.0   SUBSCRIPTION_PORT=3020   MANAGEMENT_PORT=3021
```

### 3. Запустите

```bash
cd /opt/subscription-gateway   # каталог шлюза
docker compose config -q && docker compose up -d
docker compose ps
```

Шлюз слушает только loopback: порт подписки `3020`, порт управления `3021`. PostgreSQL и Valkey остаются в приватной сети. Миграции выполняются автоматически (`AUTO_MIGRATE=true`); шлюз запускается, даже если хранилище ещё не готово.

Никогда не выполняйте `docker compose down -v` на установке с данными: это удалит тома.

### 4. Проверьте состояние и создайте токен

```bash
curl -fsS http://127.0.0.1:3021/healthz     # liveness
curl -fsS http://127.0.0.1:3021/readyz      # JSON shows schemaReady, managementReady
cd /opt/subscription-gateway   # каталог шлюза
docker compose exec gateway gateway token:create     # skip if MANAGEMENT_API_TOKEN is set
```

Смысл полей готовности описан в разделе [Состояние и метрики](operate-health), токены — в разделе [Аутентификация](api-authentication). Удалите `MANAGEMENT_API_TOKEN` из `.env` после первого запуска: он нужен только для инициализации пустой установки.

### Дальнейшие шаги

- Направьте трафик через Nginx и откройте API управления: [интеграция с Remnawave](integrate-remnawave) и [TLS](integrate-tls).
- Закрепление версии, обновление, резервное копирование и откат: [Обновления](operate-upgrades).
- Заблокируйте первое устройство: [Быстрый старт](quickstart#5-заблокируйте-устройство).
