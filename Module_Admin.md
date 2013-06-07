## Модуль Админ

Данный модуль отвечает за главную страницу панели администратора (т.н. dashboard), заглянув в **/application/modules/admin/views/scripts/index/index.phtml** вы можете увидеть заглушки на подключение блоков статистики

```php
<?php echo $this->action('stats', 'management', 'users') ;?>
<?php echo $this->action('stats', 'management', 'blog') ;?>
```

Так же в данном модуле есть контроллер ошибок, которые могут появится на страницах администратора.

И чутка особняком висит контроллер about - в нем краткая информация о системе, желательно не тереть её при использовании ZFCore :)

![ZFCore Dashboard](http://wiki.zfcore.googlecode.com/hg/images/zfcore-dashboard.png)
