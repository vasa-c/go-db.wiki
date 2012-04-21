# `go\DB\Exceptions\Fetch`: ошибка при разборе результата

Раздел: [[обработка исключений|Exceptions]].

`abstract class Fetch extends` [[Fetch|Exceptions_Fetch]]

Ошибки при разборе результата могут возникнуть в методе `query` при указании аргумента `$fetch` или при вызове методов объекта `Result`.

## Потомки
 * [[UnknownFetch|Exceptions_UnknownFetch]] - неизвестный формат представления результата.
 * [[UnexpectedFetch|Exceptions_UnexpectedFetch]] - неожиданный формат представления результата для данного типа запроса.