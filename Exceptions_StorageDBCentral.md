# `go\DB\Exceptions\StorageDBCentral`: нет центральной базы

Раздел: [[обработка исключений|Exceptions]].

`final class StorageDBCentral extends` [[Storage|Exceptions_Storage]]

Попытка запроса через центральную базу, при том, что она не определена.

```php
$t = go\DB\query('SHOW TABLES')->col(); // Storage contains no central database
```
