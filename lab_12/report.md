# Звіт до лабораторної роботи №12

## Тема
**Назва лабораторної роботи:** Операції CRUD та пошук даних з використанням агрегацій в MongoDB.

## Мета роботи
Навчитися підключати MongoDB до Express, описувати дані схемою Mongoose, виконувати CRUD, фільтрувати та сортувати документи, повертати сторінки результатів, будувати aggregation pipelines, перевіряти API і розгортати сервер на Render.

## Виконання роботи
- у репозиторій додано папку `lab_12` із проєктом `acoustic-watch-server`, масив датчиків замінено базою MongoDB Atlas;
- у MongoDB Atlas створено безкоштовний кластер, користувача бази даних, налаштовано IP Access List та отримано рядок підключення; пароль і URI у репозиторій не потрапляють (`.env` в `.gitignore`, у репозиторії лише `.env.example`);
- підключення до бази (`src/config/database.js`) виконується через `mongoose.connect()`, HTTP-сервер стартує лише після успішного підключення;
- описано схему та модель `Sensor` (`name`, `location`, `district`, `status`, `batteryLevel`, `noiseLevel`, `isOnline`, `timestamps`) з валідацією та індексами за `location`, `status`, `batteryLevel`;
- база наповнена 30 навчальними датчиками зі `data/sensors.json` (`npm run seed`, на Render через `SEED_ON_START=true`);
- реалізовано CRUD (`GET`, `POST`, `PUT`/`PATCH`, `DELETE` на `/api/sensors`) з перевіркою тіла запиту та `ObjectId`, коди 200, 201, 204, 400, 404, 500;
- додано пошук, фільтри, сортування та пагінацію у `GET /api/sensors` (`status`, `location`, `minBattery`, `maxBattery`, `minNoise`, `maxNoise`, `search`, `isOnline`, `sort`, `order`, `page`, `limit`);
- побудовано aggregation pipelines: загальна статистика (`$group`, `$cond`, `$avg`, `$max`), статистика за місцем розташування, за статусом, датчики з критичним зарядом (`$match`, `$sort`, `$set`, `$project`), датчики з найбільшим шумом (`$limit`) та розширений пошук через `$facet`;
- сервер розгорнуто на Render: змінено Root Directory на `lab_12`, додано змінні середовища `PORT`, `MONGODB_URI`, `MONGODB_DB`, `SEED_ON_START`, `CORS_ORIGIN`, у MongoDB Atlas дозволено доступ із Render та надано користувачу права на створення колекцій і запис даних.

## Результат
Опублікований сервер: [Переглянути лабораторну роботу №12](https://lab-web-e8eg.onrender.com/api/sensors)

Список датчиків із бази даних (`GET /api/sensors`, 200 OK):

![GET /api/sensors](./screen1.jpg)

Загальна статистика, отримана через aggregation pipeline (`GET /api/sensors/statistics/summary`, 200 OK):

![GET /api/sensors/statistics/summary](./screen2.jpg)

Колекція `sensors` у базі `acoustic_guard` у MongoDB Atlas (Data Explorer): 30 документів, 4 індекси:

![Колекція sensors у MongoDB Atlas](./screen3.jpg)

## Висновок
Під час роботи закріплено навички роботи з MongoDB у Node.js-застосунку: підключення Atlas через Mongoose, опис схеми та моделі, CRUD з валідацією, фільтрація, сортування та пагінація, а також побудова aggregation pipelines для статистики. Дані тепер зберігаються у хмарній базі й не втрачаються після перезапуску сервера. Сервер розгорнуто на Render зі змінними середовища, а рядок підключення не потрапляє до репозиторію.
