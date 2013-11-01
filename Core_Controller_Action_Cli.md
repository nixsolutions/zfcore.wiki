### Пример контроллера
Простой скрипт, использующий **Core_Controller_Action_Cli** для работы с консолью:
```php
<?php
class Tests_CliController extends Core_Controller_Action_Cli
{

    public function indexAction()
    {
        $this->printMessage('ZFCore CLI welcomes you!', Core_Controller_Action_Cli::SUCCESS_MESSAGE);
        $this->writeLine('Please enter your name:');
        $name = $this->readLine();
        $this->printMessage('Hi, ' . $name . '!', Core_Controller_Action_Cli::INFO_MESSAGE);
    }
}
```

Для корректной маршрутизации при вызове скрипта из консоли используется **Core_Controller_Router_Cli**, который прописывается в Bootstrap.php приложения:

```php
<?php
//...
protected function _initCliRouter()
{
    if (PHP_SAPI === 'cli' && !defined('PHPUNIT')) {
        $this->bootstrap('frontController');
        // @var Zend_Controller_Front $frontController
        $frontController = $this->getResource('frontController');
        $frontController->setRouter(new Core_Controller_Router_Cli());
    }
}
```

### Пример запуска
Для запуска **indexAction** из **Tests_CliController** необходимо в консоли выполнить:
```sh
$> php public/index.php tests cli
```
или
```sh
$> php public/index.php tests cli index
```

![Example](http://farm8.staticflickr.com/7322/10610611733_80ee52780f_o.png)

### Как с этим работать
Сразу же после запуска выводится приветственное сообщение при помощи метода $this->**printMessage**(_"Текст"_, _"Тип цвета"_, _"Флаг вывода даты, можно использовать для логов"_):
```sh
ZFCore CLI welcomes you!
```
Для простого вывода текста используется $this->**writeLine**(_"Please enter your name:"_):
```sh
Please enter your name:
```

Для того чтобы получить вводимую строку, используется $this->**readLine()**. К примеру, если нужно получить имя пользователя, а потом его вывести:
```php
<?php
$name = $this->readLine();
$this->printMessage('Hi, ' . $name . '!', Core_Controller_Action_Cli::INFO_MESSAGE);
```

Также поддерживается передача обычных параметров:
```sh
$> php public/index.php tests cli index param=123
```
Которые можно получить через:
```php
<?php
$this->getRequest()->getParam('param');
```

### Настройки:
Для включения цветной подсветки выводимых сообщений в application.yaml необходимо установить **colorize** в **true**:
```yaml
registry:
  console:
    colorize: true
```