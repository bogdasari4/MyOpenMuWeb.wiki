# Маршруты, меню, действия и HTTP API

[Пример модуля](https://github.com/bogdasari4/MyOpenMuWeb/wiki/ModuleExample) · [ExampleModule.php](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example/Src/ExampleModule.php)

## route(Route $route): void

Регистрирует web-маршрут. Конструктор Route: name, methods, pattern, type, handler, pageName, subPageName, subPageHandler, templateName, templateNamespace, standalone. Последние шесть — опциональные (для PAGE модель и шаблон обязательны при рендеринге). Имя принадлежит модулю, методы GET/HEAD/POST, ACTION только POST. Pattern допускает параметры {name}.

```php
$ext->route(new Route(self::ID . '.public', ['GET', 'HEAD'], '/example', Route::PAGE,
    PublicPage::class, 'example', templateName: 'Public.html', templateNamespace: self::ID));
```

PublicPage extends PageAdapter: getInfo(): array → page.example в Twig. Методы requireUser(): array и requireSelectedCharacter(): array проверяют сессию и перенаправляют при отсутствии пользователя/персонажа; parameter(name, default) читает параметр маршрута. pageConfig() возвращает настройки страницы при наличии, cache(config) создаёт CacheStore, text(path, default) читает системный перевод. В модуле для своего словаря используйте translator->get(path, default, ID).

### Вложенная страница аккаунта

```php
$ext->route(new Route(self::ID . '.account', ['GET', 'HEAD'], '/account/example', Route::PAGE,
    \App\Pages\Account::class, 'account', self::ID . '.account', AccountPage::class,
    'Account.html', self::ID));
```

PageAdapter вложенной страницы получает собственную модель через attribute(page.account, 'myopenmuweb.example.account') в Twig. Совпадение subPageName и ID меню обязательно для стандартной страницы Account. Для character menu дополнительно requireSelectedCharacter().

### Админская страница и POST

```php
$ext->route(new Route(self::ID . '.admin', ['GET', 'HEAD'], $context->adminPath('example'), Route::PAGE,
    AdminScreen::class, 'admin', templateName: 'Admin.html', templateNamespace: self::ID, standalone: true));
$ext->route(new Route(self::ID . '.save', ['POST'], $context->adminPath('example/save'), Route::ACTION, AdminAction::class));
```

[AdminScreen](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example/Src/AdminScreen.php) наследует AdminPage; requireAdmin() и adminData(active, data) защищают доступ и дают системный layout. ActionHandler::handle(ApplicationContext $app, RouteMatch $route): Response. [AdminAction](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example/Src/AdminAction.php) проверяет isAdminAuthenticated, читает postString, валидирует данные, возвращает 303 redirect. Core проверяет CSRF web POST; форма содержит _csrf. Скрытый путь не заменяет авторизацию.

## menu(string $group, MenuItem $item): void

MenuItem(id, link, position, requiresLogin=false, label=null). position — порядок; requiresLogin фильтрует видимость, не права. Для каждой группы:

| Группа | Пример регистрации (ID с префиксом) |
| --- | --- |
| header | new MenuItem(self::ID . '.header', '/example', 90, false, $label) |
| ranking | new MenuItem(self::ID . '.ranking', '/example', 90, false, $label) |
| account.user | new MenuItem(self::ID . '.account', '/account/example', 90, true, $label) |
| account.character | new MenuItem(self::ID . '.character', '/account/example-character', 90, true, $label) |
| admin.extensions | new MenuItem(self::ID, 'example', 90, false, $label) |

Admin link относительно приватного adminPath. Header в примере закомментирован до добавления fallback метки темы ([UI](https://github.com/bogdasari4/MyOpenMuWeb/wiki/ModuleUI)). Остальные четыре регистрации включены. Маршрут регистрируется отдельно.

## api(ApiRoute $route): void

ApiRoute(name, methods, path, handler, localOnly=false, publicCacheSeconds=0, corsOrigins=[], csrfProtected=false). Точный path; GET/HEAD/POST/PUT/PATCH/DELETE. Изменяющий публичный API требует csrfProtected: true и фактическую проверку авторизации внутри handler. CSRF передаётся X-CSRF-Token или _csrf; localOnly ограничивает loopback, CORS — явные origins, publicCacheSeconds — только публичные данные.

```php
$ext->api(new ApiRoute(self::ID . '.status', ['GET','HEAD'], '/api/example/status', StatusApi::class));
```

[StatusApi](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example/Src/StatusApi.php) реализует ApiHandler::handle(ApplicationContext $app): Response, возвращает JSON {count: N}, Content-Type application/json, Cache-Control no-store. Response предоставляет html(), binary(), redirect(), status(), body(), headers(), setHeader(), addHeader(). Не выводите секреты или аккаунтные данные через публичный API.