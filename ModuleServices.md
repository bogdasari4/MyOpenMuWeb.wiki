# Сервисы ядра и межмодульное взаимодействие

[Полный пример](https://github.com/bogdasari4/MyOpenMuWeb/wiki/ModuleExample) · [Контракт NoticeInterface](https://github.com/bogdasari4/MyOpenMuWeb/blob/main/App/ModulePackages/myopenmuweb.example/Src/NoticeInterface.php)

## ModuleContext: полный список публичных методов

| Сигнатура | Что возвращает |
| --- | --- |
| id(): string | ID модуля |
| table(string $suffix): string | Квалифицированное имя собственной таблицы |
| extensions(): ModuleExtensions | 11 регистраций ([Hooks](https://github.com/bogdasari4/MyOpenMuWeb/wiki/Hooks)) |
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

## Публичные методы игровых сервисов

Все сигнатуры соответствуют текущему Core; не вызывайте изменяющие операции без проверок пользователя, CSRF, принадлежности персонажа и настроек. Возвращаемые массивы лучше обрабатывать через существующие страницы и валидировать поля.

| Сервис | Метод | Результат |
| --- | --- | --- |
| Auth | register(loginName, password, email): bool | Регистрация |
| Auth | authenticate(loginName, password): array|false | Авторизация; пароль не логировать |
| Account | characters(accountId): array | Персонажи аккаунта |
| Account | selectCharacter(accountId, name): array|false | Принадлежащий аккаунту персонаж |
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

## provide(string $name, object $service): void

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

## Остальные методы

Свой конфиг и кеш: [ModuleData](https://github.com/bogdasari4/MyOpenMuWeb/wiki/ModuleData). translator()->get(path, default, namespace), format(path, parameters, default, namespace), languageCode(): int, defaultLanguageCode(): int, htmlLanguage(): string, languages(): array. Для модульных переводов namespace = ID. Системный ConfigRepository::get(name): array и save(name,data,mode=0640): void не предназначены для перезаписи чужих настроек.