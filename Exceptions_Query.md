# `go\DB\Exceptions\Query`: ошибка в запросе

Раздел: [[обработка исключений|Exceptions]].

`final class Query extends` [[Logic|Exceptions_Logic]]

Ошибка при выполнении запроса.

```php
$db->query('SELECT * FORM `table`');
// go\DB\Exceptions\Query:
// Error SQL "SELECT * FORM `table`"; error="You have an error in your SQL syntax;
// check the manual that corresponds to your MySQL server version for the right syntax to use near 'FORM `table`' at line 1" [[#1064|#1064]]
```

## Методы

```php
try {
    $db->query($pattern, $data);
} catch (go\DB\Exceptions\Query $e) {
    echo 'SQL-query: '.$e->getQuery()."\n";
    echo 'Error description: '.$e->getError()."\n";
    echo 'Error code: '.$e->getErrorCode()."\n";
}
```
