# Kittygram

Kittygram — фотогалерея котов. После регистрации пользователи могут смотреть карточки с фотографиями, добавлять своих котов и указывать их окрас, год рождения и достижения. Свои карточки можно редактировать и удалять.

Фронтенд написан на React, API — на Django REST Framework. Gunicorn запускает Django, PostgreSQL хранит данные, а Nginx раздаёт фронтенд, статику и фотографии и передаёт запросы к API и админке. Сервисы запускаются через Docker Compose, тесты и публикация образов выполняются в GitHub Actions.

## Локальный запуск

Нужны Docker и Docker Compose v2.

```bash
cp .env.example .env
docker compose up -d --build
docker compose ps -a
```

Откройте [Kittygram](http://localhost:9000) или [админку Django](http://localhost:9000/admin/). Контейнер `frontend` завершится с кодом 0 после копирования сборки. Бэкенд сам применяет миграции и собирает статику при запуске.

### Переменные окружения

| Переменные | Что указать |
| --- | --- |
| `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | Имя базы, пользователя и пароль. Для сервера задайте уникальный пароль. |
| `DB_HOST`, `DB_PORT` | В сети Compose используйте `db` и `5432`. |
| `DJANGO_SECRET_KEY` | Секретный ключ Django. Для сервера сгенерируйте уникальный ключ. |
| `DJANGO_ALLOWED_HOSTS` | Имена хостов через запятую, без протокола и порта. На сервере добавьте домен Kittygram. |
| `DJANGO_DEBUG` | Используйте `False` на сервере. |
| `DJANGO_TIME_ZONE` | Часовой пояс в формате `Континент/Город`, например `Europe/Moscow`. Подставьте пояс сервера при необходимости. |
| `KITTYGRAM_PORT` | Локальный порт Nginx. По умолчанию `9000`. |
| `DOCKERHUB_USERNAME` | Логин владельца опубликованных образов. Нужен для `docker-compose.production.yml`. |

Создать администратора можно в работающем контейнере бэкенда.

```bash
docker compose exec backend python manage.py createsuperuser
```

## GitHub Actions

При пуше в любую ветку GitHub Actions запускает Ruff, тесты Django с PostgreSQL и тесты React. При пуше в `main` workflow также собирает и запускает контейнеры, проверяет через Nginx страницу Kittygram, API, админку, статику и медиа и публикует проверенные образы `kittygram_backend`, `kittygram_frontend` и `kittygram_gateway` с тегом `latest`. Если задан сервер, workflow обновляет на нём Kittygram и проверяет её HTTPS-адрес перед уведомлением в Telegram. Когда сервер ещё не настроен, уведомление приходит после публикации образов. После изменения workflow обновите его копию.

```bash
cp .github/workflows/main.yml kittygram_workflow.yml
```

Секреты добавляются в настройках форка в разделе **Settings → Secrets and variables → Actions**.

| Секрет | Значение |
| --- | --- |
| `DOCKERHUB_USERNAME` | Логин на Docker Hub |
| `DOCKERHUB_TOKEN` | Токен Docker Hub с правом записи в три репозитория образов |
| `TELEGRAM_BOT_TOKEN` | Токен бота от BotFather |
| `TELEGRAM_CHAT_ID` | ID чата, в котором бот может отправлять сообщения |

Для личного чата сначала отправьте боту `/start`. Для проверки учебными тестами репозитории образов на Docker Hub должны быть публичными. После настройки секретов отправьте изменения в ветку `main` или повторите запуск последнего workflow этой ветки.

## Запуск опубликованных образов на сервере

Поместите `docker-compose.production.yml` и `.env` в папку `~/kittygram` на сервере Taski. Возьмите за основу `.env.example`. Укажите домен Kittygram в `DJANGO_ALLOWED_HOSTS`, замените `POSTGRES_PASSWORD` и `DJANGO_SECRET_KEY` на уникальные значения, добавьте `DOCKERHUB_USERNAME` с тем же логином, что в настройках GitHub Actions. Если порт 9000 занят, задайте свободный порт через `KITTYGRAM_PORT`.

```bash
docker compose -f docker-compose.production.yml pull
docker compose -f docker-compose.production.yml up -d
```

Добавьте на сервере отдельный виртуальный хост Nginx для домена Kittygram рядом с существующим виртуальным хостом Taski. Вставьте этот фрагмент в HTTPS-блок Kittygram с действующим TLS-сертификатом.

```nginx
server_tokens off;
client_max_body_size 20m;

location / {
    proxy_pass http://127.0.0.1:9000;
    proxy_set_header Host $http_host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

Если меняли `KITTYGRAM_PORT`, используйте тот же порт в `proxy_pass`. Проверьте конфигурацию командой `sudo nginx -t` и примените её через `sudo systemctl reload nginx`.

### Автоматическое обновление сервера

После подготовки `~/kittygram/.env` и HTTPS-хоста добавьте переменные в разделе GitHub **Settings → Secrets and variables → Actions → Variables**.

| Переменная | Значение |
| --- | --- |
| `KITTYGRAM_DEPLOY_HOST` | DNS-имя или IP-адрес SSH-сервера |
| `KITTYGRAM_DEPLOY_USER` | Пользователь SSH с доступом к Docker и папке `~/kittygram` |
| `KITTYGRAM_URL` | Публичный HTTPS-адрес Kittygram |

Во вкладке **Secrets** добавьте `KITTYGRAM_SSH_KEY` с приватным ключом для этого пользователя и `KITTYGRAM_SSH_KNOWN_HOSTS` с проверенной записью сервера из `known_hosts`. Workflow обновляет файл Compose и контейнеры в `~/kittygram`.

## Проверка задания

После развёртывания создайте в корне `tests.yml` по этому шаблону и подставьте реальные домены и логин Docker Hub.

```yaml
repo_owner: Hohlov25
kittygram_domain: https://kittygram.example.com
taski_domain: https://taski.example.com
dockerhub_username: your-dockerhub-login
```

Установите зависимости из `backend/requirements.txt` в виртуальное окружение и запустите `python -m pytest` из корня проекта.
