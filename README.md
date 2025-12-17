# Tender-Expert Bot

AI-бот для подбора товаров по техническим заданиям (ТЗ) для тендеров. Использует LangGraph для оркестрации AI-агента, который анализирует ТЗ, ищет товары в интернете, сравнивает их и формирует отчеты с рекомендациями.

## 🎯 Как работает проект

### Основной workflow

1. **Получение ТЗ**: Пользователь отправляет техническое задание (PDF/DOCX/текст) в Telegram-бот
2. **Анализ ТЗ**: Бот извлекает требования и характеристики через инструмент `analyze_sow`
3. **Поиск товаров**: Используя требования из ТЗ, бот ищет товары через Yandex Search API и парсит страницы
4. **Сравнение**: Найденные товары сравниваются по критериям (цена, характеристики, соответствие ТЗ)
5. **Поиск отзывов**: Для лучших вариантов собираются отзывы
6. **Формирование отчета**: Создается структурированный отчет с рекомендациями
7. **Сохранение решения**: Лучший вариант сохраняется в базу данных

### Архитектура

```
┌─────────────┐
│  Telegram   │
│     Bot     │
└──────┬──────┘
       │
       ▼
┌─────────────────────────────────┐
│      LangGraph State Graph       │
│  ┌───────────────────────────┐   │
│  │  Memory Extraction Node   │   │
│  └───────────┬───────────────┘   │
│              ▼                    │
│  ┌───────────────────────────┐   │
│  │  Memory Injection Node    │   │
│  └───────────┬───────────────┘   │
│              ▼                    │
│  ┌───────────────────────────┐   │
│  │      Agent Node           │   │
│  │  (AI Model + Tools)       │   │
│  └───────────┬───────────────┘   │
│              ▼                    │
│  ┌───────────────────────────┐   │
│  │      Tools Node           │   │
│  │  (Выполнение инструментов)│   │
│  └───────────────────────────┘   │
└─────────────────────────────────┘
       │
       ▼
┌──────────────┐  ┌──────────────┐
│   PostgreSQL │  │   Prisma     │
│   (Messages, │  │   (ORM)      │
│   Topics,    │  │              │
│   Decisions) │  └──────────────┘
└──────────────┘
```

### Компоненты

- **LangGraph**: Оркестрация агента с состояниями и узлами
- **LangChain**: Интеграция с LLM (Anthropic/OpenAI) и инструментами
- **Prisma**: ORM для работы с PostgreSQL
- **Telegraf**: Telegram Bot API
- **Memory Manager**: Управление историей диалогов и суммаризацией

### Доступные инструменты (Tools)

Бот имеет 8 инструментов для работы с ТЗ и товарами:

1. **`upload_sow_file`** - Загрузка ТЗ как документа в БД
2. **`analyze_sow`** - Извлечение названия и характеристик из ТЗ
3. **`find_products`** - Поиск товаров по требованиям из ТЗ
4. **`compare_products`** - Сравнение товаров по критериям
5. **`find_reviews`** - Поиск отзывов на товар/модель
6. **`save_decision`** - Сохранение принятого решения
7. **`search_decisions`** - Поиск ранее сохраненных решений
8. **`get_sow`** - Получение сохраненного ТЗ из БД

## 📋 Требования

- Node.js 20+
- Docker и Docker Compose
- PostgreSQL 18 (запускается через Docker)
- API ключи:
  - Telegram Bot Token
  - AI API Key (Anthropic или OpenAI)
  - Yandex API Key и Folder ID (для поиска товаров)
  - Zyte API Key (опционально, для парсинга страниц)

## 🚀 Установка и запуск

### Локальная разработка

1. **Клонируйте репозиторий и установите зависимости:**
```bash
git clone <repository-url>
cd tenderland_ai_bot
npm install
```

2. **Настройте переменные окружения:**
```bash
cp .env.example .env
```

Заполните `.env` файл:
```env
# Telegram
TELEGRAM_BOT_TOKEN=your_bot_token
TELEGRAM_ADMIN_IDS=123456789,987654321

# AI Model (Anthropic или OpenAI)
AI_API_KEY=your_api_key
# Для Anthropic:
ANTHROPIC_API_KEY=your_key
# Для OpenAI:
OPENAI_API_KEY=your_key

# Yandex Search API
YANDEX_API_KEY=your_yandex_key
YANDEX_FOLDER_ID=your_folder_id

# Zyte (опционально, для парсинга)
ZYTE_API_KEY=your_zyte_key

# Database
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/tenderland?schema=public

# LangSmith (опционально, для трейсинга)
LANGCHAIN_TRACING_V2=true
LANGCHAIN_API_KEY=your_langsmith_key
LANGCHAIN_PROJECT=tenderland
```

3. **Запустите базы данных:**
```bash
docker compose up -d postgres
```

4. **Примените миграции Prisma:**
```bash
npm run prisma:gen
npm run prisma:migrate
```

5. **Запустите бота в режиме разработки:**
```bash
npm run dev
```

Бот будет автоматически перезапускаться при изменении файлов.

### Production запуск через Docker

1. **Соберите и запустите все сервисы:**
```bash
docker compose up -d --build
```

2. **Примените миграции (если нужно):**
```bash
docker compose exec app npx prisma migrate deploy
```

3. **Проверьте статус:**
```bash
docker compose ps
docker compose logs app
```

## 📦 Деплой на сервер

Используйте скрипт `deploy.sh` для автоматического деплоя:

```bash
./deploy.sh
```

Скрипт:
1. Подключается к серверу по SSH (`root@95.181.162.229`)
2. Копирует проект в `/root/tenderland-bot`
3. Собирает Docker-образ
4. Запускает контейнеры
5. Применяет миграции
6. Очищает исходные файлы (они уже в образе)

**Настройки деплоя** (в `deploy.sh`):
- `REMOTE_USER="root"`
- `REMOTE_IP="95.181.162.229"`
- `REMOTE_DIR="/root/tenderland-bot"`

## 🔧 Скрипты

- `npm run dev` - Запуск в режиме разработки с hot-reload
- `npm run build` - Сборка TypeScript проекта
- `npm run start` - Запуск собранного проекта
- `npm run prisma:gen` - Генерация Prisma Client
- `npm run prisma:migrate` - Применение миграций БД

## 💬 Использование бота

### В Telegram

1. **Создайте супергруппу** и добавьте бота
2. **Создайте топик** (thread) - каждый топик = отдельный контекст разговора
3. **Отправьте ТЗ** (PDF/DOCX/текст) - бот автоматически его обработает
4. **Общайтесь с ботом** - он будет анализировать ТЗ, искать товары и формировать отчеты

### Примеры запросов

- "Найди ноутбуки по требованиям из ТЗ"
- "Сравни найденные варианты по цене и производительности"
- "Найди отзывы на модель X"
- "Сохрани это решение"

Бот автоматически использует нужные инструменты для выполнения задач.

## 🏗 Структура проекта

```
tenderland_ai_bot/
├── src/
│   ├── bot/              # Telegram бот
│   ├── config/           # Конфигурация
│   ├── logger/           # Логирование
│   ├── memory/           # Управление памятью диалогов
│   ├── model/            # LLM модель
│   ├── modules/
│   │   ├── graph/        # LangGraph контроллер
│   │   ├── lang-graph/   # Промпты и менеджер инструментов
│   │   └── tools/        # Инструменты агента
│   └── index.ts          # Точка входа
├── prisma/
│   └── schema.prisma    # Схема БД
├── docker-compose.yml    # Docker Compose конфигурация
├── Dockerfile           # Docker образ приложения
└── deploy.sh            # Скрипт деплоя
```

## 🗄 База данных

### Модели Prisma

- **Topic** - Топики/контексты разговоров
- **Message** - Сообщения пользователей и бота
- **Summary** - Суммаризации длинных диалогов
- **Document** - Загруженные ТЗ
- **Decision** - Сохраненные решения по подбору товаров

### Миграции

```bash
# Создать новую миграцию
npx prisma migrate dev --name migration_name

# Применить миграции в production
npx prisma migrate deploy
```

## 🔍 Логирование и мониторинг

- **Локальные логи**: Выводятся в консоль через `LoggerFactory`
- **LangSmith**: Трейсинг запросов к LLM (если настроен `LANGCHAIN_TRACING_V2=true`)
- **Docker логи**: `docker compose logs app`

## ⚙️ Конфигурация

### Переменные окружения

Основные переменные описаны в разделе "Установка". Дополнительные:

- `NODE_ENV` - Режим работы (development/production)
- `MEMORY_MAX_RECENT` - Максимум последних сообщений в памяти
- `MEMORY_SUMMARY_TRIGGER` - Порог для суммаризации диалога

### Prisma Binary Targets

В `prisma/schema.prisma` настроены бинарные цели для разных платформ:
- `native` - Для локальной разработки
- `debian-openssl-3.0.x` - Для Docker контейнера (Debian Bookworm)
- `linux-arm64-openssl-3.0.x` - Для ARM64 серверов

## 🐛 Troubleshooting

### Prisma Client ошибки

Если видите ошибку `Prisma Client could not locate the Query Engine`:
1. Убедитесь, что в `prisma/schema.prisma` есть нужный `binaryTarget`
2. Запустите `npm run prisma:gen` заново

### Docker сборка падает

1. Проверьте логи: `docker compose logs app`
2. Убедитесь, что все зависимости установлены
3. Проверьте TypeScript ошибки: `npx tsc --noEmit`

### Бот не отвечает

1. Проверьте `TELEGRAM_BOT_TOKEN` в `.env`
2. Убедитесь, что бот запущен: `docker compose ps`
3. Проверьте логи: `docker compose logs app`

## 📝 Лицензия

[Укажите лицензию]

## 👥 Авторы

[Укажите авторов]
