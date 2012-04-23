# `go\DB\Exceptions\StorageEngaged`: место занято

Раздел: [[обработка исключений|Exceptions]].

`final class StorageEngaged extends` [[Storage|Exceptions_Storage]]

Попытка записать в хранилище базу под уже занятым именем.

```php
$Storage = new go\DB\Storage();

$Storage->set($db1, 'name');
$Storage->set($db2, 'name'); // Name "name" already engaged in Storage
```
