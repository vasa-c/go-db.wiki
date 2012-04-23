# `go\DB\Exceptions\UnknownFetch`: неизвестный формат

Раздел: [[обработка исключений|Exceptions]].

`final class UnknownFetch extends` [[Fetch|Exceptions_Fetch]]

Неизвестный формат представления результата.

```php
$db->query('SELECT * FROM `test`', null, 'qwerty'); // Unknown fetch format "qwerty"
```
