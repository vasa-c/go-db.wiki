# `go\DB\Exceptions\Storage`: ошибка хранилища

Раздел: [[обработка исключений|Exceptions]].

`abstract class Storage extends` [[Logic|Exceptions_Logic]]

Ошибки, связанные с [[хранилищами объектов|Storage]].

## Потомки

  * [[StorageNotFound|Exceptions_StorageNotFound]] - искомая база отсутствует в хранилище
  * [[StorageEngaged|Exceptions_StorageEngaged]] - попытка занять уже занятое имя
  * [[StorageAssoc|Exceptions_StorageAssoc]] - ошибка ассоциации при заполнении базы
  * [[StorageDBCentral|Exceptions_StorageDBCentral]] - запрос к несуществующей центральной базе