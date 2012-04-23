# `go\DB\Exceptions\UnexpectedFetch`: неожиданный формат

Раздел: [[обработка исключений|Exceptions]].

`final class UnexpectedFetch extends` [[Fetch|Exceptions_Fetch]]

Неожиданный формат представления данного типа результата.
Например, попытка разобрать результата вставки, как результат выборки.
```php
$result = $db->query('INSERT INTO `test` SET `name`=?', array('name'))->assoc();
// Unexpected format "assoc" for this context
```
