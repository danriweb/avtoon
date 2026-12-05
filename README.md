# Avtoon — Корпоративный лендинг и B2B-портал заявок

Пет-проект: B2B-веб-сервис в монорепозитории — публичный лендинг, приём структурированных заявок на услуги и отраслевые решения, личный кабинет клиента и рабочее пространство менеджера.

Реализован как демонстрация навыков FullStack-разработки.

## Структура монорепо (npm workspaces)

```text
avtoon/
├── apps/
│   ├── frontend/       # Next.js 16 (@avtoon/frontend)
│   └── backend/        # NestJS + TypeORM API (@avtoon/backend)
├── packages/
│   └── shared/         # Общие типы, enum-статусы и схемы валидации
├── package.json        # Корневые скрипты и настройки npm workspaces
└── README.md
```

Подробнее про фронтенд — в [apps/frontend/README.md](./apps/frontend/README.md).

## Цели и функциональность

- **Публичный лендинг**: презентация компании, услуг и отраслевых решений, форма обратной связи с выбором услуги.
- **Авторизация и RBAC**: разделение прав для ролей `CLIENT`, `MANAGER` и `ADMIN`, привязка гостевых заявок по email.
- **Жизненный цикл заявки**: обработка лидов по статусам `NEW` → `IN_PROGRESS` → `PROPOSAL_SENT` → `CLOSED` / `REJECTED` с историей изменений и комментариями.

## Технологический стек

- **Монорепо и качество кода**: npm workspaces, TypeScript 5, ESLint 9, Prettier + `prettier-plugin-tailwindcss`
- **Frontend** (`apps/frontend`): Next.js 16 (App Router), React 19, Tailwind CSS v4
- **Backend** (`apps/backend`): NestJS, PostgreSQL, TypeORM, Swagger (`/api/docs`)
- **Инфраструктура**: Docker Compose (`frontend`, `backend`, `postgres`)

## Начало работы

### 1. Установка зависимостей

Выполняйте из корня репозитория:

```bash
npm install
```

### 2. Переменные окружения

Настройте локальные переменные фронтенда на базе `apps/frontend/.env.example` (подробности в [apps/frontend/README.md](./apps/frontend/README.md)).

### 3. Запуск в режиме разработки

```bash
npm run dev:frontend
```

## Команды монорепо

- `npm run dev:frontend` — запуск dev-сервера фронтенда (`@avtoon/frontend`)
- `npm run dev:backend` — запуск dev-сервера бэкенда (`@avtoon/backend`)
- `npm run build` — сборка всех воркспейсов
- `npm run lint` — проверка ESLint во всех воркспейсах
- `npm run check` — проверка типов TypeScript во всех воркспейсах
- `npm run format` — запуск `format` во всех воркспейсах, где он определён

## Авторство дизайна

Оригинальный дизайн принадлежит компании **[Aston](https://astondevs.ru)**.  
Данный проект является учебной реализацией макета в образовательных целях и не используется в коммерческих целях.  
Все права на дизайн сохраняются за правообладателем.
