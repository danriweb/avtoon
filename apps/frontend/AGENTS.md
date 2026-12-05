## Описание пакета

`apps/frontend` (`@avtoon/frontend`) — клиентская часть корпоративного лендинга и B2B-портала заявок Avtoon. Общие правила монорепо описаны в корневом [AGENTS.md](../../AGENTS.md).

## Технический стек (Frontend)

- Next.js 16 (App Router, Turbopack), React 19, TypeScript 5
- Tailwind CSS v4 (`@import "tailwindcss"`)
- ESLint 9 + `eslint-config-next`, SVGR (`@svgr/cli`)

## Строгие правила кода (Frontend)

### Server vs Client Components

- По умолчанию все компоненты — **Server Components** (без директивы)
- `"use client"` добавлять **только** при наличии: хуков (`useState`, `useEffect`), браузерных API, обработчиков событий (`onClick` и т.д.)
- Никогда не помечать layout'ы и страницы как `"use client"` без крайней необходимости
- Данные получать в Server Components и передавать пропсами вниз

### Типизация компонентов и Next.js

- **Обязательно**: явные типы для пропсов компонентов (`interface Props { ... }`)
- Для async Server Components: `Promise<JSX.Element>` или просто возвращаемый тип из функции

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (от корня монорепо: `../../node_modules/next/dist/docs/`) before writing any code.

<!-- END:nextjs-agent-rules -->
