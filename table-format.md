# Формат ?table

Этот формат указания имени таблицы используется в:

* Плейсхолдерах `?t` и `?table`.
* Внутри формата [[COLS|cols]].
* В объекте [[Table|Table]].

### Строка

Просто имя таблицы.
К нему добавляется [[префикс|prefix]].

```php
$table = 'test';

$pattern = 'DROP TABLE ?table';
$data = [$table];
```

```sql
DROP TABLE `test`;
```

### Порядковый массив

Список компонентов пути к таблице (обычно, это `база.таблица`, в некоторых базах может быть ещё схема и т.п).

```php
$table = ['dbname', 'test'];

$pattern = 'DROP TABLE ?table';
$data = [$table];
```

```sql
DROP TABLE `dbname`.`test`;
```

Размер массива не ограничен.
Префикс добавляется к последнему компоненту.

### Ассоциативный массив

Поля:

* `db` (string) - имя БД (необязательно)
* `table` (string) - имя таблицы

```php
$table = [
    'db' => 'dbname', 
    'table' => 'test',
];

$pattern = 'DROP TABLE ?table';
$data = [$table];
```

```sql
DROP TABLE `dbname`.`test`;
```

Размер массива не ограничен.
Префикс добавляется к `table`.

## Объект Table

При создании объекта [[Table|Table]] можно указать вместо имени таблицы не строку, а вышеописанный массив.

```php
$table = $db->getTable(['dbname', 'test']);

$table->delete();
```

```sql
DELETE FROM `dbname`.`test` WHERE 1=1
```
