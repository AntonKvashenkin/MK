# ИИ Маркетолог

AI-ассистент для создания и оптимизации рекламных кампаний в ВКонтакте и Яндекс.Директ.

## Возможности

- **Мастер кампаний** — пошаговое создание рекламы с помощью ИИ
- **Анализ продукта** — извлечение УТП, болей и ключевых слов из URL
- **Генерация аудиторий** — ИИ подбирает целевые сегменты
- **Создание креативов** — заголовки и тексты с вариантами для A/B
- **Прогноз бюджета** — охват, клики и CPL
- **ML-прогноз креативов** — предсказание CTR и риск модерации
- **Telegram-бот** — ежедневные отчёты и алерты
- **Аудит лендинга** — технический и UX анализ
- **Анализ конкурентов** — парсинг рекламы и ключевых слов
- **Генерация изображений** — DALL-E / Kandinsky
- **Командная работа** — роли и доступы

---

## Быстрый старт: Деплой через GitHub

Самый простой способ запустить приложение — через GitHub + Railway. Бесплатно, без настройки сервера.

### Шаг 1: Форкните репозиторий

```bash
# Или клонируйте и создайте свой репозиторий
git clone https://github.com/YOUR_USERNAME/ai-marketeer.git
cd ai-marketeer
```

### Шаг 2: Создайте проект на Railway

1. Откройте [railway.app](https://railway.app) → войдите через GitHub
2. **New Project** → **Deploy from GitHub repo**
3. Выберите ваш репозиторий

### Шаг 3: Добавьте базы данных

В проекте Railway:
- **+ New** → **Database** → **PostgreSQL**
- **+ New** → **Database** → **Redis**

### Шаг 4: Настройте переменные окружения

Кликните на сервис → **Variables** → добавьте:

```env
# Обязательные
AI_PROVIDER=openai
OPENAI_API_KEY=sk-ваш-ключ-openai
SECRET_KEY=любая-случайная-строка-минимум-32-символа

# Автоматически подтянутся из Railway
DATABASE_URL=${{Postgres.DATABASE_URL}}
REDIS_URL=${{Redis.REDIS_URL}}
```

### Шаг 5: Запустите!

Railway автоматически задеплоит приложение. Получите URL в разделе **Settings** → **Domains**.

---

## Автоматический деплой (CI/CD)

После первой настройки каждый `git push` автоматически:

```
Push в main → Тесты → Деплой → Готово! 🚀
```

### Настройка автодеплоя

1. Получите токен Railway:
   - [railway.app](https://railway.app) → **Account Settings** → **Tokens** → **Create**

2. Добавьте в GitHub Secrets:
   - Репозиторий → **Settings** → **Secrets** → **Actions** → **New secret**
   - Имя: `RAILWAY_TOKEN`
   - Значение: токен из Railway

3. Готово! Теперь пуши автоматически деплоятся.

---

## Локальная разработка

Если хотите разрабатывать локально:

### Через Docker (рекомендуется)

```bash
# Скопируйте .env
cp .env.example .env

# Отредактируйте .env — добавьте OPENAI_API_KEY

# Запустите
docker-compose up -d

# Откройте
# Фронтенд: http://localhost:3000
# API: http://localhost:8000
# Документация: http://localhost:8000/docs
```

### Без Docker

**Backend:**
```bash
cd backend
python -m venv venv
venv\Scripts\activate  # Windows
# source venv/bin/activate  # Linux/Mac
pip install -r requirements.txt
alembic upgrade head
uvicorn app.main:app --reload
```

**Frontend:**
```bash
cd frontend
npm install
npm run dev
```

**Базы данных:**
```bash
docker run -d --name postgres -e POSTGRES_USER=marketeer -e POSTGRES_PASSWORD=marketeer_pass -e POSTGRES_DB=ai_marketeer -p 5432:5432 postgres:15-alpine
docker run -d --name redis -p 6379:6379 redis:7-alpine
```

---

## Переменные окружения

| Переменная | Описание | Обязательно |
|------------|----------|-------------|
| `DATABASE_URL` | PostgreSQL URL | Да |
| `REDIS_URL` | Redis URL | Да |
| `SECRET_KEY` | JWT ключ | Да |
| `AI_PROVIDER` | `openai` / `yandex_gpt` / `gigachat` | Да |
| `OPENAI_API_KEY` | OpenAI ключ | Если OpenAI |
| `YANDEX_GPT_API_KEY` | YandexGPT ключ | Если YandexGPT |
| `TELEGRAM_BOT_TOKEN` | Telegram бот | Для уведомлений |
| `VK_APP_ID` | VK приложение | Для интеграции VK |
| `YANDEX_DIRECT_TOKEN` | Яндекс.Директ | Для интеграции |

---

## API

После запуска документация доступна:
- **Swagger**: http://localhost:8000/docs
- **ReDoc**: http://localhost:8000/redoc

### Основные эндпоинты

| Путь | Описание |
|------|----------|
| `/api/v1/auth` | Авторизация |
| `/api/v1/campaigns` | Кампании |
| `/api/v1/audiences` | Аудитории |
| `/api/v1/creatives` | Креативы |
| `/api/v1/forecast` | Прогноз |
| `/api/v1/analytics` | Аналитика |
| `/api/v1/predictions` | ML прогнозы |
| `/api/v1/landing-audit` | Аудит лендингов |
| `/api/v1/competitors` | Конкуренты |
| `/api/v1/images` | Генерация картинок |
| `/api/v1/teams` | Команды |

---

## Структура проекта

```
ai-marketeer/
├── backend/
│   ├── app/
│   │   ├── api/v1/endpoints/  # API
│   │   ├── core/              # Конфиг
│   │   ├── models/            # БД модели
│   │   ├── schemas/           # Схемы
│   │   └── services/          # Логика
│   └── alembic/               # Миграции
├── frontend/
│   ├── src/
│   │   ├── components/        # Компоненты
│   │   ├── pages/             # Страницы
│   │   └── store/             # Состояние
├── .github/workflows/         # CI/CD
├── docker-compose.yml
└── README.md
```

---

## Частые вопросы

**Как получить OpenAI ключ?**
→ [platform.openai.com](https://platform.openai.com) → API Keys → Create

**Сколько стоит Railway?**
→ $5/месяц бесплатного использования, потом ~$5-20/месяц

**Можно без OpenAI?**
→ Да, настройте `AI_PROVIDER=yandex_gpt` или `gigachat`

**Как откатить деплой?**
```bash
git revert HEAD
git push
```

---

## Лицензия

MIT
