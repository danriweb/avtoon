# Avtoon — Frontend (`@avtoon/frontend`)

Клиентская часть корпоративного лендинга и B2B-сервиса на Next.js (App Router). Реализована в составе пет-проекта как демонстрация навыков современной frontend-разработки.

## Технологии

- **Next.js 16** (App Router, Turbopack, Cache Components)
- **React 19**
- **TypeScript 5**
- **Tailwind CSS v4**
- **SVGR** (`@svgr/cli` для генерации React-компонентов из SVG)

## Начало работы

Зависимости устанавливаются из **корня монорепо** (`npm install`).

### Переменные окружения

Скопируйте `apps/frontend/.env.example` в `apps/frontend/.env.local` из корня репозитория и при необходимости измените значения:

```bash
cp apps/frontend/.env.example apps/frontend/.env.local
```

- `NEXT_PUBLIC_URL` — базовый URL сайта для метаданных и SEO (например, `https://avtoon.vercel.app`)

### Запуск в режиме разработки

Из корня монорепо:

```bash
npm run dev:frontend
```

Или напрямую из `apps/frontend`:

```bash
npm run dev
```

Приложение откроется на [http://localhost:3000](http://localhost:3000).

## Команды пакета

- `npm run dev` — dev-сервер с Turbopack
- `npm run build` — production-сборка
- `npm run start` — запуск production-сервера (порт 3010)
- `npm run lint` — проверка ESLint
- `npm run check` — проверка типов TypeScript
- `npm run format` — форматирование `src/` через Prettier
- `npm run icons` — генерация SVG-компонентов из `src/assets/icons/`

## Авторство дизайна

Оригинальный дизайн принадлежит компании **[Aston](https://astondevs.ru)**.  
Данный проект является учебной реализацией макета в образовательных целях и не используется в коммерческих целях.  
Все права на дизайн сохраняются за правообладателем.
