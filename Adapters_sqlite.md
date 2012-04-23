# Адаптер sqlite

Надстройка над php_sqlite3.

## Параметры подключения

Обязательные:
  * `filename` - имя файла с базой (допустимо `":memory:"` - база в памяти)

Не обязательные:
  * `flags` - см. [sqlite3::__construct](http://ru2.php.net/manual/pl/sqlite3.construct.php)
  * `encryption_key` - см. [sqlite3::__construct](http://ru2.php.net/manual/pl/sqlite3.construct.php)
  * `mysql_quot` - см. ниже

### Параметр mysql_quot

Люблю я использовать апострофы для заключения полей, как в mysql.
Установка параметра `mysql_quot` позволяет использовать их и в шаблонах запросов для sqlite.

```
$params = array(
    'filename'   => ':memory:',
    'mysql_quot' => true,
);
$db = go\DB\DB::create($params, 'sqlite');

$name = $db->query('SELECT `name` FROM `users` WHERE `user_id`=?i', array(5))->el();
```
Будет выполнено:
```
SELECT "name" FROM "users" WHERE "user_id"=5
```

## Реализация

`getImplementationConnection()` возвращает объект [класса sqlite3](http://ru2.php.net/manual/pl/class.sqlite3.php).

`$Result->cursor()` возвращает объект [класса sqlite3result](http://ru2.php.net/manual/pl/class.sqlite3result.php).

## Нюансы

В `sqlite3` нельзя узнать количество записей в выборке.
