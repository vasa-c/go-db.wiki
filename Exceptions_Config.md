# `go\DB\Exceptions\Config`: неверные конфигурационные параметры базы

Раздел: [[обработка исключений|Exceptions]].

`abstract class Config extends` [[Logic|Exceptions_Logic]]

Абстрактный класс, чьи потомки выбрасываются в момент создания объекта базы (например, через `go\DB\create()`).

## Потомки

  * [[UnknownAdapter|Exceptions_UnknownAdapter]] - неизвестный или не указанный адаптер.
  * [[ConfigConnect|Exceptions_ConfigConnect]] - неверная структура параметров подключения.
  * [[ConfigSys|Exceptions_ConfigSys]] - неверная структура системных параметров.