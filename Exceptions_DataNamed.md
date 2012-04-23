# `go\DB\Exceptions\DataNamed`:

Раздел: [[обработка исключений|Exceptions]].

`final class DataNamed extends` [[Data|Exceptions_Data]]

Нет запрошенного именованного данного.

```php
$data = array('x' => 1, 'y' => 2);

$db->query('INSERT INTO `t` SET `x`=?:x, `y`=?:y, `z`=?:z', $data); // Named data "z" is not found
```

Только при использовании именованных плейсхолдеров.
