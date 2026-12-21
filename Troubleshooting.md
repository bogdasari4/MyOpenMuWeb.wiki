# Диагностика

| Симптом | Проверка |
| --- | --- |
| `App/Package/autoload.php` отсутствует | `composer install --no-dev --optimize-autoloader` в корне |
| HTTP 404 на `/install` | DocumentRoot, `mod_rewrite`, `AllowOverride`, пути и `.htaccess` |
| HTTP 500 сразу после запуска | PHP 8.2+, расширения, журнал PHP/Apache, корректный session.save_path, права записи |
| HTTPS redirect на локальном домене | HTTP разрешён только реальному localhost/loopback; для LAN/доменов настройте TLS |
| Инсталлятор отклоняет БД | Сервис PostgreSQL, реальная БД OpenMU, host/port, права, расширение `pdo_pgsql` |
| Проверка API не работает | Базовый URL без пути `/api/status`, доступ из PHP, ключ, официальный JSON-контракт |
| Игровая операция отклонена | Аккаунт онлайн или недоступна авторитетная online-проверка; не обходите guard |
| Герб гильдии не загружается | PHP GD, `/api/guildmark`, журнал API |
| ZIP отклонён | SHA-256, размер, `module.json` в корне, правильный namespace/class, `coreApi: 3` |
| Модуль не включается | версии зависимостей, ошибки boot, состояние миграций, владение префиксом |
| Новая задача не работает | включён ли модуль, выбран ли request/cron, доступность `Storage/Scheduler`, внешний запуск cron |
| Пользователь не видит страницу модуля | маршрут/шаблон, авторизация, пункт меню и выбранная тема |

## Базовые проверки для разработчика

```bash
php -v
composer install --no-dev --optimize-autoloader
find App -path 'App/Package' -prune -o -name '*.php' -print0 | xargs -0 -n1 php -l
```

PowerShell (при условии, что `php` доступен в PATH):

```powershell
Get-ChildItem App -Recurse -Filter *.php -File |
    Where-Object { $_.FullName -notmatch '[\\/]App[\\/]Package[\\/]' } |
    ForEach-Object { php -l $_.FullName; if ($LASTEXITCODE -ne 0) { throw $_.FullName } }
```

До production проверьте установку на чистой копии, авторизацию, CSRF, все разделы администратора, API и одноразового игрового персонажа, конкурентное выполнение Reset/Add Stats, сбой API/rollback, работу модулей и сохранение данных при обновлении. Не удаляйте runtime, данные или журнал миграций для устранения ошибки без резервной копии и анализа. Тестовый набор `Tests/OpenMuLive.php` не входит в текущий опубликованный снимок — полноценный live gate ещё предстоит выполнить.

## При обращении за помощью

Укажите версию PHP, commit SHA, версию/ID модуля, путь установки, тип ошибки, минимальные шаги воспроизведения и очищенный фрагмент лога. Удалите токены, пароли, пути приватной админки и персональные данные из примеров.
