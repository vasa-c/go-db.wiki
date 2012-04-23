# `go\DB\Exceptions\UnknownAdapter`: неизвестный адаптер БД

Раздел: [[обработка исключений|Exceptions]].

`final class UnknownAdapter extends` [[Config|Exceptions_Config]]

Выбрасывается при попытке создать базу неизвестного типа (указанный адаптер не определён) или вообще без указания адаптера.

```php
$db = go\DB\DB::create(array(), 'qwerty'); // go\DB\Exceptions\UnknownAdapter: Unknown adapter "qwerty"
```

```php
$db = go\DB\DB::create(array()); // go\DB\Exceptions\UnknownAdapter: Not specified adapter
```
