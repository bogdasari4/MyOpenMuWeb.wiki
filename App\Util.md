### trimSChars
`trimSChars(string $string, int|null $flag = 0): string`

Статическая функция, преобразует специальные символы в HTML-сущности и удаляет пробелы (или другие символы) из начала и конца строки.

Возвращает преобразованную строку.

### config
`config(string|null $key = null, bool|null $associative = true): mixed`

Читает файл конфигурации в строку и преобразует в массив данных.

Укажите первый ключ `$key`, чтобы получить нужное направление данных (core, head, body, openmu)

Если `$associative` установлен `true`, объекты JSON будут возвращены как ассоциативные массивы `(array)`; если `false`, объекты JSON будут возвращены как объекты `(object)`.

Возвращает массив данных.

### readCache
`readCache(array $config): array|bool`

Читает файл кэша (если он есть) по присланной конфигурации `$config`

Если указанного кэша нет, присваивает время кеша `0` и возвращает его.

### writeCache
`writeCache(array $config, array $data): bool`

Записывает массив данных из `$data` в кэш, используя конфигурацию `$config`

Возвращает `true `при удачной записи, иначе `false`

### parseStatusServer
`parseStatusServer()`

Проверяет статус серверов указанных в конфигурации `block > serverInfo > parse`

### redirect
`redirect(int $time = 0, string $page = '/'): void`

Переадресация на страницу указанную в `$page`.

При указании `$time` больше 0 срабатывает перенаправление на страницу через `$time` секунд.

### binaryToImageGuildLogo
`binaryToImageGuildLogo(string $binary, int $size = 40): string`

Возвращает подготовленный html тег `<img>` для отрисовки логотипа гильдии через строку `$binary`.

`$size` указывает пропорциональный размер изображения.

### getLanguage
`getLanguage(int $code = 0): bool`

Получаем массив данных из языкового пакета по коду `$code`.

Определяет именованную константу `__LANG` и присваиваем значения массива данных.