# `go\DB\Exceptions\UnknownPlaceholder`: неизвестный плейсхолдер

Раздел: [[обработка исключений|Exceptions]].

`final class UnknownPlaceholder extends` [[Placeholder|Exceptions_Placeholder]]

Неизвестный тип плейсхолдера:
```
$db->query('SELECT ?unknown', $data); // Unknown placeholder "unknown"
```

Аналогично и для именованных плейсхолдеров:
```
$db->query('SELECT ?unknown:key', $data); // Unknown placeholder "unknown"
```

Для именованного плейсхолдера верного типа, но для которого забыли указать имя:
```
$db->query('SELECT ?i:', $data); // Unknown placeholder "?i:"
```