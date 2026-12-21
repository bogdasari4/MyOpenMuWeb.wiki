# Манифест и жизненный цикл

[Полный пример](https://github.com/bogdasari4/MyOpenMuWeb/wiki/ModuleExample) · [Манифест](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example/module.json)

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

## ModuleInterface

```php
public function id(): string;
public function coreApiVersion(): int;
public function register(ModuleContext $context): void;
public function activate(ModuleLifecycleContext $context): void;
public function deactivate(ModuleLifecycleContext $context): void;
```

id и coreApiVersion соответствуют манифесту. register вызывается при boot включённого модуля; в нём только регистрации, не миграции и операции начисления. activate выполняется после миграций при включении, deactivate — при отключении. Делайте lifecycle повторяемым и безопасным. В случае ошибки boot ядро снимает регистрации владельца.

## Порядок операций

1. ZIP проверяется валидатором (25 MiB, 1000 записей, 10 MiB на файл, 50 MiB после распаковки); SHA-256 проверяется при установке.
2. Install регистрирует пакет; состояние installed ещё не означает выполнение register.
3. Enable проверяет зависимости, принадлежность префикса, применяет миграции и lifecycle.
4. Каждый boot загружает включённые модули в порядке зависимостей; ошибка может перевести модуль в broken.
5. Disable снимает регистрации и сохраняет данные.
6. Update — через Module Manager: увеличьте версию, не меняйте уже применённую миграцию и databasePrefix. Сделайте резервную копию.
7. Uninstall после отключения: Preserve сохраняет данные и принадлежность префикса; Purge удаляет принадлежащие модулю данные и таблицы. Не используйте Purge на рабочей БД для экспериментов.

## ModuleLifecycleContext

| Метод | Результат |
| --- | --- |
| id() | string, ID пакета |
| table(suffix) | string, безопасное имя таблицы |
| dataPath() | string, каталог собственных данных |
| paths() | Paths, системные пути |
| config() | ConfigRepository, системные конфиги |
| cache() | CacheFactory |
| database() | Database |

Миграция [CreateNotices](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example/Src/Migration/CreateNotices.php) использует только свой префикс. Дополнительные файлы храните в dataPath(), а не в каталоге кода. Не манипулируйте системным реестром и журналом миграций вручную. [База данных](https://github.com/bogdasari4/MyOpenMuWeb/wiki/ModuleData).