# `go\DB\Exceptions\Data`: ошибка во входных данных

Раздел: [[обработка исключений|Exceptions]].

`abstract class Data extends` [[Templater|Exceptions_Templater]]

Набор входных данных не соответствует шаблону запроса.

## Потомки

  * [[DataNotEnough|Exceptions_DataNotEnough]] - данных недостаточно для шаблона.
  * [[DataMuch|Exceptions_DataMuch]] - данных больше, чем нужно.
  * [[DataNamed|Exceptions_DataNamed]] - нет нужного именованного данного.