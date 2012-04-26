# `go\DB\Exceptions\ConfigConnect`: неизвестные параметры подключения

Раздел: [[обработка исключений|Exceptions]].

`final class ConfigConnect extends` [[Config|Exceptions_Config]]

Выбрасывается при отсутствии требуемых для данного адаптера параметров подключения.

```php
$params = array(
    '_qwerty' => true,
    'host' => 'localhost',
    'username' => 'test',
    'password' => 'test',
    'dbname'   => 'test',
);

$db = go\DB\DB::create($params, 'mysql'); // go\DB\Exceptions\ConfigSys: Error system config: "Unknown system param "qwerty"
```
