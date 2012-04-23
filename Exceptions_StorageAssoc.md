# `go\DB\Exceptions\StorageAssoc`: ошибка ассоциации

Раздел: [[обработка исключений|Exceptions]].

`final class StorageAssoc extends` [[Storage|Exceptions_Storage]]

При заполнении хранилища: попытка ассоциироваться с неопределённой базой.

```php
$config = array(
    'one' => array(
        '_adapter' => 'sqlite',
        'filename' => ':memory',
    ),
    'two' => 'three',
);

go\DB\Storage::setInstance($config); // Association error: "three" not found in params
```
