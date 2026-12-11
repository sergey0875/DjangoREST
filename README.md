# Приложение на DjangoREST

## Установка
1. Клонируйте репозиторий через SSH:
   ```bash
   git clone git@github.com:sergey0875/DjangoREST.git
   ```

## Использование
1. Откройте приложение в вашем веб-браузере.
2. Создайте новый проект и начните добавлять задачи.
3. Назначайте сроки выполнения и приоритеты для задач, чтобы эффективно управлять проектами.

## Зависимости
* Создано виртуальное окружение `venv`.

```text
asgiref==3.12.1
asttokens==3.0.2
colorama==0.4.6
Django==6.1
djangorestframework==3.18.0
executing==2.2.1
ipython==9.16.1
ipython_pygments_lexers==1.1.1
jedi==0.20.0
matplotlib-inline==0.2.2
parso==0.8.7
pillow==12.3.0
prompt_toolkit==3.0.53
psutil==7.2.2
psycopg2-binary==2.9.12
pure_eval==0.2.3
Pygments==2.20.0
python-dotenv==1.2.2
sqlparse==0.5.5
stack-data==0.6.3
traitlets==5.16.1
tzdata==2026.3
wcwidth==0.8.2
```

## Реализованный функционал
* Создано приложение `users` и выполнены миграции (`migrations`).
* Добавлена новая модель в приложение `users`.
* Реализованы сериализаторы в `serializers.py`:
  1. `CourseSerializer` — курсы.
  2. `LessonSerializer` — уроки.
* Реализована сортировка и фильтрация при помощи `django-filter`.
* Настроены контроллеры через `ViewSet` для курса и через `Generic` для уроков.
* Создана группа `Moderator`.
* Добавлены права доступа.

---

## Запуск проекта через Docker Compose

### Требования
* Установите Docker и Docker Compose.

### Инструкция по запуску

1. **Клонируйте репозиторий:**
   ```bash
   git clone https://github.com/sergey0875/DjangoREST.git
   cd DjangoREST
   ```

2. **Настройте переменные окружения:**
   Скопируйте шаблон `.env.sample` в `.env`:
   ```bash
   cp .env.sample .env
   ```
   Заполните файл `.env`:
   ```env
   SECRET_KEY=your-secret-key
   DEBUG=True

   # Настройки БД для Django
   NAME=postgres
   USER=postgres
   PASSWORD=postgres
   HOST=db
   PORT=5432

   # Настройки контейнера PostgreSQL
   POSTGRES_DB=postgres
   POSTGRES_USER=postgres
   POSTGRES_PASSWORD=postgres

   # Интеграции
   STRIPE_API_KEY=your-stripe-key
   EMAIL_HOST_PASSWORD=your-email-password

   # Celery и Redis
   CELERY_BROKER_URL=redis://redis:6379/0
   CELERY_RESULT_BACKEND=redis://redis:6379/0
   ```

3. **Соберите и запустите контейнеры:**
   ```bash
   docker compose up -d --build
   ```

4. **Примените миграции (при первом запуске):**
   ```bash
   docker compose exec web python manage.py migrate
   ```

После запуска приложение будет доступно по адресу: `http://localhost:8000`

### Полезные команды
* **Логи всех сервисов:** `docker compose logs -f`
* **Остановка проекта:** `docker compose down`

## Непрерывная интеграция и деплой (CI/CD)

В проекте настроен автоматический пайплайн на базе **GitHub Actions** (файл `.github/workflows/main.yml`), который выполняет следующие задачи:

1. **Автоматическое тестирование (`test`):**
   * Запускается при каждом `push` или создании Pull Request в основную ветку репозитория.
   * Поднимает тестовую базу данных PostgreSQL, устанавливает зависимости, применяет миграции и запускает автотесты Django.

2. **Автоматический деплой на удаленный сервер (`deploy`):**
   * Запускается автоматически только после успешного завершения этапа тестирования.
   * Подключается к удаленному серверу (Yandex Cloud) по SSH, копирует обновленные файлы проекта, применяет миграции, собирает статику и перезапускает сервис приложения.

### Настройка секретов для деплоя
Для корректной работы GitHub Actions в настройках репозитория (**Settings → Secrets and variables → Actions**) добавлены следующие секреты:
* `SERVER_IP` — публичный IP-адрес удаленного сервера.
* `SSH_USER` — имя пользователя для подключения по SSH.
* `SSH_KEY` — приватный SSH-ключ для доступа к серверу.
* `DEPLOY_DIR` — путь к директории проекта на сервере.
* `SECRET_KEY` — секретный ключ Django для прохождения тестов.


## Источники
* Обучающий курс Skypro.
