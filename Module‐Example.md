# Полный пример: модуль объявлений

Это не псевдокод: в репозитории есть два изолированных пакета CORE API 3. Основной модуль работает только со своими объявлениями, без мутаций данных OpenMU.

- [Исходники myopenmuweb.example](https://github.com/bogdasari4/MyOpenMuWeb/tree/main/App/ModulePackages/myopenmuweb.example)
- [Исходники myopenmuweb.example-consumer](https://github.com/bogdasari4/MyOpenMuWeb/tree/main/App/ModulePackages/myopenmuweb.example-consumer)
- [Инструкция сборки](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/EXAMPLES.md)
- [Коммит с примерами](https://github.com/bogdasari4/MyOpenMuWeb/commit/0f543680d00465f865a5b6c0f1c65d5d90a48f7d)

## Структура

```text
myopenmuweb.example/
  module.json
  Src/
    ExampleModule.php
    NoticeInterface.php
    NoticeService.php
    PublicPage.php
    AccountPage.php
    AdminScreen.php
    AdminAction.php
    StatusApi.php
    SummaryBlock.php
    Labels.php
    Migration/CreateNotices.php
  Templates/Public.html
  Templates/Account.html
  Templates/Admin.html
  Templates/Block.html
  Assets/Css/example.css
  Assets/Js/example.js
```

## Установка на тестовой CMS

Скачайте репозиторий, перейдите в каталог пакета, выполните:

```powershell
Compress-Archive -Path module.json,Src,Templates,Assets -DestinationPath ../example.zip
Get-FileHash ../example.zip -Algorithm SHA256
```

Для потребителя аналогично, только module.json и Src. В Admin → Modules → Install загрузите ZIP с независимо проверенным SHA-256. Включите основной модуль и, при желании, потребитель. Не устанавливайте в рабочую CMS без проверки на отдельной БД. Исходники лежат в App/ModulePackages; на сайт они не подключаются автоматически.

## Что проверить

| Возможность | Действие/ожидаемый эффект |
| --- | --- |
| Публичная страница | GET /example показывает список и кешированное количество объявлений |
| Личный кабинет | /account/example после входа показывает количество своих персонажей, статус доступности Wallet |
| Страница персонажа | /account/example-character требует выбранного персонажа |
| Админка | Extensions → Объявления: создать, изменить, удалить объявление, сохранить лимит списка |
| API | GET /api/example/status → JSON с текущим count |
| Assets | CSS оформляет записи, JS выставляет data-example-ready |
| Блок | SummaryBlock рендерится прямо на публичной странице и может подключаться к теме |
| События | На /example или /api/example/status: заголовок X-Example-Route; X-Example-Wallet показывает доступность сервиса |
| Потребитель | На /api/example/status заголовок X-Example-Consumer показывает доступность сервиса |
| Планировщик | Задача refresh обновляет агрегатный кеш с интервалом 60 с; кеш живёт 30 с |
| БД | Таблица myopenmuweb.ExampleNoticeItem создаётся миграцией |
| Отключение | Маршруты, ресурсы и регистрации исчезают; данные сохраняются |

## Исходники по назначению

| Файл | Назначение |
| --- | --- |
| [ExampleModule.php](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example/Src/ExampleModule.php) | Все 11 регистраций, 5 событий, зависимости |
| [NoticeService.php](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example/Src/NoticeService.php) | CRUD, валидация, запросы с параметрами |
| [AdminAction.php](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example/Src/AdminAction.php) | POST, проверка прав, настройки, 303 redirect |
| [PublicPage.php](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example/Src/PublicPage.php) | Модель публичного вывода, данные блока |
| [AccountPage.php](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example/Src/AccountPage.php) | Авторизация, персонажи, опциональный Wallet |
| [StatusApi.php](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example/Src/StatusApi.php) | JSON без приватных данных |
| [SummaryBlock.php](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example/Src/SummaryBlock.php) | Кеш, поставщик блока |
| [CreateNotices.php](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example/Src/Migration/CreateNotices.php) | Миграция |
| [ConsumerModule.php](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example-consumer/Src/ConsumerModule.php) | Потребитель сервиса |

## Проверки и ограничения

PHP 8.2 lint: 12/12; ModulePackageValidator(3): оба ZIP PASS. В изолированной копии реального ядра проверены runtime boot обоих пакетов, меню, маршруты, API, блок, настройки, ресурсы, задача, 5 событий, возможность получить опциональный сервис и отсутствие Wallet, компиляция 4 Twig-шаблонов и снятие регистраций. Живые SQL-миграции, HTTP CRUD и реальный OpenMU не исполнялись. Пример учебный, не бизнес-модуль для production; верхнее меню и размещение стороннего блока в общей теме требуют адаптации темы (см. [UI](https://github.com/bogdasari4/MyOpenMuWeb/wiki/Module-UI)).

Далее: [жизненный цикл](https://github.com/bogdasari4/MyOpenMuWeb/wiki/Module-Lifecycle), [маршруты](https://github.com/bogdasari4/MyOpenMuWeb/wiki/Module-Routes), [данные](https://github.com/bogdasari4/MyOpenMuWeb/wiki/Module-Data), [сервисы](https://github.com/bogdasari4/MyOpenMuWeb/wiki/Module-Services), [события](https://github.com/bogdasari4/MyOpenMuWeb/wiki/Module-Events), [шаблоны](https://github.com/bogdasari4/MyOpenMuWeb/wiki/Module-UI).