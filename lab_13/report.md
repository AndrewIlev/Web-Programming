# Лабораторна робота №13 — «Акустична варта»

## Посилання

- Репозиторій GitHub: https://github.com/AndrewIlev/Web-Programming
- Код лабораторної №13: https://github.com/AndrewIlev/Web-Programming/tree/main/lab_13
- Frontend: https://github.com/AndrewIlev/Web-Programming/tree/main/lab_13/frontend
- Backend: https://github.com/AndrewIlev/Web-Programming/tree/main/lab_13/backend
- Скриншоти: https://github.com/AndrewIlev/Web-Programming/tree/main/lab_13/screenshots
- Angular Static Site: URL буде додано після розгортання на Render.
- Backend Web Service: URL буде додано після розгортання на Render.

## Мета роботи

Створити full-stack застосунок «Акустична варта» на Angular 21.2, Express 5, Mongoose 9.13.2 і MongoDB Atlas. Реалізувати перегляд, пошук, фільтрацію, статистику та CRUD-операції над акустичними сенсорами.

## Використані технології

- Angular 21.2: standalone-компоненти, signals, HttpClient, FormsModule і Router.
- Express 5: REST API та обробка HTTP-запитів.
- Mongoose 9.13.2: схема, валідація, запити й aggregation pipelines.
- MongoDB Atlas: хмарне зберігання даних.
- Node.js і npm: локальний запуск, збірка та тестування.
- Render: планове розгортання backend Web Service і frontend Static Site.

## Структура проєкту

```text
lab_13/
├── frontend/
│   ├── angular.json
│   ├── package.json
│   ├── tsconfig.json
│   └── src/
│       ├── app/
│       │   ├── app.component.ts
│       │   ├── app.config.ts
│       │   ├── app.routes.ts
│       │   ├── models/sensor.ts
│       │   ├── services/sensor-api.service.ts
│       │   └── sensors/
│       └── environments/
├── backend/
│   ├── src/
│   ├── data/sensors.json
│   ├── scripts/seed.js
│   ├── test/
│   ├── examples/
│   ├── .env.example
│   └── package.json
├── screenshots/
└── report.md
```

## Реалізовані можливості

- перегляд сенсорів у таблиці та статистики на Dashboard;
- пошук за назвою або містом;
- фільтрація за статусом і сортування за датою, зарядом або шумом;
- створення нового сенсора;
- редагування існого сенсора за `_id`;
- видалення сенсора з підтвердженням;
- валідація значень заряду, шуму, статусу та обов'язкових полів;
- пагінація й пошук на backend;
- MongoDB aggregation pipelines для статистики;
- обробка помилок API та CORS;
- автоматичний seed лише для порожньої колекції;
- адаптивне відображення на мобільному екрані.

## Налаштування MongoDB Atlas

1. У Atlas вибрано наявний кластер.
2. Для database user перевірено права читання й запису для навчальної бази.
3. У Network Access додано поточну публічну IP-адресу.
4. Із Connect → Drivers отримано URI для Node.js.
5. Використано базу `acoustic_guard` і колекцію `sensors`.
6. Реальний URI та пароль не зберігаються в репозиторії або звіті.

## Локальний запуск

Backend:

```powershell
cd lab_13/backend
npm install
npm test
Copy-Item .env.example .env
npm start
```

Frontend:

```powershell
cd lab_13/frontend
npm install
npm start
```

Frontend доступний на `http://localhost:4200/sensors`, backend — на `http://localhost:3000`. У production-збірці `environment.ts` містить заглушку API URL; `environment.development.ts` використовує `http://localhost:3000/api/sensors`.

## Результати перевірок

### Інструменти та збірка

- Node.js: `v26.15.0`.
- npm: `11.21.3`.
- Backend `npm test`: **7/7 тестів пройшли**.
- Frontend `npm run build`: **успішно**.
- Створено `frontend/dist/acoustic-watch/browser/index.html`.
- Backend запуск: `MongoDB connected: acoustic_guard`, `Seed skipped` для непорожньої колекції, `HTTP port 3000`.
- Frontend локально доступний на `http://localhost:4200`.
- Після перевірки обидва сервери зупинено.

Примітка: встановлена версія Node.js `v26.15.0` виходить за рекомендований діапазон проєктів (`>=22 <25` для backend і `>=22.12 <23 || >=24 <25` для frontend). npm видав попередження engines, але код і збірка працюють.

### API-перевірка

| № | Перевірка | Результат |
|---:|---|---|
| 1 | `GET /health` | 200, `status: ok`, `database: connected` |
| 2 | `GET /api/sensors` | 200, масив із 29 записів у наявній колекції |
| 3 | `GET /api/sensors/search` | 200, об'єкт із `data` та `pagination` |
| 4 | `GET /api/sensors/statistics/summary` | 200, total 29, active 16, inactive 8, lowBattery 5 |
| 5 | Запит із `Origin: http://localhost:4200` | 200, `Access-Control-Allow-Origin: http://localhost:4200` |
| 6 | Створення `Demo-13` | 201, отримано `_id` |
| 7 | PATCH заряду на 15 | 200, batteryLevel 15 |
| 8 | GET створеного запису | 200 |
| 9 | DELETE створеного запису | 204, порожнє тіло |
| 10 | Повторний GET видаленого запису | 404 |
| 11 | Створення із batteryLevel 101 | 400 |

Тестовий запис `Demo-13` видалено. Інші документи не змінювалися.

### Перевірка UI

1. Відкрито `/sensors`; запити `GET /search` і `GET /statistics/summary` повернули 200.
2. Створено тимчасовий запис `Demo-13`; він з'явився в таблиці та MongoDB Atlas.
3. Після перезавантаження запис залишився, тобто дані зберігаються в Atlas, а не лише в браузері.
4. Редагування заряду з 50 до 15 виконано через PATCH; `_id` не змінився, лічильник низького заряду оновився.
5. Пошук за `Demo-13` і статусом `active` повернув відповідний запис.
6. Сортування за зарядом або шумом працює за спаданням.
7. Пошук неіснуючої назви повернув 200 і порожній список.
8. Значення заряду 101 не надсилається через невалідну форму.
9. Видалення спочатку скасовано, потім підтверджено; після підтвердження отримано DELETE 204 і запис зник.
10. Після зупинки backend UI показав помилку запиту; після повторного запуску й оновлення дані повернулися.

Dashboard використовує всю колекцію, а таблиця показує до 100 записів із загальною кількістю результатів.

## Розгортання на Render

Розгортання на Render ще не виконано під час підготовки звіту. Нижче наведено необхідні налаштування та перевірки, які потрібно виконати після створення сервісів.

### Backend Web Service

- Root Directory: `lab_13/backend`.
- Build Command: `npm ci --omit=dev`.
- Start Command: `npm start`.
- Health Check Path: `/health`.
- Environment variables: `MONGODB_URI`, `MONGODB_DB`, `SEED_ON_START`, `CORS_ORIGIN`, `NODE_VERSION`.
- `PORT` не задається вручну: Render надає його автоматично.
- Вихідні IP Web Service потрібно додати до Atlas Network Access.
- Після deploy перевірити `/health` і `/api/sensors/search`.

### Angular Static Site

- Root Directory: `lab_13/frontend`.
- Build Command: `npm ci --include=dev && npm run build`.
- Publish Directory: `dist/acoustic-watch/browser`.
- `environment.ts` потрібно налаштувати на HTTPS URL backend.
- `environment.development.ts` залишено з `http://localhost:3000/api/sensors`.
- Для Angular Router додано Rewrite `/*` → `/index.html`.
- Після deploy перевірити пряме відкриття `/sensors` і перезавантаження.

Фактичні URL Render ще не додано до звіту, тому що вони не були надані під час підготовки.

## Скриншоти

![Головна сторінка та Dashboard](screenshots/01-main-page.png)

![Network: запити до REST API](screenshots/02-network.png)

![Фільтрація та адаптивний вигляд](screenshots/03-filtering-mobile.png)

![Dashboard і Network](screenshots/04-dashboard-network.png)

![Головна сторінка на мобільному вигляді](screenshots/05-main-mobile.png)

![Створення або редагування сенсора](screenshots/06-create-edit.png)

![MongoDB Atlas: база acoustic_guard і колекція sensors](screenshots/07-atlas.png)

На скриншотах немає URI, паролів, токенів або інших секретів.

## Типові помилки

- `MongooseServerSelectionError`: перевірити Atlas Network Access, стан кластера, URI та права користувача.
- CORS або status 0: перевірити точний origin у `CORS_ORIGIN`, доступність backend і перезапуск сервера.
- 404 API: адреса має містити `/api/sensors`; перевірити `/health`.
- 400: перевірити JSON, діапазони значень, `status` і `ObjectId`.
- `npm ci` не працює: спочатку виконати `npm install` і зберегти `package-lock.json`.
- Помилка Node/TypeScript: використати сумісну версію Node.js.
- Render не знаходить `index.html`: перевірити Root Directory, Publish Directory і результат збірки.
- `/sensors` повертає 404 після reload: додати Rewrite `/*` → `/index.html`.
- Angular звертається до localhost після deploy: змінити `environment.ts` і повторити production deploy.

## Безпека

Це навчальний проєкт без авторизації. Публічний API дозволяє CRUD будь-кому, хто знає його URL; CORS не є засобом захисту від сторонніх HTTP-клієнтів. Не зберігати реальні дані, координати пристроїв або персональну інформацію. Використовувати окрему навчальну базу та вимикати сервіс після демонстрації.

Реальні URI MongoDB Atlas, паролі, імена користувачів і токени не додаються до звіту, коду чи скриншотів. Видаляються тільки власні тестові документи.

## Офіційна документація

- https://angular.dev/reference/versions
- https://angular.dev/guide/http
- https://angular.dev/tools/cli/build
- https://mongoosejs.com/
- https://www.mongodb.com/docs/atlas/connect-to-database-deployment/
- https://render.com/docs/web-services
- https://render.com/docs/static-sites
- https://render.com/docs/redirects-rewrites
- https://render.com/docs/free
