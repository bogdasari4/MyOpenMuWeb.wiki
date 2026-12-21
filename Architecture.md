# Архитектура ядра

CORE-R1, API модулей 3. Ядро не зависит от конкретного установленного модуля; модули подключаются через реестры с владельцем.

```text
index.php → Kernel → ApplicationContext
                ├─ Request / RouteRegistry / Router
                ├─ PageAdapter → Renderer (Twig) → Response
                ├─ ActionHandler / ApiHandler → Response
                ├─ Services → Repositories → Database (PDO PostgreSQL)
                ├─ Registry / EventDispatcher / Scheduler
                └─ ModuleRegistry → ModuleLifecycle → ModuleRuntime
```

## Каталоги и границы

- `App/Core/` — инфраструктура и контракты ядра; `App/Pages` — публичные обработчики. `App/Core/Admin` и `Install` — служебные страницы.
- `App/Language/{code}` — основной словарь и уведомления. `Templates/OpenMu` — активная публичная тема; `App/Core/Template/System` — системные/административные шаблоны.
- `App/Package` — зависимости Composer (генерируются). `App/ModulePackages` — исходники доступных пакетов; `Modules/{id}` — установленные пакеты, управляемые Module Manager.
- `Storage` — состояние инсталляции, реестр, миграции, кеш, rate limit и scheduler. Не переносите этот каталог между разными инсталляциями без осознанного процесса миграции.

## HTTP

`Request` нормализует путь относительно точки монтирования. Web маршруты имеют тип `PAGE` (рендеринг Twig) или `ACTION` (только POST). API (`/api/...`) регистрируется отдельно. Маршрут страницы объявляет имя секции данных, класс обработчика и имя/namespace шаблона. `PageAdapter::getInfo(): array` возвращает модель представления; `requireUser()` проверяет авторизацию, `requireSelectedCharacter()` — выбор персонажа. Для собственных административных страниц используйте `AdminPage::requireAdmin()`/`adminData()`; принадлежность маршрута к меню не является авторизацией.

`Response` предоставляет `html()`, `binary()`, `redirect()`, статус, заголовки и тело. Для JSON допустим `new Response(json_encode($data, JSON_THROW_ON_ERROR), 200, ['Content-Type'=>'application/json; charset=UTF-8', 'Cache-Control'=>'no-store'])`. Web POST защищён CSRF; публичный изменяющий API должен объявлять CSRF-защиту. Дополнительные права проверяйте в обработчике. Не помещайте личную информацию в публично кешируемый ответ.

## Данные

`Database` предоставляет `fetchOne`, `fetchAll`, `execute` (число затронутых строк), `transaction`. Значения SQL передавайте именованными параметрами. Для операций над игроками используйте `CharacterService`, `AccountService`, `AuthService` и существующие репозитории. При изменении нескольких связанных записей используйте транзакцию и проверку количества обновлённых строк. Не обходите offline guard.

## Расширяемость

Регистрируемые владельцем маршруты, меню, API, шаблоны, блоки, конфиги, переводы, assets, слушатели, задачи и сервисы снимаются при rollback. Дубли имён/путей вызывают ошибку. Не патчите Core ради добавления обычной страницы: создайте модуль. `register()` выполняется при boot, а не только при установке; миграции и действия активации выносите из повторяющегося boot.

Подробности: [Modules](Modules), [Hooks](https://github.com/bogdasari4/MyOpenMuWeb/wiki/Modules#точки-расширения), [Templates](Templates). Реализация: `App/Core/Kernel.php`, `ApplicationContext.php`, `Database/Database.php`, `Module/ModuleRuntime.php`.
