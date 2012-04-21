# `go\DB\Exceptions\Templater`: ошибка шаблонизатора запроса

Раздел: [[обработка исключений|Exceptions]].

`abstract class Templater extends` [[Logic|Exceptions_Logic]]

Неверный формат шаблона запроса или несоответствие ему набора входных данных.

Потомки этого класса могут быть выброшены из метода `query()` и подобных или из `makeQuery()`.

## Потомки

  * [[Placeholder|Exceptions_Placeholder]] - неверный формат шаблона запроса
  * [[Data|Exceptions_Data]] - неверный набор входных данных