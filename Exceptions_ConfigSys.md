# `go\DB\Exceptions\ConfigSys`: неверная структура системных параметров

Раздел: [[обработка исключений|Exceptions]].

`final class ConfigSys extends` [[Config|Exceptions_Config]]

Выбрасывается при неверной структуре системных параметров.

```
/* Адаптер "mysql" требует наличия параметра "host" */
$params = array(
    'username' => 'vasa',
    'password' => 'qwerty',
);

$db = \go\DB\DB::create($params, 'mysql'); // go\DB\Exceptions\ConfigConnect: Error connect config
```