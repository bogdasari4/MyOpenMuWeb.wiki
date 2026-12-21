# Шаблоны и локализация

Публичная тема располагается в `Templates/<имя темы>/`, активное название — `App/Config/system.json` → `template`. Регистр путей и файлов должен совпадать, особенно на Linux. Не редактируйте системную тему админки ради дизайна публичного сайта.

## Структура темы

```text
Templates/MyTheme/
  Body.html
  Body_accountMenu.html
  Body_rankingInfo.html
  Body_serverInfo.html
  Body_siginForm.html
  Pages/
    Main.html
    About.html
    Downloads.html
    Account.html
    Character.html
    Guild.html
    Ranking.html
    SigIn.html
    SignUp.html
    Account/Information.html
    Account/ChangePass.html
    Account/Reset.html
    Account/AddStats.html
    Account/Teleport.html
    Ranking/Character.html
    Ranking/Guild.html
  Assets/
    Css/main.css
    Images/...
```

Начните с копии `Templates/OpenMu`, сохраните используемые пути/шаблоны, измените тему на тестовой установке. Системные `@system` шаблоны живут в `App/Core/Template/System`; пути `@pages`, `@ranking`, `@account` подключает ядро. Namespace модуля равен ID, например `@example.welcome/Welcome.html`.

## Модель данных Twig

| Переменная | Значение |
| --- | --- |
| `html_lang` | HTML-код языка |
| `csrf_token` | токен для web POST |
| `page.<pageName>` | массив `getInfo()` обработчика страницы |
| `page.<pageName>.<subPageName>` | данные вложенной страницы |
| `template.body.header.isLogin` | авторизован ли пользователь |
| `template.body.header.nav` | пункты меню |
| `template.body.main.block` | включённые блоки |
| `template.text` | словарь темы |
| `template.languages`, `template.currentLanguage` | список языков и текущий язык |
| `template.alerts` | flash/уведомления |
| `content` | отрендеренный HTML страницы для `Body.html` |

Общие функции Twig: `url(path)` учитывает подкаталог установки; `asset(namespace,path)` ведёт к зарегистрированному asset, не к приватному пути на диске. Например:

```twig
<link rel="stylesheet" href="{{ asset('theme', 'Css/main.css') }}">
<a href="{{ url('/ranking/character') }}">Рейтинг</a>
{% for id, item in template.body.header.nav %}
  <a href="{{ url(item.link) }}">{{ item.name ?? template.text.header.nav[id] ?? id }}</a>
{% endfor %}
```

В `Body.html` вставьте `{{ content|raw }}` только для уже отрендеренного Twig HTML ядра. Для пользовательских имён и других данных сохраняйте autoescape, не применяйте `|raw`. Не вставляйте PHP и не выполняйте SQL в шаблоне.

Пример формы смены языка, использующей существующий action:

```twig
<form method="post" action="{{ url('/language') }}">
  <input type="hidden" name="_csrf" value="{{ csrf_token }}">
  <input type="hidden" name="language" value="570">
  <button type="submit">Русский</button>
</form>
```

Для страниц модулей передавайте данные из `PageAdapter::getInfo()` и регистрируйте `templates()`. Если нужны свои CSS/изображения, добавьте папку `Assets` и регистрацию `assets()`. Пример подключения:

```twig
<link rel="stylesheet" href="{{ asset('example.welcome', 'Css/welcome.css') }}">
<h1>{{ page.welcome.title }}</h1>
```

В `AdminPage` используется отдельный layout; не задавайте фиксированный секретный admin URL в шаблоне, передавайте результат `adminPath()` и применяйте `url()`. Пример системной страницы модуля — [Wallet.html](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.wallet/Templates/Admin/Wallet.html).

## Переводы

Основные каталоги: `App/Language/45/Main.json`, `App/Language/45/Alert.json` (English), `App/Language/570/...` (Русский). Новый язык должен соответствовать структуре каталога ядра. Для модулей не меняйте основные словари: зарегистрируйте `translations(45, [...])` и `translations(570, [...])` и пользуйтесь `translator()->get('path', 'Fallback', 'module.id')`. Передайте результат в Twig как модель страницы. Не встраивайте переводы через PHP-код с динамическим include.

Источник: `App/Core/Template/Renderer.php`, `TemplateRegistry.php`, `App/Core/View/BodyViewModel.php`, `Templates/OpenMu/Body.html`.
