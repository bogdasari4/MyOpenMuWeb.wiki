# События и планировщик

[Полный пример](https://github.com/bogdasari4/MyOpenMuWeb/wiki/ModuleExample) · [ExampleModule.php](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example/Src/ExampleModule.php)

## listen(string $event, string $listenerId, callable $listener, int $priority = 0): void

Регистрирует callback, принадлежащий модулю. ID уникален в пределах owner и события. Callback принимает один объект payload; возвращаемый результат не используется. Больший priority выполняется раньше, при одинаковом — порядок регистрации. Исключения не подавляются диспетчером; держите обработчик быстрым, безопасным и не записывайте секреты.

| Константа EventDispatcher | Строка | Payload |
| --- | --- | --- |
| CORE_BOOTED | core.booted | ApplicationContext |
| HTTP_REQUEST | core.http.request | Request |
| WEB_ROUTE_MATCHED | core.web.route.matched | RouteMatch |
| API_ROUTE_MATCHED | core.api.route.matched | ApiRoute |
| HTTP_RESPONSE | core.http.response | Response |

## Практические примеры всех событий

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

## schedule(ScheduledTask $task): void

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