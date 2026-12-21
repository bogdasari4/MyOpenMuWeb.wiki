# Разработка модулей

## Руководство разработчика Module API 3

Начните с минимального примера ниже или с готового [демонстрационного модуля](https://github.com/bogdasari4/MyOpenMuWeb/wiki/ModuleExample), который объединяет все 11 точек регистрации, пять событий, миграцию и межмодульное взаимодействие.

| Раздел | Содержание |
| --- | --- |
| [Полный пример](https://github.com/bogdasari4/MyOpenMuWeb/wiki/ModuleExample) | Два пакета, структура, установка, файлы и проверки |
| [Манифест и жизненный цикл](https://github.com/bogdasari4/MyOpenMuWeb/wiki/ModuleLifecycle) | ZIP, SemVer, зависимости, install/enable/update/disable/uninstall |
| [Маршруты, меню и API](https://github.com/bogdasari4/MyOpenMuWeb/wiki/ModuleRoutes) | PAGE, ACTION, личный кабинет, админ, POST, HTTP |
| [Данные, настройки и кеш](https://github.com/bogdasari4/MyOpenMuWeb/wiki/ModuleData) | SQL, миграции, CRUD, config, cache |
| [Сервисы ядра](https://github.com/bogdasari4/MyOpenMuWeb/wiki/ModuleServices) | Полный ModuleContext, игровые сервисы, provide/optionalService |
| [События и задачи](https://github.com/bogdasari4/MyOpenMuWeb/wiki/ModuleEvents) | Все пять событий, приоритеты, scheduler |
| [Twig, блоки, ресурсы, переводы](https://github.com/bogdasari4/MyOpenMuWeb/wiki/ModuleUI) | Модель, темы, assets, translations, sidebar |
| [Справочник хуков](https://github.com/bogdasari4/MyOpenMuWeb/wiki/Hooks) | Сигнатуры всех регистраций |

## Минимальный пример

API модулей **3**. Ниже пример `example.welcome`: отдельная страница и перевод без изменений ядра.

## 1. Структура пакета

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

## 2. Точка входа `Src/WelcomeModule.php`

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

## 3. Страница `Src/WelcomePage.php`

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

## 4. Сборка и установка

Из каталога пакета создайте ZIP (`module.json`, `Src/`, `Templates/` в корне). Например `zip -r welcome.zip module.json Src Templates` (в Windows можно использовать 7-Zip). Рассчитайте хеш `sha256sum welcome.zip`, в PowerShell — `Get-FileHash welcome.zip -Algorithm SHA256`. В Admin → Modules → Install загрузите ZIP и проверенное значение SHA-256, затем включите модуль и откройте `/welcome`. Не устанавливайте ZIP вручную в `Modules/`: каталог уже существующего пакета под этим ID блокирует штатную установку. Валидатор ограничивает архив 25 MiB, 1000 записей, файл 10 MiB и суммарный распакованный размер 50 MiB; опасные пути и неподдерживаемые структуры отклоняются.

## 5. Миграции и жизненный цикл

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

Рекомендуемый готовый пример из проекта: [WalletModule.php](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.wallet/Src/WalletModule.php). См. [Hooks](Hooks) и [Templates](Templates).
