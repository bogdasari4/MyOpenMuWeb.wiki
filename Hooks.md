# Хуки и API расширений

Практический справочник: [полный модуль](https://github.com/bogdasari4/MyOpenMuWeb/wiki/ModuleExample), [маршруты](https://github.com/bogdasari4/MyOpenMuWeb/wiki/ModuleRoutes), [события и задачи](https://github.com/bogdasari4/MyOpenMuWeb/wiki/ModuleEvents), [данные и настройки](https://github.com/bogdasari4/MyOpenMuWeb/wiki/ModuleData), [сервисы](https://github.com/bogdasari4/MyOpenMuWeb/wiki/ModuleServices), [UI](https://github.com/bogdasari4/MyOpenMuWeb/wiki/ModuleUI).

В CORE-R1 есть два разных типа хуков: регистрация возможностей через `ModuleContext::extensions()` и подписка на события через `listen()`. Не путайте их с произвольными игровыми событиями: ядро не публикует отдельные события Reset/Teleport/Wallet.

## 11 точек регистрации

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

## Маршруты и меню

Конструктор `Route(name, methods, pattern, type, handler, pageName=null, subPageName=null, subPageHandler=null, templateName=null, templateNamespace=null, standalone=false)`. Web `PAGE` разрешает GET, HEAD, POST, `ACTION` — только POST. `ActionHandler::handle(ApplicationContext $app, RouteMatch $route): Response`. Параметры `{name}` читаются через `PageAdapter::parameter()` или RouteMatch. Для standalone-страницы не оборачивается шаблоном темы; служебный шаблон сам определяет layout.

Пример пункта аккаунта из Wallet:

```php
$ext->menu('account.user', new \App\Core\Registry\MenuItem(
    'myopenmuweb.wallet.account', '/account/wallet', 30, true, 'Wallet'
));
```

Группы темы: `header`, `ranking`, `account.user`, `account.character`; администрация: `admin.extensions` (ссылка относительно приватного adminPath, без начального `/admin/...`). Порядок задаётся `position`. Видимость пункта через `requiresLogin` не заменяет проверку прав. Стандартная тема для верхнего меню использует словарь `text.header.nav[key]`; для отображения метки нового модуля тема должна иметь fallback на `nav.name`. В личном кабинете/админке есть поддержка меток модулей. Маршрут нужно зарегистрировать отдельно.

## HTTP API

`ApiRoute(name, methods, path, handler, localOnly=false, publicCacheSeconds=0, corsOrigins=[], csrfProtected=false)`. Путь точный, не pattern с параметрами. Методы GET, HEAD, POST, PUT, PATCH, DELETE; публичный изменяющий API обязан потребовать CSRF, локальный API может ограничиваться loopback. Указывайте только явные CORS origins. Не используйте публичное кеширование для аккаунтных данных.

```php
$ext->api(new \App\Core\Registry\ApiRoute(
    'example.welcome.status', ['GET'], '/api/welcome/status',
    \Example\Welcome\StatusApi::class
));
```

`Src/StatusApi.php`:

```php
<?php
declare(strict_types=1);
namespace Example\Welcome;
use App\Core\Api\ApiHandler;
use App\Core\ApplicationContext;
use App\Core\Http\Response;
final class StatusApi implements ApiHandler {
    public function handle(ApplicationContext $app): Response {
        return new Response('{"ok":true}', 200, ['Content-Type'=>'application/json', 'Cache-Control'=>'no-store']);
    }
}
```

## События ядра

| Константа `EventDispatcher` | Значение | Payload |
| --- | --- | --- |
| `CORE_BOOTED` | `core.booted` | `ApplicationContext` после boot |
| `HTTP_REQUEST` | `core.http.request` | `Request` |
| `WEB_ROUTE_MATCHED` | `core.web.route.matched` | `RouteMatch` |
| `API_ROUTE_MATCHED` | `core.api.route.matched` | `ApiRoute` |
| `HTTP_RESPONSE` | `core.http.response` | `Response` перед отправкой |

Приоритет больше — раньше; одинаковый приоритет сохраняет порядок регистрации. Слушатель получает один аргумент, результат не используется. Избегайте длительных действий в слушателях, исключения не перехватываются диспетчером. Пример добавления не секретного заголовка:

```php
$ext->listen(\App\Core\Event\EventDispatcher::HTTP_RESPONSE, 'welcome.header',
    static function (\App\Core\Http\Response $response): void {
        $response->setHeader('X-Welcome', '1');
    }, 0);
```

## Настройки, задачи и сервисы

```php
$ext->config(['limit' => 10]);
$config = $context->settings();
$ext->schedule(new \App\Core\Scheduler\ScheduledTask(
    'example.welcome.refresh', 3600,
    static function (): void { /* идемпотентное обновление данных */ }
));
```

`saveSettings(array $overrides)` — через защищённую логику админки. Не сбрасывайте настройки на каждом boot. Задачи выполняются без аргументов; интервал ≥ 1 сек. Реальный график зависит от request/cron, поэтому делайте операции идемпотентными, работайте с ограниченными порциями.

`provide('service', $object)` регистрирует объект; потребитель с явной `optionalDependencies` вызывает `optionalService($moduleId, $name, $interface)`. Возвращает `null`, если поставщик отсутствует или недоступен, и ошибку при несоответствии найденного сервиса контракту. Пример [Wallet](Wallet).

## Блоки и ресурсы

`BlockProvider::data(ApplicationContext $app, ?RouteMatch $route, array $config): mixed`. Пример: `$ext->block('example.welcome.summary', new SummaryBlock());`. Регистрация **не добавляет блок в layout сама**: BodyViewModel читает активные ключи из `App/Config/blocks.json`, а стандартная тема ищет `Body_<key>.html`. Для своего блока требуется согласованная настройка/шаблон темы. `assets()` требует каталог `Assets`, а `templates()` — `Templates` в пакете. Из Twig — `{{ asset('example.welcome', 'Css/welcome.css') }}`.

## Контекст модуля

`id`, `table`, `extensions`, `config`, `adminPath`, `optionalService`, `settings`, `saveSettings`, `translator`, `cache`, `database`, `auth`, `account`, `character`, `guild`, `ranking`, `server` — публичные методы `ModuleContext`. Сервис ядра предпочтительнее прямого SQL к игровым таблицам. `config()` — системное хранилище; для собственного конфигурационного пространства используйте `extensions()->config()` и `settings()`.

Источник: `App/Core/Module/ModuleExtensions.php`, `ModuleContext.php`, `Event/EventDispatcher.php`, `Kernel.php`, `Registry/ApiRoute.php`, `Routing/Route.php`.
