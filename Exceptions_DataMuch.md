# `go\DB\Exceptions\DataMuch`: данных слишком много

Раздел: [[обработка исключений|Exceptions]].

`final class DataMuch extends` [[Data|Exceptions_Data]]

Набор входных данных превышает количество плейсхолдеров в шаблоне.

```php
$db->query('INSERT INTO `table` VALUES (?, ?, ?)', array(1, 2, 3, 4)); // Data elements (4) more than the placeholders (3)
```

Только при использовании регулярных плейсхолдеров
