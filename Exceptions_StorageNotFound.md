# `go\DB\Exceptions\StorageNotFound`: запрошенной базы нет

Раздел: [[обработка исключений|Exceptions]].

`final class StorageNotFound extends` [[Storage|Exceptions_Storage]]

Попытка получить из хранилища объект по имени, которого не существует.

```php
$Storage = new go\DB\Storage();
$db = $Storage->get('name'); // DB with name "name" not found in Storage
```
