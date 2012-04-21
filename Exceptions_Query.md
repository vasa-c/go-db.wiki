# `go\DB\Exceptions\Query`: ошибка в запросе

Раздел: [[обработка исключений|Exceptions]].

`final class Query extends` [[Logic|Exceptions_Logic]]

Ошибка при выполнении запроса.

```
$db->query('SELECT * FORM `table`');
// go\DB\Exceptions\Query:
// Error SQL "SELECT * FORM `table`"; error="You have an error in your SQL syntax;
// check the manual that corresponds to your MySQL server version for the right syntax to use near 'FORM `table`' at line 1" [[#1064|#1064]]
```

## Методы

```
try {
    $db->query($pattern, $data);
} catch (go\DB\Exceptions\Query $e) {
    echo 'SQL-запрос: '.$e->getQuery()."\n";
    echo 'Описание ошибки: '.$e->getError()."\n";
    echo 'Код ошибки: '.$e->getErrorCode()."\n";
}
```