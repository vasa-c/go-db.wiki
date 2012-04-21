# Адаптер mysqlold

Адаптер к СУБД MySQL.

Надстройка над устаревшим расширением `php_mysql`.

Практически полностью повторяет интерфейс [[адаптера mysql|Adapters_mysql]].

Отсутствуют параметры подключения `port` и `socket`.

## Реализация

`getImplementationConnection()` возвращает `resource`.

`$Result->cursor()` возвращает `resource`.