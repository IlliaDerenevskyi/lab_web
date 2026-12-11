# Звіт до лабораторної роботи №13

## Тема
**Назва лабораторної роботи:** Angular-додаток з серверною частиною.

## Мета роботи
Навчитися будувати повний стек вебзастосунку: Angular-інтерфейс звертається через `HttpClient` до REST API на Express, який зберігає дані в MongoDB Atlas, перевіряти запити у DevTools → Network та розгортати клієнтську й серверну частини на Render.

## Посилання
- GitHub: [lab_13](https://github.com/IlliaDerenevskyi/lab_web/tree/main/lab_13)
- Angular (Static Site): [https://lab-web-1.onrender.com](https://lab-web-1.onrender.com/)
- REST API: [https://lab-web-e8eg.onrender.com/api/sensors](https://lab-web-e8eg.onrender.com/api/sensors)

## Виконання роботи
- у репозиторій додано папку `lab_13` із двома частинами: `backend` (Express 5, Mongoose, маршрути, aggregation pipelines із лабораторної №12) та `frontend` (Angular, standalone-компоненти, `HttpClient`, `FormsModule`, Router);
- backend запущено локально (`npm install`, `npm test`, `.env` із `MONGODB_URI`), перевірено `/health`, `/api/sensors/search` та `/api/sensors/statistics/summary`;
- frontend запущено локально (`npm start`, `http://localhost:4200/sensors`), адреса API береться з `src/environments/environment.development.ts`;
- у застосунку є Dashboard зі статистикою всіх сенсорів (усього, активні, неактивні, заряд нижче 20%, середній заряд і шум, максимальний шум), форма створення та редагування сенсора з валідацією, пошук за назвою або містом, фільтр за статусом, сортування та видалення з підтвердженням;
- перевірено створення, збереження після перезавантаження сторінки, редагування, пошук, сортування, порожній результат, валідацію форми (заряд більший за 100), видалення із скасуванням та підтвердженням, а також поведінку при зупиненому backend (повідомлення про помилку, після запуску дані повертаються);
- зміни документів перевірено в MongoDB Atlas → Data Explorer, а доступ до кластера налаштовано через IP Access List.
- backend розгорнуто на Render як Web Service (Root Directory `lab_13/backend`, Build `npm install`, Start `npm start`, змінні `MONGODB_URI`, `MONGODB_DB`, `SEED_ON_START`, `CORS_ORIGIN`);
- у `environment.ts` встановлено production-адресу API, Angular зібрано командою `npm run build` і розгорнуто на Render як Static Site (Root Directory `lab_13/frontend`, Publish Directory `dist/acoustic-watch/browser`), для Angular Router додано правило Rewrite `/*` → `/index.html`;
- у `CORS_ORIGIN` на backend додано origin розгорнутого Angular, після чого сайт отримує дані з API через HTTPS.

## Перевірки
| Операція | HTTP-статус | Результат |
|---|---|---|
| GET /search | 200 | список сенсорів зі сторінкою `data` та `pagination` |
| POST | 201 | створено сенсор, запис з'явився в таблиці та в Atlas |
| PATCH | 200 | змінено заряд, `_id` не змінився |
| DELETE | 204 | запис видалено після підтвердження |
| GET /statistics/summary | 200 | статистика всіх сенсорів на Dashboard |

## Результат
Головна сторінка застосунку з Dashboard, пошуком і формою:

![Головна сторінка](./screenshots/1.jpg)

Створення нового сенсора, запис з'явився в таблиці:

![Створення сенсора](./screenshots/2.jpg)

Фільтрація за містом (пошук «Львів»):

![Пошук і фільтрація](./screenshots/3.jpg)

Форма редагування сенсора («Змінити»):

![Редагування сенсора](./screenshots/6.jpg)

Кластер MongoDB Atlas, у якому зберігаються дані:

![MongoDB Atlas](./screenshots/4.jpg)

IP Access List у MongoDB Atlas:

![Network Access в Atlas](./screenshots/5.jpg)

Розгорнутий Angular-застосунок на Render (Static Site): Dashboard, форма та таблиця сенсорів із бази даних:

![Розгорнутий застосунок на Render](./screenshots/7.jpg)

Вкладка Network у DevTools:

![DevTools Network](./screenshots/8.jpg)

## Висновок
Під час роботи закріплено навички створення повного стека: Angular-клієнт із типізованим сервісом `HttpClient`, REST API на Express і база даних MongoDB Atlas. Реалізовано пошук, сортування, створення, редагування й видалення сенсорів, Dashboard зі статистикою та обробку помилок при недоступному API. Налаштовано змінні середовища та CORS, а секретні дані не потрапляють до репозиторію.
