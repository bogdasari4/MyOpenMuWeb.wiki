# Разработка модулей

Полное руководство по Module API 3 для MyOpenMuWeb CORE-R1: от первого модуля до расширяемого пакета с административным CRUD, API, БД, событиями и межмодульными сервисами. Все примеры относятся к существующему ядру.

## Оглавление

- [Быстрый старт](#быстрый-старт)
- [Точки расширения](#точки-расширения)
- [Полный демонстрационный модуль](#полный-демонстрационный-модуль)
- [Манифест и жизненный цикл](#манифест-и-жизненный-цикл)
- [Маршруты меню и API](#маршруты-меню-и-api)
- [Миграции данные настройки и кеш](#миграции-данные-настройки-и-кеш)
- [Сервисы ядра](#сервисы-ядра)
- [События и планировщик](#события-и-планировщик)
- [Шаблоны блоки ресурсы и переводы](#шаблоны-блоки-ресурсы-и-переводы)

## Быстрый старт

API модулей **3**. Ниже пример `example.welcome`: отдельная страница и перевод без изменений ядра.

### 1. Структура пакета

```text
module.json
Src/
  WelcomeModule.php
  WelcomePage.php
Templates/
  Welcome.html
```

`module.json` лежит **в корне ZIP**, а не внутри дополнительной папки. ID — строчные буквы/цифры с сегментами через `.`, `-`; `core` зарезервирован. Namespace должен быть уникальным и завершаться `\`, `App\`, `Composer\`, `Symfony\`, `Twig\`, `Psr\`, `PHPMailer\` зарезервированы. Версия — SemVer (`1.0.0`). `coreApi` должен точно совпадать с ядром.

```json
{
  "id": "example.welcome",
  "name": "Welcome",
  "version": "1.0.0",
  "coreApi": 3,
  "entry": "Example\\Welcome\\WelcomeModule",
  "autoload": { "namespace": "Example\\Welcome\\", "path": "Src" },
  "dependencies": {},
  "optionalDependencies": {},
  "migrations": {}
}
```

### 2. Точка входа `Src/WelcomeModule.php`

```php
<?php
declare(strict_types=1);
namespace Example\Welcome;

use App\Core\Module\{ModuleContext, ModuleInterface, ModuleLifecycleContext};
use App\Core\Routing\Route;

final class WelcomeModule implements ModuleInterface
{
    public function id(): string { return 'example.welcome'; }
    public function coreApiVersion(): int { return 3; }
    public function register(ModuleContext $context): void
    {
        $ext = $context->extensions();
        $ext->templates();
        $ext->translations(45, ['title' => 'Welcome']);
        $ext->translations(570, ['title' => 'Добро пожаловать']);
        $ext->route(new Route(
            name: 'example.welcome.page', methods: ['GET', 'HEAD'],
            pattern: '/welcome', type: Route::PAGE,
            handler: WelcomePage::class, pageName: 'welcome',
            templateName: 'Welcome.html', templateNamespace: 'example.welcome'
        ));
    }
    public function activate(ModuleLifecycleContext $context): void {}
    public function deactivate(ModuleLifecycleContext $context): void {}
}
```

### 3. Страница `Src/WelcomePage.php`

```php
<?php
declare(strict_types=1);
namespace Example\Welcome;

use App\Core\Adapter\PageAdapter;

final class WelcomePage extends PageAdapter
{
    public function getInfo(): array
    {
        return ['title' => $this->app->translator->get('title', 'Welcome', 'example.welcome')];
    }
}
```

`Templates/Welcome.html`:

```twig
<h1>{{ page.welcome.title }}</h1>
<a href="{{ url('/') }}">Home</a>
```

### 4. Сборка и установка

Из каталога пакета создайте ZIP (`module.json`, `Src/`, `Templates/` в корне). Например `zip -r welcome.zip module.json Src Templates` (в Windows можно использовать 7-Zip). Рассчитайте хеш `sha256sum welcome.zip`, в PowerShell — `Get-FileHash welcome.zip -Algorithm SHA256`. В Admin → Modules → Install загрузите ZIP и проверенное значение SHA-256, затем включите модуль и откройте `/welcome`. Не устанавливайте ZIP вручную в `Modules/`: каталог уже существующего пакета под этим ID блокирует штатную установку. Валидатор ограничивает архив 25 MiB, 1000 записей, файл 10 MiB и суммарный распакованный размер 50 MiB; опасные пути и неподдерживаемые структуры отклоняются.

### 5. Миграции и жизненный цикл

Для данных модуля объявите в манифесте `"databasePrefix": "Welcome"` и `"migrations": {"001_create": "Example\\Welcome\\Migration\\Create"}`. Класс `Src/Migration/Create.php`:

```php
<?php
declare(strict_types=1);
namespace Example\Welcome\Migration;

use App\Core\Module\{ModuleMigrationInterface, ModuleLifecycleContext};

final class Create implements ModuleMigrationInterface
{
    public function up(ModuleLifecycleContext $context): void
    {
        $table = $context->table('Message');
        $context->database()->execute("CREATE TABLE {$table} (\"Id\" text PRIMARY KEY, \"Body\" text NOT NULL)");
    }
}
```

`table('Message')` возвращает безопасное имя `"myopenmuweb"."WelcomeMessage"`. Префикс не может пересекаться с другим владельцем и Core. Миграции выполняются в порядке объявления в транзакции при включении/обновлении и записываются в журнал. Не изменяйте уже применённую миграцию; добавляйте новую. При незавершённой/неудачной миграции нужна ручная диагностика, а не стирание журнала.

- `activate()` после успешных миграций — разовые действия включения; `deactivate()` — действия отключения. Методы делайте безопасными при повторном вызове. `register()` — регистрации при каждом boot включённого модуля, без миграций и необратимых действий.
- `dependencies` — обязательные версии; `optionalDependencies` — интеграция при наличии совместимого включённого поставщика. Поддерживаются `*`, точная версия, `^`, `~`, сравнения и их AND через пробел (например `>=1.0.0 <2.0.0`).
- `activate`/`deactivate` получают `ModuleLifecycleContext`, содержащий `database()`, `table()`, `dataPath()`, `cache()`, `paths()`, `config()`. `dataPath()` предназначен для собственных данных модуля.

Другой готовый пример из проекта: [WalletModule.php](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.wallet/Src/WalletModule.php). См. [Точки расширения](#точки-расширения) и [Templates](Templates).

## Точки расширения

Core различает регистрацию возможностей через ModuleContext::extensions() и подписку на события listen(). Все 11 методов ModuleExtensions возвращают void.

| Метод `ModuleExtensions` | Назначение |
| --- | --- |
| `route(Route $route)` | Web маршрут |
| `menu(string $group, MenuItem $item)` | пункт меню |
| `api(ApiRoute $route)` | отдельный API маршрут |
| `templates(bool $prepend = false)` | Twig namespace модуля, каталог `Templates` |
| `block(string $name, BlockProvider $provider)` | поставщик данных блока |
| `config(array $defaults)` | настройки модуля по умолчанию |
| `translations(int $languageCode, array $messages)` | переводы модуля |
| `assets()` | namespace ресурсов `Assets` |
| `listen(string $event, string $listenerId, callable $listener, int $priority = 0)` | слушатель события |
| `schedule(ScheduledTask $task)` | периодическая задача |
| `provide(string $name, object $service)` | сервис для модульного взаимодействия |

Имена маршрутов, пунктов меню, API, блоков, задач должны совпадать с ID модуля или начинаться с `id.`; owner снимает регистрации при rollback. Для событий ID слушателя уникален в пределах owner и события. `rollback()` — инфраструктурный метод снятия регистраций, не предназначен для обычного register.

## Полный демонстрационный модуль

Это не псевдокод: в репозитории есть два изолированных пакета CORE API 3. Основной модуль работает только со своими объявлениями, без мутаций данных OpenMU.

- [Исходники myopenmuweb.example](https://github.com/bogdasari4/MyOpenMuWeb/tree/main/App/ModulePackages/myopenmuweb.example)
- [Исходники myopenmuweb.example-consumer](https://github.com/bogdasari4/MyOpenMuWeb/tree/main/App/ModulePackages/myopenmuweb.example-consumer)
- [Инструкция сборки](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/EXAMPLES.md)
- [Коммит с примерами](https://github.com/bogdasari4/MyOpenMuWeb/commit/0f543680d00465f865a5b6c0f1c65d5d90a48f7d)

### Структура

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

### Установка на тестовой CMS

Скачайте репозиторий, перейдите в каталог пакета, выполните:

```powershell
Compress-Archive -Path module.json,Src,Templates,Assets -DestinationPath ../example.zip
Get-FileHash ../example.zip -Algorithm SHA256
```

Для потребителя аналогично, только module.json и Src. В Admin → Modules → Install загрузите ZIP с независимо проверенным SHA-256. Включите основной модуль и, при желании, потребитель. Не устанавливайте в рабочую CMS без проверки на отдельной БД. Исходники лежат в App/ModulePackages; на сайт они не подключаются автоматически.

### Что проверить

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

### Исходники по назначению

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

### Проверки и ограничения

PHP 8.2 lint: 12/12; ModulePackageValidator(3): оба ZIP PASS. В изолированной копии реального ядра проверены runtime boot обоих пакетов, меню, маршруты, API, блок, настройки, ресурсы, задача, 5 событий, возможность получить опциональный сервис и отсутствие Wallet, компиляция 4 Twig-шаблонов и снятие регистраций. Живые SQL-миграции, HTTP CRUD и реальный OpenMU не исполнялись. Пример учебный, не бизнес-модуль для production; верхнее меню и размещение стороннего блока в общей теме требуют адаптации темы (см. [Шаблоны, блоки, ресурсы и переводы](#шаблоны-блоки-ресурсы-и-переводы)).

## Манифест и жизненный цикл

| Поле module.json | Тип | Значение |
| --- | --- | --- |
| id | string | Уникальный внешний ID, строчные буквы/цифры с сегментами . и - |
| name | string | Имя в менеджере |
| version | string | SemVer |
| coreApi | int | 3, точное совпадение с CORE_MODULE_API |
| entry | string | FQCN класса ModuleInterface, без обязательных параметров конструктора |
| autoload.namespace | string | Уникальный namespace с завершающим обратным слешем |
| autoload.path | string | Относительный путь, обычно Src |
| dependencies | object | Обязательные поставщики: ID → ограничение версии |
| optionalDependencies | object | Опциональные поставщики: ID → ограничение версии |
| migrations | object | ID миграции → FQCN класса ModuleMigrationInterface |
| databasePrefix | string/null | Уникальный префикс собственных таблиц; после объявления не меняется |

```json
{
  "id": "myopenmuweb.example",
  "name": "Example — Notices",
  "version": "1.0.0",
  "coreApi": 3,
  "entry": "MyOpenMuWeb\\Example\\ExampleModule",
  "autoload": {"namespace": "MyOpenMuWeb\\Example\\", "path": "Src"},
  "dependencies": {},
  "optionalDependencies": {"myopenmuweb.wallet": "^1.0.2"},
  "migrations": {"001_notices": "MyOpenMuWeb\\Example\\Migration\\CreateNotices"},
  "databasePrefix": "ExampleNotice"
}
```

Резервированы core, namespace App/Composer/Symfony/Twig/Psr/PHPMailer. Ограничения версий: *, точная версия, ^, ~, сравнения и AND через пробел. Один ID нельзя указать одновременно как обязательный и опциональный. Обязательная зависимость блокирует включение при отсутствии совместимого включённого поставщика. Опциональная не должна ломать потребителя.

### ModuleInterface

```php
public function id(): string;
public function coreApiVersion(): int;
public function register(ModuleContext $context): void;
public function activate(ModuleLifecycleContext $context): void;
public function deactivate(ModuleLifecycleContext $context): void;
```

id и coreApiVersion соответствуют манифесту. register вызывается при boot включённого модуля; в нём только регистрации, не миграции и операции начисления. activate выполняется после миграций при включении, deactivate — при отключении. Делайте lifecycle повторяемым и безопасным. В случае ошибки boot ядро снимает регистрации владельца.

### Порядок операций

1. ZIP проверяется валидатором (25 MiB, 1000 записей, 10 MiB на файл, 50 MiB после распаковки); SHA-256 проверяется при установке.
2. Install регистрирует пакет; состояние installed ещё не означает выполнение register.
3. Enable проверяет зависимости, принадлежность префикса, применяет миграции и lifecycle.
4. Каждый boot загружает включённые модули в порядке зависимостей; ошибка может перевести модуль в broken.
5. Disable снимает регистрации и сохраняет данные.
6. Update — через Module Manager: увеличьте версию, не меняйте уже применённую миграцию и databasePrefix. Сделайте резервную копию.
7. Uninstall после отключения: Preserve сохраняет данные и принадлежность префикса; Purge удаляет принадлежащие модулю данные и таблицы. Не используйте Purge на рабочей БД для экспериментов.

### ModuleLifecycleContext

| Метод | Результат |
| --- | --- |
| id() | string, ID пакета |
| table(suffix) | string, безопасное имя таблицы |
| dataPath() | string, каталог собственных данных |
| paths() | Paths, системные пути |
| config() | ConfigRepository, системные конфиги |
| cache() | CacheFactory |
| database() | Database |

Миграция [CreateNotices](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example/Src/Migration/CreateNotices.php) использует только свой префикс. Дополнительные файлы храните в dataPath(), а не в каталоге кода. Не манипулируйте системным реестром и журналом миграций вручную. [База данных](#миграции-данные-настройки-и-кеш).

## Маршруты меню и API

### route(Route $route): void

Регистрирует web-маршрут. Конструктор Route: name, methods, pattern, type, handler, pageName, subPageName, subPageHandler, templateName, templateNamespace, standalone. Последние шесть — опциональные (для PAGE модель и шаблон обязательны при рендеринге). Имя принадлежит модулю, методы GET/HEAD/POST, ACTION только POST. Pattern допускает параметры {name}.

```php
$ext->route(new Route(self::ID . '.public', ['GET', 'HEAD'], '/example', Route::PAGE,
    PublicPage::class, 'example', templateName: 'Public.html', templateNamespace: self::ID));
```

PublicPage extends PageAdapter: getInfo(): array → page.example в Twig. Методы requireUser(): array и requireSelectedCharacter(): array проверяют сессию и перенаправляют при отсутствии пользователя/персонажа; parameter(name, default) читает параметр маршрута. pageConfig() возвращает настройки страницы при наличии, cache(config) создаёт CacheStore, text(path, default) читает системный перевод. В модуле для своего словаря используйте translator->get(path, default, ID).

#### Вложенная страница аккаунта

```php
$ext->route(new Route(self::ID . '.account', ['GET', 'HEAD'], '/account/example', Route::PAGE,
    \App\Pages\Account::class, 'account', self::ID . '.account', AccountPage::class,
    'Account.html', self::ID));
```

PageAdapter вложенной страницы получает собственную модель через attribute(page.account, 'myopenmuweb.example.account') в Twig. Совпадение subPageName и ID меню обязательно для стандартной страницы Account. Для character menu дополнительно requireSelectedCharacter().

#### Админская страница и POST

```php
$ext->route(new Route(self::ID . '.admin', ['GET', 'HEAD'], $context->adminPath('example'), Route::PAGE,
    AdminScreen::class, 'admin', templateName: 'Admin.html', templateNamespace: self::ID, standalone: true));
$ext->route(new Route(self::ID . '.save', ['POST'], $context->adminPath('example/save'), Route::ACTION, AdminAction::class));
```

[AdminScreen](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example/Src/AdminScreen.php) наследует AdminPage; requireAdmin() и adminData(active, data) защищают доступ и дают системный layout. ActionHandler::handle(ApplicationContext $app, RouteMatch $route): Response. [AdminAction](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example/Src/AdminAction.php) проверяет isAdminAuthenticated, читает postString, валидирует данные, возвращает 303 redirect. Core проверяет CSRF web POST; форма содержит _csrf. Скрытый путь не заменяет авторизацию.

### menu(string $group, MenuItem $item): void

MenuItem(id, link, position, requiresLogin=false, label=null). position — порядок; requiresLogin фильтрует видимость, не права. Для каждой группы:

| Группа | Пример регистрации (ID с префиксом) |
| --- | --- |
| header | new MenuItem(self::ID . '.header', '/example', 90, false, $label) |
| ranking | new MenuItem(self::ID . '.ranking', '/example', 90, false, $label) |
| account.user | new MenuItem(self::ID . '.account', '/account/example', 90, true, $label) |
| account.character | new MenuItem(self::ID . '.character', '/account/example-character', 90, true, $label) |
| admin.extensions | new MenuItem(self::ID, 'example', 90, false, $label) |

Admin link относительно приватного adminPath. Header в примере закомментирован до добавления fallback метки темы ([Шаблоны, блоки, ресурсы и переводы](#шаблоны-блоки-ресурсы-и-переводы)). Остальные четыре регистрации включены. Маршрут регистрируется отдельно.

### api(ApiRoute $route): void

ApiRoute(name, methods, path, handler, localOnly=false, publicCacheSeconds=0, corsOrigins=[], csrfProtected=false). Точный path; GET/HEAD/POST/PUT/PATCH/DELETE. Изменяющий публичный API требует csrfProtected: true и фактическую проверку авторизации внутри handler. CSRF передаётся X-CSRF-Token или _csrf; localOnly ограничивает loopback, CORS — явные origins, publicCacheSeconds — только публичные данные.

```php
$ext->api(new ApiRoute(self::ID . '.status', ['GET','HEAD'], '/api/example/status', StatusApi::class));
```

[StatusApi](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example/Src/StatusApi.php) реализует ApiHandler::handle(ApplicationContext $app): Response, возвращает JSON {count: N}, Content-Type application/json, Cache-Control no-store. Response предоставляет html(), binary(), redirect(), status(), body(), headers(), setHeader(), addHeader(). Не выводите секреты или аккаунтные данные через публичный API.

## Миграции данные настройки и кеш

### databasePrefix и миграция

В манифесте ExampleNotice, у миграции 001_notices класс CreateNotices implements ModuleMigrationInterface. Контракт up(ModuleLifecycleContext $context): void. Внутри:

```php
$table = $context->table('Item');
$context->database()->execute("CREATE TABLE {$table} (\"Id\" text PRIMARY KEY, \"Body\" text NOT NULL, \"CreatedAt\" timestamptz NOT NULL DEFAULT CURRENT_TIMESTAMP)");
```

Это таблица "myopenmuweb"."ExampleNoticeItem". Core создаёт схему, проверяет владельца, оборачивает каждую миграцию в транзакцию и ведёт журнал. Не изменяйте применённую миграцию; добавьте новую с новым ID. При ошибке разберите журнал и БД, не стирайте состояние вручную. Не оборачивайте миграцию во вложенную transaction: ядро не поддерживает вложенные транзакции.

### Database

| Сигнатура | Результат |
| --- | --- |
| fetchOne(string $sql, array $params = []): array\|false | Первая строка или false |
| fetchAll(string $sql, array $params = []): array | Все строки |
| execute(string $sql, array $params = []): int | Число затронутых строк |
| transaction(callable $operation): mixed | Результат callback; исключение вызывает rollback |
| ensureSchema(string $schema): void | Создать схему при отсутствии (обычно делает ядро) |
| baseTablesByPrefix(string $schema, string $prefix): array | Список таблиц по префиксу |
| dropTables(string $schema, array $tables): void | Удаление указанных таблиц (для ядра/осознанного обслуживания) |
| testConnection(array $settings): void | Проверка соединения и поверхности OpenMU; исключение при ошибке |

Не используйте dropTables для обхода Module Manager. SQL-значения передавайте параметрами. Имена таблиц формируются через table(), не из HTTP ввода. Пример CRUD из NoticeService:

```php
$db->execute("INSERT INTO {$table} (\"Id\", \"Body\") VALUES (:id, :body)", ['id'=>$id, 'body'=>$body]);
$db->fetchAll("SELECT \"Id\" AS id, \"Body\" AS body FROM {$table}");
$db->execute("UPDATE {$table} SET \"Body\" = :body WHERE \"Id\" = :id", ['id'=>$id,'body'=>$body]);
$db->execute("DELETE FROM {$table} WHERE \"Id\" = :id", ['id'=>$id]);
```

Пример проверяет длину текста (макс. 2000 байт), формат ID, лимит 1–100, использует исключительно собственные таблицы. Для нескольких зависимых изменений используйте transaction и проверяйте число изменённых записей. На сайте CRUD доступен только администратору через защищённый POST. Реальные SQL операции демонстрационного пакета ещё не проверены на живой БД.

### config(array $defaults): void

```php
$ext->config(['limit' => 10]);
$current = $context->settings(); // array
// Только после валидации в защищённом обработчике:
$context->saveSettings(['limit' => 25]); // array, применённые настройки
```

config() объявляет JSON-совместимые значения и типы, settings() возвращает объединение defaults и overrides, saveSettings заменяет overrides. Неизвестные ключи/несовместимые типы отклоняются. В AdminAction через ApplicationContext используется тот же ConfigRegistry::save(ID, overrides). Не путайте системный ModuleContext::config() с настройками модуля. Хранилище — собственный config.json в Storage/Modules; сохраняйте через API, не редактируйте при каждом boot.

### cache(): CacheFactory

CacheFactory::create(array $config): CacheStore; CacheStore::get(callable $callback): mixed. Callback принимает конфиг. Используйте subdir и setName, принадлежащие модулю; lifetime в секундах. В [SummaryBlock](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example/Src/SummaryBlock.php):

```php
$config = ['cache'=>['setName'=>'example.notice.count','subdir'=>'ExampleNotice','lifetime'=>30]];
$count = $app->cache->create($config)->get(fn(array $cfg): int => $service->count());
```

Количество в блоке может отставать до 30 секунд; API count читается непосредственно из БД. Не используйте глобальный clear()/prune() для обычного кеша модуля; они работают по пространствам Core. Персональные данные не кешируйте общим ключом. [Задачи](#события-и-планировщик).

## Сервисы ядра

### ModuleContext: полный список публичных методов

| Сигнатура | Что возвращает |
| --- | --- |
| id(): string | ID модуля |
| table(string $suffix): string | Квалифицированное имя собственной таблицы |
| extensions(): ModuleExtensions | 11 регистраций ([Точки расширения](#точки-расширения)) |
| config(): ConfigRepository | Системные конфиги |
| adminPath(string $suffix = ''): string | Приватный путь админки |
| optionalService(string $moduleId, string $name, string $contract): ?object | Совместимый доступный опциональный сервис или null |
| settings(): array | Настройки своего модуля |
| saveSettings(array $overrides): array | Сохранённые настройки |
| translator(): Translator | Переводы |
| cache(): CacheFactory | Кеш |
| database(): Database | PDO-обёртка |
| auth(): AuthService | Авторизация |
| account(): AccountService | Работа с аккаунтом |
| character(): CharacterService | Персонажи |
| guild(): GuildService | Гильдии |
| ranking(): RankingService | Рейтинги |
| server(): ServerService | Информация о серверах |

### Публичные методы игровых сервисов

Все сигнатуры соответствуют текущему Core; не вызывайте изменяющие операции без проверок пользователя, CSRF, принадлежности персонажа и настроек. Возвращаемые массивы лучше обрабатывать через существующие страницы и валидировать поля.

| Сервис | Метод | Результат |
| --- | --- | --- |
| Auth | register(loginName, password, email): bool | Регистрация |
| Auth | authenticate(loginName, password): array\|false | Авторизация; пароль не логировать |
| Account | characters(accountId): array | Персонажи аккаунта |
| Account | selectCharacter(accountId, name): array\|false | Принадлежащий аккаунту персонаж |
| Account | changePassword(accountId, currentPassword, newPassword): bool | Смена пароля |
| Character | reset(accountId, characterId, array resetConfig, bool execute=false): array | Проверка/выполнение reset |
| Character | addStats(accountId, characterId, array addStatsConfig, mixed data=null): array | Проверка/распределение очков |
| Character | teleport(accountId, characterId, int warpIndex): void | Телепорт с guard |
| Character | publicTeleportDestinations(accountId, characterId): array | Разрешённые места |
| Character | adminTeleportOptions(array configured): array | Опции для админа |
| Character | resetClassLabels(array classIds): array | Метки классов |
| Character | fullCharacterInfo(name): array | Публичная информация |
| Guild | fullGuildInformation(name): array | Информация гильдии |
| Ranking | characters(?array config=null): array | Рейтинг персонажей |
| Ranking | guilds(?array config=null): array | Рейтинг гильдий |
| Server | serverConfigurationInfo(configurationId): array | Конфигурация сервера |
| Server | sideServerInfo(): array | Состояние серверов для блока |

Параметры ID, имени, пароля и email имеют тип string. В демонстрации безопасный read-only пример использует аккаунт из авторизованной сессии:

```php
$user = $this->requireUser();
$characters = $this->app->account->characters((string) $user['id']);
```

В register доступен $context->account()->characters($accountId), но не выполняйте пользовательские запросы без необходимости при каждом boot. Reset/Add Stats/Teleport вызывайте осознанно по существующему контракту и официальному offline guard, не имитируйте SQL напрямую. [OpenMU](https://github.com/bogdasari4/MyOpenMuWeb/wiki/OpenMU).

### provide(string $name, object $service): void

Поставщик реализует узкий интерфейс, а не раскрывает всю БД:

```php
interface NoticeInterface { public function count(): int; }
// В register:
$service = new NoticeService($context->database(), $context->table('Item'));
$ext->provide('notices', $service);
```

Потребитель в module.json объявляет "optionalDependencies": {"myopenmuweb.example": "^1.0.0"}, затем в register:

```php
$notices = $context->optionalService('myopenmuweb.example', 'notices', NoticeInterface::class);
if ($notices !== null) {
    // В нужном обработчике: $count = $notices->count();
}
```

Возвращается null, если поставщика нет, он отключён, несовместим или не загружен. При наличии объекта с несовместимым контрактом — исключение. Не запрашивайте сервис без объявленной optionalDependencies. Независимый пример [ConsumerModule.php](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example-consumer/Src/ConsumerModule.php) проверяет доступность через HTTP-заголовок; данные не изменяет.

Аналогично основной пример получает WalletInterface при наличии Wallet ^1.0.2; на странице аккаунта показывает только доступность. Контракт баланса/начисления/списания — [Wallet](https://github.com/bogdasari4/MyOpenMuWeb/wiki/Wallet). Не начисляйте валюту во время register или GET.

### Остальные методы

Свой конфиг и кеш: [Миграции, данные, настройки и кеш](#миграции-данные-настройки-и-кеш). translator()->get(path, default, namespace), format(path, parameters, default, namespace), languageCode(): int, defaultLanguageCode(): int, htmlLanguage(): string, languages(): array. Для модульных переводов namespace = ID. Системный ConfigRepository::get(name): array и save(name,data,mode=0640): void не предназначены для перезаписи чужих настроек.

## События и планировщик

### listen(string $event, string $listenerId, callable $listener, int $priority = 0): void

Регистрирует callback, принадлежащий модулю. ID уникален в пределах owner и события. Callback принимает один объект payload; возвращаемый результат не используется. Больший priority выполняется раньше, при одинаковом — порядок регистрации. Исключения не подавляются диспетчером; держите обработчик быстрым, безопасным и не записывайте секреты.

| Константа EventDispatcher | Строка | Payload |
| --- | --- | --- |
| CORE_BOOTED | core.booted | ApplicationContext |
| HTTP_REQUEST | core.http.request | Request |
| WEB_ROUTE_MATCHED | core.web.route.matched | RouteMatch |
| API_ROUTE_MATCHED | core.api.route.matched | ApiRoute |
| HTTP_RESPONSE | core.http.response | Response |

### Практические примеры всех событий

Ниже сокращённый фрагмент register с импортами App\Core\Event\EventDispatcher, App\Core\ApplicationContext, App\Core\Http\Request/Response, App\Core\Routing\RouteMatch, App\Core\Registry\ApiRoute. В полном коде захватывается опциональный Wallet и используются отдельные заголовки диагностики; пример не меняет чужие страницы.

```php
$booted = false; $demo = false; $matched = '';
$ext->listen(EventDispatcher::CORE_BOOTED, 'boot', static function (ApplicationContext $app) use (&$booted): void {
    $booted = true;
});
$ext->listen(EventDispatcher::HTTP_REQUEST, 'request', static function (Request $request) use (&$demo): void {
    $demo = in_array($request->path(), ['/example','/api/example/status'], true);
});
$ext->listen(EventDispatcher::WEB_ROUTE_MATCHED, 'web', static function (RouteMatch $match) use (&$matched): void {
    if ($match->route->name === self::ID . '.public') $matched = 'web';
});
$ext->listen(EventDispatcher::API_ROUTE_MATCHED, 'api', static function (ApiRoute $route) use (&$matched): void {
    if ($route->name === self::ID . '.status') $matched = 'api';
});
$ext->listen(EventDispatcher::HTTP_RESPONSE, 'response', static function (Response $response) use (&$booted,&$demo,&$matched): void {
    if ($booted && $demo && $matched !== '') $response->setHeader('X-Example-Route', $matched);
});
```

Ожидаемый результат: на GET /example заголовок X-Example-Route: web, на GET /api/example/status — api. Это диагностический пример, не универсальный механизм бизнес-операций. WEB_ROUTE_MATCHED/API_ROUTE_MATCHED означают совпадение маршрута, не успешную транзакцию. Ядро не публикует отдельные события Reset, Teleport, начисления Wallet и т.п.; не используйте выдуманные хуки.

### schedule(ScheduledTask $task): void

ScheduledTask(id: string, intervalSeconds: int, handler: callable); ID принадлежит модулю, интервал не менее секунды, callback без аргументов. ScheduledTask::run(): void. Core планирует задачи в request или cron режиме, блокирует одновременный запуск; точное время зависит от трафика/внешнего cron.

```php
$ext->schedule(new \App\Core\Scheduler\ScheduledTask(self::ID . '.refresh', 60,
    static function () use ($context, $service): void {
        $context->cache()->create(SummaryBlock::cacheConfig())
            ->get(static fn(array $config): int => $service->count());
    }
));
```

В примере задача периодически обращается к агрегатному кешу, заново вычисляя количество при промахе. Делайте работу идемпотентной, ограничивайте размер порций, не блокируйте web-запросы долгими сетевыми операциями. Состояние/lock — Storage/Scheduler. В cron режиме настройте внешнюю команду php App/Console/scheduler.php; [настройка](https://github.com/bogdasari4/MyOpenMuWeb/wiki/Administration).

Отключение модуля снимает его слушателей и задачи. rollback(): void — внутренний механизм owner cleanup; не вызывайте его в обычном register.

## Шаблоны блоки ресурсы и переводы

### templates(bool $prepend = false): void

Регистрирует каталог Templates пакета под namespace его ID. prepend влияет на порядок пути загрузчика; по умолчанию false. Шаблон регистрируется до объявления маршрута. Имя в маршруте Public.html, namespace myopenmuweb.example; include из Twig: @myopenmuweb.example/Block.html.

```twig
{% set d = page.example %}
<h1>{{ d.labels.title }}</h1>
{% for notice in d.items %}
  <article>{{ notice.body }}</article>
{% else %}
  <p>{{ d.labels.empty }}</p>
{% endfor %}
```

getInfo(): array возвращает данные модели; вложенная страница — `page.account.<id>`, при точках в ID используйте attribute(). Для админки standalone: true и {% extends '@system/Admin/Layout.html' %}, page.admin, блоки admin_title и admin_content. Для форм method POST, action через url(path), скрытый input name="_csrf" value="{{ csrf_token }}". [Admin.html](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example/Templates/Admin.html) показывает CRUD и настройки. Для пользовательских строк сохраняйте Twig autoescape, не применяйте raw.

### translations(int $languageCode, array $messages): void

Регистрирует словарь namespace модуля. 45 — английский, 570 — русский. Пример:

```php
$ext->translations(45, ['title'=>'Notices']);
$ext->translations(570, ['title'=>'Объявления']);
$label = $context->translator()->get('title', 'Notices', self::ID);
```

Не редактируйте App/Language для обычного модуля. Полный двуязычный словарь [Labels.php](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example/Src/Labels.php). Передавайте полученный текст в модель Twig. Настройки и данные пользователя от переводов не зависят.

### assets(): void

Регистрирует каталог Assets под ID модуля. Структура Assets/Css/example.css и Assets/Js/example.js. Namespace и относительный путь передаются в asset(); Core отдаёт допустимые типы через `/assets/<namespace>/<path>`. Пример:

```twig
<link rel="stylesheet" href="{{ asset('myopenmuweb.example','Css/example.css') }}">
<script defer src="{{ asset('myopenmuweb.example','Js/example.js') }}"></script>
```

Ресурсы публичны, не храните там PHP, конфиг, токены или приватные данные. Для изображений используйте, например, Assets/Images/banner.webp и asset(ID,'Images/banner.webp'). JS примера лишь выставляет диагностический data-атрибут; CSS оформляет объявления. Файлы [Assets](https://github.com/bogdasari4/MyOpenMuWeb/tree/main/App/ModulePackages/myopenmuweb.example/Assets).

### block(string $name, BlockProvider $provider): void

BlockProvider::data(ApplicationContext $app, ?RouteMatch $route, array $config): mixed. В примере возвращает массив с агрегатным count. Регистрация:

```php
$ext->block(self::ID . '.summary', new SummaryBlock($service));
```

PublicPage вызывает зарегистрированный поставщик через $this->app->blocks->data(ID . '.summary', $this->app, $this->route, []) и передаёт результат в Twig. [SummaryBlock.php](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example/Src/SummaryBlock.php), [Block.html](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example/Templates/Block.html).

```twig
{% include '@myopenmuweb.example/Block.html' with {summary:d.summary, labels:d.labels} only %}
```

#### Боковая панель общей темы

Регистрация не вставляет блок в layout сама. В Core BodyViewModel читает включённые блоки из App/Config/blocks.json, стандартная тема ищет `Body_<key>.html`. Чтобы подключить блок глобально, используйте отдельную копию темы, добавьте ключ myopenmuweb.example.summary с enabled:true в конфиг блоков и Body_myopenmuweb.example.summary.html в тему; либо предусмотрите явный include в своём layout. Посмотрите на текущий Body.html и передачу template.body.main.block. Перед отключением удалите/отключите такой ключ — не оставляйте enabled для незарегистрированного поставщика. Сам пример не меняет системные настройки и тему; работает через собственную страницу.

#### Верхнее меню

Стандартный Body.html использует словарь text.header.nav[key], поэтому для неизвестной метки добавьте fallback в своей теме:

```twig
{{ nav.name ?? text.header.nav[key] ?? key }}
```

После этого можно раскомментировать регистрацию header из ExampleModule. Это не ошибка route/меню; это граница интеграции темы. Не нужно изменять Core. В меню ranking, account.user, account.character и admin.extensions метки уже поддерживаются.
