# Разбор результата

Итак, выполнять запрос мы научились, теперь займёмся разбором полученного результата.

Формат, в котором требуется представить результат, задаётся третьим аргументом метода `query()`.
В примере формат `el` - одно значение.
```php
$pattern = 'SELECT `email` FROM `users` WHERE `user_id`=?i';
$data    = array($userId);
$email   = $db->query($pattern, $data, 'el');
```

Если не указать третий аргумент (или указать `NULL`), `query` возвращает объект с интерфейсом `go\DB\Result` уже из которого можно получать результат.
Методы данного объекта соответствуют одноимённый форматам из аргумента `query`.
То есть следующие три варианта идентичны:

```php
$email = $db->query($pattern, $data, 'el');
```

```php
$email = $db->query($pattern, $data)->el();
```

```php
$result = $db->query($pattern, $data);
$email = $result->el();
```

## Дополнительные параметры формата

Имя формата может содержать дополнительные параметры.
При использовании аргумента `query()`, они записываются через двоеточие после имени формата:

```php
$result = $db->query($pattern, $data, 'assoc:num');
```

При использовании возвращаемого объекта, параметры передаются аргументом в метод разбора:

```php
$result = $db->query($pattern, $data)->assoc('num');
```

## Список форматов представления результата

<table border="1">
<tr valign="top"><td></td>
<td>
<b>Выборка (SELECT) нескольких строк (записей)</b><br />
В качестве результата в этих случаях возвращается массив, каждый элемент которого соответствует строке в выборке.<br />
В случае пустой выборки получается пустой массив.
</td></tr>
<tr valign="top">
<td>
<code>assoc</code><br />
<code>assoc:{$key}</code>
</td><td>
Результат выборки представляется в виде массива ассоциативных массивов, что примерно соответствует перебору результата через <code>while ($row = mysql_fetch_assoc($res))</code>.
```php
$users = $db->query('SELECT * FROM `users`')->assoc();
echo 'Selected '.count($users).' users';
foreach ($users as $user) {
    echo 'Params of another user:';
    var_dump($user);
}
```

То есть получается примерно следующее:
```php
array(
    0 => array(
        'user_id' => 1,
        'name'    => 'Vasya',
        'age'     => 25,
    ),
    1 => array(
        'user_id' => 5,
        'name'    => 'Petya',
        'age'     => 30,
    ),
    2 => array(
        'user_id' => 8,
        'name'    => 'Grisha',
        'age'     => 25,
    ),
);
```

В случае использования просто "assoc" без дополнительных параметров, получается обычный порядковый массив.
Дополнительным параметром можно указать имя столбца, значение из которого будет использоваться в качестве ключа массива.
Например, формат "assoc:user_id" вернёт следующий результат:
```php
array(
    1 => array(
        'user_id' => 1,
        'name'    => 'Vasya',
        'age'     => 25,
    ),
    5 => array(
        'user_id' => 5,
        'name'    => 'Petya',
        'age'     => 30,
    ),
    8 => array(
        'user_id' => 8,
        'name'    => 'Grisha',
        'age'     => 25,
    ),
);
```
а "assoc:age" следующий:
```php
array(
    25 => array(
        'user_id' => 8,
        'name'    => 'Grisha',
        'age'     => 25,
    ),
    30 => array(
        'user_id' => 5,
        'name'    => 'Petya',
        'age'     => 30,
    ),
);
```
Более поздние записи перекрывают более ранние с теми же ключами.
</td></tr>
<tr valign="top">
<td>
<code>numerics</code><br />
<code>numerics:{$key}</code>
</td><td>
Аналогичный формат, только запись представляется не ассоциативным массивом, а порядковым.<br />
Подобно перебору с <code>mysql_fetch_row()<code>.
</td></tr>
<tr valign="top">
<td>
<code>objects</code><br />
<code>objects:{$key}</code>
</td><td>
А этот формат аналогичен перебору с <code>mysql_fetch_object()</code>: каждая запись представляется объектом.
```php
foreach ($db->query('SELECT * FROM `users`')->objects() as $user) {
    echo 'Username: '.$user->name."\n";
}
```
</td></tr>
<tr valign="top">
<td>
<code>col<code>
</td><td>
Выборка по одному столбцу. В результате: порядковый массив с элементами - значениями заданного столбца.
```php
$usersIds = $db->query('SELECT `user_id` FROM `users`')->col();
var_dump($usersIds); // list of all IDs

$tables = $db->query('SHOW TABLES');
var_dump($tables); // list of all tables
```
</td></tr>
<tr valign="top">
<td>
<code>vars</code>
</td><td>
Выборка по двум столбцам, значение первого становится ключом, второго - элементом массива.<br />
Пример использования.
Допустим существует таблица "параметров пользователя":
```php
`name`   | `value`  | `user_id`
"age"    | "25"     | 1
"sex"    | "male"   | 1
"status" | "loser"  | 1
"age"    | "30"     | 2
"sex"    | "male"   | 2
...
```
Следующий запрос выберет все параметры заданного пользователя в виде "параметр" => "значение":
```php
$params = $db->query('SELECT `name`,`value` FROM `users` WHERE `user_id`=?i', array($userId), 'vars');
echo 'Age: '.$params['age'];
echo 'Sex: '.$params['sex'];
echo 'Status: '.$params['status'];
```
</td></tr>
<tr valign="top">
<td>
<code>iassoc</code><br />
<code>iassoc:{$key}</code><br />
<code>inumerics</code><br />
<code>inumerics:{$key}</code><br />
<code>iobjects</code><br />
<code>iobjects:{$key}</code><br />
<code>icol</code><br />
<code>ivars</code>
</td><td>
Форматы, аналогичные вышеописанным, только вместо массива, возвращается объект, реализующий интерфейс <code>Iterator</code>.<br />
То есть его можно также перебирать, как и массивы.
```php
$users = $db->query('SELECT * FROM `users`')->iassoc();
foreach ($users as $user) {
    echo 'Another user:';
    var_dump($user);
}
```
Итераторы могут пригодится при выборке очень большого количества данных.
Сначала выбирать все эти данные в массив, а потом перебирать уже его, может быть слишком накладным.<br /><br />

<em>Замечание</em>: в текущей версии goDB ещё не реализованы нормально unbuffered-запросы, поэтому толку от итераторов не так много.<br /><br />

При переборе итераторов могут быть некоторые отличия от соответствующих массивов.
При использовании "vars" или "assoc:{$key}" в выборке могут встречаться записи с одинаковыми ключами и в массиве останется только последняя из них.
При использовании же итераторов, все записи пройдут через <code>foreach</code>.
</td></tr>
<tr valign="top">
<td></td>
<td><b>Выборка (SELECT) одной строки</b><br />
Выборка одной строки, это обычно выборка по ID.
Все форматы данной группы возвращают первую строку выборки, если же выборка пуста - возвращают <code>NULL</code>.
</td>
</tr>
<tr valign="top">
<td>
<code>row</code>
</td>
<td>
Одна строка в виде ассоциативного массива полей.
```php
$user = $db->query('SELECT * FROM `users` WHERE `user_id`=?i', array($_GET['id'], 'row');
if ($user) {
    echo 'User params:';
    print_r($user);
    /*
    array(
        'user_id' => 5,
        'name'    => 'Vasya',
        'age'     => 25,
    );
    */
} else {
    echo 'User not found';
}
```
</td>
</tr>
<tr valign="top">
<td>
<code>numeric</code>
</td>
<td>
Тоже самое, только не ассоциативный, а порядковый массив полей.
</td>
</tr>
<tr valign="top">
<td>
<code>object</code>
</td>
<td>
Одна строка, представленная в виде объекта, чьи поля - поля записи.
```php
$user = $db->query('SELECT * FROM `users` WHERE `user_id`=?i', array($_GET['id'], 'object');
if ($user) {
    echo 'Username: '.$user->name;
}
```
</td>
</tr>
<tr valign="top">
<td>
<code>el</code>
</td>
<td>
Выборка по одному значению.
Первый столбец первой строки в выборке, или NULL, если выборка пустая
```php
$email = $db->query('SELECT `email` FROM `users` WHERE `user_id`=?i', array($_GET['id'], 'el');
if ($email) {
    echo 'User e-mail: '.$email;
} else {
    echo 'User not found';
}
```
</td>
</tr>
<tr valign="top">
<td>
<code>bool</code>
</td>
<td>
Как <code>el</code>, только результат приводится к <code>TRUE/FALSE</code>.
Обычно используется для выборки по столбцу с типом "BOOL".
</td>
</tr>
<tr>
<td></td>
<td><b>Другие форматы</b></td>
</tr>
<tr>
<td><code>num</code></td>
<td>Возвращает количество строк в полученной выборке.

Помните, что обычно существуют лучшие способы узнать количество строк, соответствующих условию, чем выбрать их все и посчитать.
</td>
</tr>
<tr>
<td><code>id</code></td>
<td>Возвращает последний автоинкремент (или его аналог).<br />
Используется вместе с операцией вставки.
```php
$set = array(
    'name'   => 'Newcomer',
    'age'    => 27,
    'status' => 'new',
);
$userId = $db->query('INSERT INTO `users` SET ?set', array($set), 'id');
echo 'New user ID: #'.$userId;
```
</td>
</tr>
<tr>
<td><code>ar</code></td>
<td>Количество затронутых запросом столбцов.
```php
$ar = $db->query('DELETE FROM `users` WHERE `status`=?', array('loser'), 'ar');
echo 'Remove '.$ar.' losers';
```
</td>
</tr>
<tr>
<td><code>cursor</code></td>
<td>Возвращает внутреннее представление курсора, зависящее от адаптера.

Для адаптера <code>mysql</code> (являющегося надстройкой над <code>php_mysqli</code>), это будет <code>mysqli_result</code>.

Используется для более тонкой обработки.
</td>
</tr>
</table>

## Result - итератор

Объект результата (интерфейс go\DB\Result) реализует интерфейс `IteratorAggregate` и в качестве итератора возвращает объект аналогичный формату `iassoc`.
То есть можно делать так:
```php
foreach ($db->query('SELECT * FROM `table`') as $row) {
    var_dump($row);
}
```

## Ошибки при разборе результата

Первая ошибка - использование неизвестного формата разбора.
При попытке вызвать неизвестный метод `Result` получится обыкновенная PHP-ошибка.
При использовании же неизвестного формата в качестве аргумента `query()` выбрасывается исключение [[UnknownFetch|Exceptions_UnknownFetch]].

Вторая ошибка и исключение [[UnexpectedFetch|Exceptions_UnexpectedFetch]]: неожиданный формат для данного типа результата.
Это попытка разобрать результат, не являющийся результатом выборки (курсором), как результат выборки.
В примере - попытка представить результат INSERT в виде ассоциативного массива.
```php
$db->query('INSERT INTO `table` SET `a`=?', array(5), 'assoc');
```
