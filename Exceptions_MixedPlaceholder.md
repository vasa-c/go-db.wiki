# `go\DB\Exceptions\MixedPlaceholder`: смешанные плейсхолдеры

Раздел: [[обработка исключений|Exceptions]].

`final class MixedPlaceholder extends` [[Placeholder|Exceptions_Placeholder]]

В одном шаблоне запроса можно использовать либо регулярные плейсхолдеры, либо именованные.
Но не оба типа сразу.

```php
$db->query('INSERT INTO `table` VALUES (?, ?n, ?:key)', $data); // Mixed placeholder "?:key"
```
