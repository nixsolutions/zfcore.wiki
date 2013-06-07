### Введение

[Core_Debug](Core_Debug) - класс предназначенный для отладки приложения с использованием браузера Firefox с установленными плагинами [Firebug](http://getfirebug.com/) и [FirePHP](http://www.firephp.org/).

### Методы

* debug() - назначение аналогично var_dump, но работает с Firefox+FireBug+FirePHP
* setEnabled(boolean $enable) - включает/отключает работу следующего метода
* getGenerateTime(string $aComment = "") - делает отсечку по ходу исполнения скрипта (первый раз - запоминаем время, второй раз выводим время от первой засечки и от предыдущей)


### Конфигурация
Для подключения Core_Controller_Plugin_Debug?, необходимо в application.yaml прописать следующие строчки:

```lang
development:
    resources:
        frontController:
        plugins:
            debug:
            class: Core_Controller_Plugin_Debug
```

#### Пример вывода

![ZFCore Debug](http://zfcore.googlecode.com/svn/wiki/images/Core_Debug_FirePHP.jpg)