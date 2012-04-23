# `go\DB\Exceptions\DataNotEnough`: входных данных недостаточно

Раздел: [[обработка исключений|Exceptions]].

`final class DataNotEnough extends` [[Data|Exceptions_Data]]

Входных данных меньше чем плейсхолдеров.

```php
$db->query('INSERT INTO `table` VALUES (?, ?, ?)', array(1, 2)); // Data elements (2) less than the placeholders
```

Только при использовании регулярных плейсхолдеров.
