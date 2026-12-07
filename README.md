# Vox Agent

Бэкенд на NestJS и TypeScript. Для запуска нужны Node.js 24+ и npm.

```sh
npm ci
npm start
```

Для разработки используйте `npm run dev`. Сервер перезапускается при изменении исходников.

Для запуска собранного приложения выполните `npm run build`, затем `npm run start:prod`.

```sh
curl http://localhost:3000/health
```

Ответ сервера — `{"status":"ok"}`.
