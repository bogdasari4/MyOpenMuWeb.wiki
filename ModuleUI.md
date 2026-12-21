# Twig, блоки, ресурсы и переводы модуля

[Полный пример](https://github.com/bogdasari4/MyOpenMuWeb/wiki/ModuleExample) · [Справочник шаблонов](https://github.com/bogdasari4/MyOpenMuWeb/wiki/Templates)

## templates(bool $prepend = false): void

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

getInfo(): array возвращает данные модели; вложенная страница — page.account.<id>, при точках в ID используйте attribute(). Для админки standalone: true и {% extends '@system/Admin/Layout.html' %}, page.admin, блоки admin_title и admin_content. Для форм method POST, action через url(path), скрытый input name="_csrf" value="{{ csrf_token }}". [Admin.html](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example/Templates/Admin.html) показывает CRUD и настройки. Для пользовательских строк сохраняйте Twig autoescape, не применяйте raw.

## translations(int $languageCode, array $messages): void

Регистрирует словарь namespace модуля. 45 — английский, 570 — русский. Пример:

```php
$ext->translations(45, ['title'=>'Notices']);
$ext->translations(570, ['title'=>'Объявления']);
$label = $context->translator()->get('title', 'Notices', self::ID);
```

Не редактируйте App/Language для обычного модуля. Полный двуязычный словарь [Labels.php](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example/Src/Labels.php). Передавайте полученный текст в модель Twig. Настройки и данные пользователя от переводов не зависят.

## assets(): void

Регистрирует каталог Assets под ID модуля. Структура Assets/Css/example.css и Assets/Js/example.js. Namespace и относительный путь передаются в asset(); Core отдаёт допустимые типы через /assets/<namespace>/<path>. Пример:

```twig
<link rel="stylesheet" href="{{ asset('myopenmuweb.example','Css/example.css') }}">
<script defer src="{{ asset('myopenmuweb.example','Js/example.js') }}"></script>
```

Ресурсы публичны, не храните там PHP, конфиг, токены или приватные данные. Для изображений используйте, например, Assets/Images/banner.webp и asset(ID,'Images/banner.webp'). JS примера лишь выставляет диагностический data-атрибут; CSS оформляет объявления. Файлы [Assets](https://github.com/bogdasari4/MyOpenMuWeb/tree/main/App/ModulePackages/myopenmuweb.example/Assets).

## block(string $name, BlockProvider $provider): void

BlockProvider::data(ApplicationContext $app, ?RouteMatch $route, array $config): mixed. В примере возвращает массив с агрегатным count. Регистрация:

```php
$ext->block(self::ID . '.summary', new SummaryBlock($service));
```

PublicPage вызывает зарегистрированный поставщик через $this->app->blocks->data(ID . '.summary', $this->app, $this->route, []) и передаёт результат в Twig. [SummaryBlock.php](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example/Src/SummaryBlock.php), [Block.html](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example/Templates/Block.html).

```twig
{% include '@myopenmuweb.example/Block.html' with {summary:d.summary, labels:d.labels} only %}
```

### Боковая панель общей темы

Регистрация не вставляет блок в layout сама. В Core BodyViewModel читает включённые блоки из App/Config/blocks.json, стандартная тема ищет Body_<key>.html. Чтобы подключить блок глобально, используйте отдельную копию темы, добавьте ключ myopenmuweb.example.summary с enabled:true в конфиг блоков и Body_myopenmuweb.example.summary.html в тему; либо предусмотрите явный include в своём layout. Посмотрите на текущий Body.html и передачу template.body.main.block. Перед отключением удалите/отключите такой ключ — не оставляйте enabled для незарегистрированного поставщика. Сам пример не меняет системные настройки и тему; работает через собственную страницу.

### Верхнее меню

Стандартный Body.html использует словарь text.header.nav[key], поэтому для неизвестной метки добавьте fallback в своей теме:

```twig
{{ nav.name ?? text.header.nav[key] ?? key }}
```

После этого можно раскомментировать регистрацию header из ExampleModule. Это не ошибка route/меню; это граница интеграции темы. Не нужно изменять Core. В меню ranking, account.user, account.character и admin.extensions метки уже поддерживаются.

[Маршруты и меню](https://github.com/bogdasari4/MyOpenMuWeb/wiki/ModuleRoutes) · [Полный пример](https://github.com/bogdasari4/MyOpenMuWeb/wiki/ModuleExample).