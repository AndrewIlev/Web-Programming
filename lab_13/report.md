# Лабораторна робота №13 — «Акустична варта»

## Посилання для Classroom

- Репозиторій GitHub: https://github.com/AndrewIlev/Web-Programming 
- Код лабораторної №13: https://github.com/AndrewIlev/Web-Programming/tree/main/lab_13
- Frontend Angular: https://github.com/AndrewIlev/Web-Programming/tree/main/lab_13/frontend
- Backend Express: https://github.com/AndrewIlev/Web-Programming/tree/main/lab_13/backend
- Звіт: https://github.com/AndrewIlev/Web-Programming/blob/main/lab_13/report.md
- Скриншоти: https://github.com/AndrewIlev/Web-Programming/tree/main/lab_13/screenshots
- Angular Static Site: **додати URL після розгортання на Render**
- Backend Web Service: **додати URL після розгортання на Render**

## Мета роботи

Створити full-stack застосунок «Акустична варта» на Angular 21.2, Express 5, Mongoose і MongoDB Atlas. Реалізувати перегляд, пошук, фільтрацію, статистику та CRUD-операції над акустичними сенсорами.

## Реалізовані можливості

- Angular 21.2: standalone-компоненти, signals, HttpClient, FormsModule і роутинг.
- Сторінка керування сенсорами: пошук, фільтрація за статусом, сортування й оновлення даних.
- Dashboard зі статистикою: загальна кількість, активні й неактивні сенсори, низький заряд, середні значення заряду й шуму, максимальний шум.
- Створення, редагування та видалення сенсорів через REST API.
- Express 5 + Mongoose: CRUD-маршрути, фільтрація, пошук, пагінація та агрегації.
- MongoDB Atlas: збереження даних у колекції `sensors`.
- Валідація даних на backend і frontend, обробка помилок API та CORS для локального frontend.
- Автоматичний seed демонстраційних датчиків при першому запуску.

## Архітектура

- `frontend/` — Angular-застосунок, який надсилає HTTP-запити до REST API.
- `backend/` — Express-сервер із моделями Mongoose, контролерами, маршрутами, seed-скриптом і тестами.
- MongoDB Atlas — хмарна база даних для зберігання сенсорів.
- `screenshots/` — доказові скриншоти роботи frontend, Network і MongoDB Atlas.

## Налаштування та запуск

1. Встановити Node.js і npm.
2. У `lab_13/backend` виконати `npm install`.
3. Створити `backend/.env` з `.env.example` та вказати власний URI MongoDB Atlas.
4. Запустити backend командою `npm start`.
5. У `lab_13/frontend` виконати `npm install`.
6. Запустити frontend командою `npm start`.
7. Відкрити `http://localhost:4200`.

Реальні URI, паролі й токени не зберігаються в репозиторії та не додаються до звіту.

## Результати перевірки

- Node.js: `v26.15.0`.
- npm: `11.21.3`.
- Backend-тести: `npm test` — **7 пройшли, 0 провалів**.
- Frontend-збірка: `npm run build` — **успішно**.
- Production-артефакт: `frontend/dist/acoustic-watch/browser/index.html`.
- Backend локально доступний на `http://localhost:3000`.
- Frontend локально доступний на `http://localhost:4200`.
- `.env` ігнорується Git; `.env.example` не ігнорується.
- `node_modules`, `dist`, `.angular` і `.env` не включені до Git-статусу.
- Після перевірки сервери зупинено.

## Скриншоти

![Головна сторінка та Dashboard](screenshots/01-main-page.png)

![Network: запити до REST API](screenshots/02-network.png)

![Фільтрація та адаптивний вигляд](screenshots/03-filtering-mobile.png)

![Dashboard і Network: статистика та запити](screenshots/04-dashboard-network.png)

![Головна сторінка на мобільному вигляді](screenshots/05-main-mobile.png)

![Створення або редагування сенсора](screenshots/06-create-edit.png)

![MongoDB Atlas: база acoustic_guard і колекція sensors](screenshots/07-atlas.png)

Скриншоти `02-network.png` і `04-dashboard-network.png` показують Network у різних станах сторінки. Для скорочення звіту достатньо одного з них.

## Безпека

Реальні URI MongoDB Atlas, паролі, імена користувачів і токени не додаються до звіту, коду чи скриншотів. Тестові записи видаляються лише після перевірки.
