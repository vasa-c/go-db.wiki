# Обработка ошибок при работе с goDB

В библиотеке используются [исключения](http://php.net/manual/en/language.exceptions.php).
Для сигнализации об ошибке библиотека выбрасывает исключение подходящего класса.
Соответственно, если требуется обработать некоторые ошибки, следует перехватывать нужные исключения.

Классы исключений goDB располагаются в пространстве имён `go\DB\Exceptions`.
Ниже приведена их иерархия и даны ссылки на подробное описание каждого класса.

<a href="http://img-fotki.yandex.ru/get/6002/go-ns.0/0_4cdd8_206da94c_orig"><img src="http://img-fotki.yandex.ru/get/6002/go-ns.0/0_4cdd8_206da94c_L.png" /alt="Exceptions"></a>

 * [[Exception|Exceptions_Exception]] - исключения при работе с библиотекой.
    * [[Logic|Exceptions_Logic]] - Logic-исключения при работе с библиотекой.
        * [[Config|Exceptions_Config]] - неверные конфигурационные параметры базы.
            * [[UnknownAdapter|Exceptions_UnknownAdapter]] - неизвестный или не указанный адаптер.
            * [[ConfigConnect|Exceptions_ConfigConnect]] - неверная структура параметров подключения.
            * [[ConfigSys|Exceptions_ConfigSys]] - неверная структура системных параметров.
        * [[Query|Exceptions_Query]] - ошибка в запросе к базе.
        * [[Closed|Exceptions_Closed]] - попытка запроса через закрытое соединение.
        * [[Templater|Exceptions_Templater]] - ошибка шаблонизатора запроса.
            * [[Placeholder|Exceptions_Placeholder]] - неверный синтаксис шаблона запроса.
                * [[UnknownPlaceholder|Exceptions_UnknownPlaceholder]] - неизвестный плейсхолдер.
                * [[MixedPlaceholder|Exceptions_MixedPlaceholder]] - смешанные именованные и регулярные плейсхолдеры.
            * [[Data|Exceptions_Data]] - неверный набор входных данных.
                * [[DataNotEnough|Exceptions_DataNotEnough]] - данных недостаточно для шаблона.
                * [[DataMuch|Exceptions_DataMuch]] - данных больше, чем нужно шаблону.
                * [[DataNamed|Exceptions_DataNamed]] - нет нужного именованного данного.
                * [[DataInvalidFormat|Exceptions_DataInvalidFormat]] - неверный формат входных данных.
        * [[Fetch|Exceptions_Fetch]] - ошибка при разборе результата.
            * [[UnknownFetch|Exceptions_UnknownFetch]] - неизвестный формат представления результата.
            * [[UnexpectedFetch|Exceptions_UnexpectedFetch]] - неожиданный формат представления результата для данного типа запроса.
        * [[Storage|Exceptions_Storage]] - ошибка при работе с хранилищем баз данных.
            * [[StorageNotFound|Exceptions_StorageNotFound]] - искомая база отсутствует в хранилище.
            * [[StorageEngaged|Exceptions_StorageEngaged]] - попытка занять уже занятое имя.
            * [[StorageAssoc|Exceptions_StorageAssoc]] - ошибка ассоциации при заполнении базы.
            * [[StorageDBCentral|Exceptions_StorageDBCentral]] - запрос к не существующей центральной базе.
    * [[Runtime|Exceptions_Runtime]] - Runtime-исключения при работе с базой.
        * [[Connect|Exceptions_Connect]] - Ошибка подключения к базе.

Все исключения из данного списка, имеющие потомков, являются абстрактными.
То есть выбрасываться могут только конечные.
