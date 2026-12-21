# Wallet 1.0.2

Wallet — самостоятельный внешний модуль, а не зависимость Core. Исходники: [`App/ModulePackages/myopenmuweb.wallet`](https://github.com/bogdasari4/MyOpenMuWeb/tree/main/App/ModulePackages/myopenmuweb.wallet). Требует `coreApi: 3`.

## Установка

Соберите ZIP из содержимого папки `myopenmuweb.wallet`: `module.json`, `Src/`, `Templates/` в корне архива. Рассчитайте SHA-256. В админке выберите Modules → Install, загрузите ZIP и введите подтверждённый хеш. Затем включите модуль. Не переносите исходники в активную папку Modules без реестра.

Модуль регистрирует `/account/wallet` и страницу управления в `admin.extensions` (Wallet → currencies). Миграции `001_create_wallet` и `002_balance_currency_index` применяются через Core. Префикс собственных таблиц — `Wallet`, схема — `myopenmuweb`. Баланс не является автоматически балансом игровой валюты OpenMU; для передачи средств/предметов в игру нужна отдельная интеграция.

## Контракт сервиса

`MyOpenMuWeb\Wallet\Contract\WalletInterface`:

```php
public function currencies(): array;
public function balance(string $accountId, string $currency): int;
public function credit(string $accountId, string $currency, int $amount,
    string $source, string $reference, string $reason = ''): string;
public function debit(string $accountId, string $currency, int $amount,
    string $source, string $reference, string $reason = ''): ?string;
```

Поставщик регистрирует `provide('wallet', WalletService::fromDatabase(...))`. Потребитель указывает в собственном `module.json`:

```json
"optionalDependencies": { "myopenmuweb.wallet": "^1.0.2" }
```

В `register(ModuleContext $context)` или безопасно созданном callback получите сервис:

```php
$wallet = $context->optionalService(
    'myopenmuweb.wallet', 'wallet',
    \MyOpenMuWeb\Wallet\Contract\WalletInterface::class
);
if ($wallet !== null) {
    // $accountId получен из авторизованного аккаунта на сервере,
    // $currency — валидный код из currencies(), не произвольное значение.
    // $balance = $wallet->balance($accountId, $currency);
}
```

Отсутствие Wallet не должно ломать потребителя. Не начисляйте награды при открытии страницы, не доверяйте ID аккаунта, сумме/валюте из формы без проверки. Для кредитов/дебетов используйте стабильный серверный `source/reference` для одной деловой операции, проверяйте повторные запросы и обрабатывайте результат по контракту. При списании `null` означает, что операция не может быть выполнена в предусмотренном сервисом случае. Не обновляйте таблицы Wallet из другого модуля напрямую.

Проверьте получение сервиса, начисление, списание, недостаточный баланс, повторную операцию и отключение поставщика на тестовой БД. См. [Modules](Modules), [Hooks](https://github.com/bogdasari4/MyOpenMuWeb/wiki/Modules#точки-расширения).
