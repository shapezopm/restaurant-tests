# В ресторане — 10 тест-кейсов Playwright

В папке тестирование находятся сайт Laravel, сценарии Playwright и таблица тест-кейсов Excel.

## Запуск тестов в Windows

Если сайт уже настроен в OSPanel, можно скачать только [Start-QA.bat](https://raw.githubusercontent.com/shapezopm/restaurant-tests/main/Start-QA.bat). При первом запуске нужен Git for Windows. Батник скачивает фиксированную версию тестов из shapezopm/restaurant-tests в %LOCALAPPDATA%\RestaurantQA и повторно использует её. Для запуска без Git скачайте весь проект через Code → Download ZIP и распакуйте архив. На новом компьютере сначала настройте Laravel и MySQL по инструкции ниже.

Дважды щёлкните **Start-QA.bat** в корне репозитория. При первом запуске нужны интернет и Node.js с npm. Батник установит зависимости Playwright и Chromium, запустит PHP на 127.0.0.1:8012 и покажет все 10 сценариев в браузере. После остановки PHP откроется HTML-отчёт. Оставьте консоль открытой на время просмотра. Результаты последнего запуска находятся в тестирование/restraunt-tests/reports.

### Подготовка на новом компьютере

1. Установите PHP с pdo_mysql, Composer и Node.js. Запустите MySQL. Для PHP используется C:\OSPanel\modules\PHP-8.3\php.exe или php из PATH. Другой путь можно задать переменной QA_PHP.
2. В папке тестирование/restaurant-lab скопируйте .env.example в .env, выполните composer install и php artisan key:generate. Если локального .env нет, батник ищет готовый сайт в C:\OSPanel\home\restaurant-lab. Переменная QA_PROJECT позволяет указать другой путь.
3. Создайте отдельную базу MySQL restaurant_lab_qa_1224. Укажите в .env адрес MySQL и пользователя с доступом к этой базе. Если конфигурация Laravel закеширована, выполните php artisan config:clear.

Тесты изменяют записи в тестовой базе. Перед миграциями и загрузкой примеров батник проверяет фактическое имя базы. Существующие данные между запусками сохраняются.
