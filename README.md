# Горница · Архыз — Vercel-ready

## Запуск локально
npm install
npm run dev

## Сборка
npm run build

## Деплой на Vercel (через GitHub)
1) Залейте папку в новый GitHub-репозиторий.
2) На vercel.com → Add New → Project → Import Git Repository.
3) Framework: Vite (React). Build Command: `npm run build`. Output: `dist/`.
4) Deploy → получите прод-URL.

## Деплой на Vercel (через CLI, без GitHub)
npm install -g vercel
vercel login
vercel  # для превью
vercel --prod  # прод ссылка

В корне уже есть vercel.json с SPA rewrite.
