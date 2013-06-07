## Модуль Options

Данный модуль необходима для хранения различных конфигурационных данных в БД с возможностью изменению администратором:

![ZFCore Options](http://wiki.zfcore.googlecode.com/hg/images/zfcore-options-create.png)

### Использоавание

```php
// сохранение пары ключ/значение в указаном пространстве имен
Model_Option::set($key, $value, $namespace = 'default', $type = null);

// получение значения по ключу
Model_Option::get($key, $namespace = 'default');

// удаление значения по ключу
Model_Option::delete($key, $namespace = 'default');
```

Можно отдельно манипулировать "пространствами":
```php
// установим значения
$options = array(
    'test1' => 123123,
    'test2' => 212312,
    'test3' => 312312,
 );
Model_Option::setNamespace(__CLASS__, $options);

// получение всех значений скопом
Model_Option::getNamespace(__CLASS__);

// удаление всех значений
Model_Option::deleteNamespace(__CLASS__);
```

Объекты и массивы хранятся в сериализованом виде.