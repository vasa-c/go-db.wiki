# `go\DB\Exceptions\Closed`: запрос через закрытое соединение

Раздел: [[обработка исключений|Exceptions]].

`final class Closed extends` [[Logic|Exceptions_Logic]]

Попытка запроса или вызова `forcedConnect()` через объект, для которого было применено жёсткое закрытие соединения.

```php
$db->close();
$db->query($pattern, $data); // Connection is closed
```

Для подробностей см. [[соответствующий раздел|connect]].
