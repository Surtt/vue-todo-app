# CLAUDE.md

Этот файл предоставляет руководство для Claude Code (claude.ai/code) при работе с кодом в этом репозитории.

## Обзор проекта

Vue 3 приложение, построенное с TypeScript, Vite и Composition API. Использует Pinia для управления состоянием и Vue Router для маршрутизации.

## Команды разработки

**Запуск dev-сервера:**
```sh
pnpm dev
```

**Запуск тестов:**
```sh
pnpm test:unit              # Запуск всех unit-тестов с Vitest
vitest src/path/to/test.spec.ts  # Запуск отдельного тестового файла
```

**Сборка:**
```sh
pnpm build                  # Проверка типов + сборка для production
pnpm build-only             # Сборка без проверки типов
pnpm type-check             # Только проверка типов
```

**Линтинг и форматирование:**
```sh
pnpm lint                   # ESLint с автоисправлением
pnpm format                 # Форматирование через Prettier
```

**Предварительный просмотр production-сборки:**
```sh
pnpm preview
```

## Архитектура

**Точка входа приложения (src/main.ts):**
- Инициализирует Vue приложение с Pinia store и Vue Router
- Монтируется в элемент `#app`

**Управление состоянием:**
- Использует Pinia со stores в стиле Composition API
- Stores определены в `src/stores/` с использованием `defineStore()` с синтаксисом setup-функции
- Пример: `useCounterStore` демонстрирует реактивное состояние (`ref`), вычисляемые свойства и действия

**Маршрутизация:**
- Vue Router с history mode (`createWebHistory`)
- Маршруты определены в `src/router/index.ts`
- Поддерживает lazy-loaded компоненты маршрутов (например, страница About)

**Структура компонентов:**
- Single File Components (SFC) с синтаксисом `<script setup lang="ts">`
- Стили scoped по умолчанию
- Алиас пути `@` соответствует директории `src/`

**Тестирование:**
- Vitest с окружением jsdom
- Vue Test Utils для тестирования компонентов
- Тестовые файлы находятся в `src/components/__tests__/`

## Версия Node.js

Требуется Node.js `^20.19.0 || >=22.12.0`
