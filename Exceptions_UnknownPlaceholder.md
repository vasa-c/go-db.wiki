# `go\DB\Exceptions\UnknownPlaceholder`: неизвестный плейсхолдер

Раздел: [[обработка исключений|Exceptions]].

`final class UnknownPlaceholder extends` [[Placeholder|Exceptions_Placeholder]]

Неизвестный тип плейсхолдера:
```php
$db->query('SELECT ?unknown', $data); // Unknown placeholder "unknown"
```

Аналогично и для именованных плейсхолдеров:
```php
$db->query('SELECT ?unknown:key', $data); // Unknown placeholder "unknown"
```

Для именованного плейсхолдера верного типа, но для которого забыли указать имя:
```php
$db->query('SELECT ?i:', $data); // Unknown placeholder "?i:"
```
