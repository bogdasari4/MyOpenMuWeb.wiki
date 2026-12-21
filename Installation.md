# Установка и обновление

## Требования

- PHP 8.2+; Composer; Apache с `mod_rewrite`, разрешённым `.htaccess` и HTTPS (HTTP допускается только для настоящего loopback).
- PHP: PDO, `pdo_pgsql`, `intl`, SimpleXML, zlib, Sodium, OpenSSL, `allow_url_fopen=On`. Для гербов гильдий требуется GD. Инсталлятор дополнительно проверяет необходимые функции и доступность директорий.
- Рабочий OpenMU и его PostgreSQL; доступ к официальному Admin API; учётная запись БД с необходимыми правами. Для модулей с миграциями необходимы права создания схемы `myopenmuweb` и собственных таблиц.
- Доступ на запись необходим веб-процессу в `App/Config`, `Storage`, `Storage/Cache`, `Storage/RateLimit`, `Modules`, `Storage/Modules` и для используемых файлов состояния планировщика.

## Развёртывание

```bash
git clone https://github.com/bogdasari4/MyOpenMuWeb.git
cd MyOpenMuWeb
composer install --no-dev --optimize-autoloader
```

Composer создаёт `App/Package/`. Не заменяйте его вручную сторонними библиотеками. На сервере `index.php` и `.htaccess` должны находиться в корне CMS. Допустима установка в подкаталог: `/myopenmuweb` или корень отдельного домена. Регистр имён папок важен на Linux.

Пример локального запуска через WAMP: поместите исходники в отдельную папку под DocumentRoot, установите зависимости с PHP 8.2+, затем откройте `http://localhost/myopenmuweb/install`. Не перезаписывайте уже действующий сайт экспериментальной установкой.

## Мастер установки

1. `/install` — выберите язык; выбор сохраняется в обычном cookie языка.
2. `/install/requirements` — исправьте все не пройденные проверки.
3. `/install/database` — введите host, port, dbname, user, password действующего PostgreSQL OpenMU; выполните проверку подключения.
4. `/install/server-api` — укажите базовый URL Admin API (без `/api/status`), API key и host для проверки игровых портов. Проверка ожидает официальный ответ `/api/status` с полями `state` и `players`.
5. `/install/complete` — завершите установку; сохраните адрес админки и выданный токен в защищённом месте. Токен показывается один раз, в runtime хранится SHA-256-хеш.

Используйте HTTPS для публичного сайта и API, не открывайте PostgreSQL/Admin API в интернет без необходимости. Не передавайте ключи в URL или журнал.

## Что создаётся при установке

`Storage/runtime.json` — единственная конфигурация установленного экземпляра: `schema`, `database`, `openmu` (`adminApi` и `gameServerProbe`), `admin` (`path` и `tokenHash`). Файл исключён из Git. Старые `cdb.json`, `openmu.runtime.json` и переменная `OPENMU_API_KEY` этой версией не используются.

## Обновление существующего сайта

1. Создайте резервную копию БД, `Storage`, `Modules` и изменённых файлов `App/Config`/темы.
2. Сравните текущий установленный релиз и новые исходники. Обновляйте сначала тестовую копию, не стирая runtime и реестр модулей. CORE-R1 несовместим со старой структурой конфигурации 2025 года: предусмотрите новую тестовую установку и перенос нужных настроек.
3. Выполните `composer install --no-dev --optimize-autoloader`.
4. Проверьте запуск, вход, публичные страницы, официальный API и работу модулей. Модули обновляйте через Module Manager, а не заменой активной папки.

См. [диагностику](Troubleshooting) и [OpenMU](OpenMU). Источник: `App/Core/Install/InstallationService.php`, `.htaccess`, `README.md`.
