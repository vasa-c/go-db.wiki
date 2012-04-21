# `go\DB\Exceptions\Exception`: исключение при работе с библиотекой

Раздел: [[обработка исключений|Exceptions]].

```interface Exception```

Базовый "класс" исключений при работе с go\DB.

В целях множественного наследования классов `Logic` и `Runtime`, реализован в виде интерфейса.

## Пример использования

```
try {
    Application::run();
} catch (go\DB\Exceptions\Exception $e) {
    echo 'Ошибка при работе с базой данных';
} catch (Exceptions $e) {
    echo 'Какая-то другая ошибка';
}
```

## Потомки

  * [[Logic|Exceptions_Logic]]: Logic-исключения
  * [[Runtime|Exceptions_Runtime]]: Runtime-исключения