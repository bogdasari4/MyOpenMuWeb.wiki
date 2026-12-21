# Данные, миграции, настройки и кеш

[Полный пример](https://github.com/bogdasari4/MyOpenMuWeb/wiki/ModuleExample) · [NoticeService.php](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example/Src/NoticeService.php)

## databasePrefix и миграция

В манифесте ExampleNotice, у миграции 001_notices класс CreateNotices implements ModuleMigrationInterface. Контракт up(ModuleLifecycleContext $context): void. Внутри:

```php
$table = $context->table('Item');
$context->database()->execute("CREATE TABLE {$table} (\"Id\" text PRIMARY KEY, \"Body\" text NOT NULL, \"CreatedAt\" timestamptz NOT NULL DEFAULT CURRENT_TIMESTAMP)");
```

Это таблица "myopenmuweb"."ExampleNoticeItem". Core создаёт схему, проверяет владельца, оборачивает каждую миграцию в транзакцию и ведёт журнал. Не изменяйте применённую миграцию; добавьте новую с новым ID. При ошибке разберите журнал и БД, не стирайте состояние вручную. Не оборачивайте миграцию во вложенную transaction: ядро не поддерживает вложенные транзакции.

## Database

| Сигнатура | Результат |
| --- | --- |
| fetchOne(string $sql, array $params = []): array|false | Первая строка или false |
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

## config(array $defaults): void

```php
$ext->config(['limit' => 10]);
$current = $context->settings(); // array
// Только после валидации в защищённом обработчике:
$context->saveSettings(['limit' => 25]); // array, применённые настройки
```

config() объявляет JSON-совместимые значения и типы, settings() возвращает объединение defaults и overrides, saveSettings заменяет overrides. Неизвестные ключи/несовместимые типы отклоняются. В AdminAction через ApplicationContext используется тот же ConfigRegistry::save(ID, overrides). Не путайте системный ModuleContext::config() с настройками модуля. Хранилище — собственный config.json в Storage/Modules; сохраняйте через API, не редактируйте при каждом boot.

## cache(): CacheFactory

CacheFactory::create(array $config): CacheStore; CacheStore::get(callable $callback): mixed. Callback принимает конфиг. Используйте subdir и setName, принадлежащие модулю; lifetime в секундах. В [SummaryBlock](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example/Src/SummaryBlock.php):

```php
$config = ['cache'=>['setName'=>'example.notice.count','subdir'=>'ExampleNotice','lifetime'=>30]];
$count = $app->cache->create($config)->get(fn(array $cfg): int => $service->count());
```

Количество в блоке может отставать до 30 секунд; API count читается непосредственно из БД. Не используйте глобальный clear()/prune() для обычного кеша модуля; они работают по пространствам Core. Персональные данные не кешируйте общим ключом. [Задачи](https://github.com/bogdasari4/MyOpenMuWeb/wiki/ModuleEvents).