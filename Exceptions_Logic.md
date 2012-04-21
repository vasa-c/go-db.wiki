# `go\DB\Exceptions\Logic`: Logic-исключения при работе с библиотекой

Раздел: [[обработка исключений|Exceptions]].

`abstract class Logic extends \LogicException implements` [[Exception|Exceptions_Exception]]

Базовый класс Logic-исключений.

## Потомки

  * [[Config|Exceptions_Config]] - неверные конфигурационные параметры базы.
  * [[Query|Exceptions_Query]] - ошибка в запросе к БД.
  * [[Closed|Exceptions_Closed]] - попытка запроса через закрытое соединение.
  * [[Templater|Exceptions_Templater]] - ошибка шаблонизации запроса.
  * [[Fetch|Exceptions_Fetch]] - ошибка при разборе результата запроса.
  * [[Storage|Exceptions_Storage]] - ошибка при работе с хранилищем баз данных.