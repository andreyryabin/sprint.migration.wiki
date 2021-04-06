# Миграции для разработчиков (1С Битрикс)
* Маркетплейс: [http://marketplace.1c-bitrix.ru/solutions/sprint.migration/](http://marketplace.1c-bitrix.ru/solutions/sprint.migration/)
* Composer: [https://packagist.org/packages/andreyryabin/sprint.migration](https://packagist.org/packages/andreyryabin/sprint.migration)
* Документация: [https://github.com/andreyryabin/sprint.migration/wiki](https://github.com/andreyryabin/sprint.migration/wiki)
* Материалы: [https://dev.1c-bitrix.ru/community/webdev/user/39653/blog/](https://dev.1c-bitrix.ru/community/webdev/user/39653/blog/)

Установка через composer
-------------------------
Пример вашего composer.json с установкой модуля в local/modules/
```
{
  "extra": {
    "installer-paths": {
      "local/modules/{$name}/": ["type:bitrix-module"]
    }
  },
  "require": {
    "andreyryabin/sprint.migration": "dev-master"
  },
}

```

Консоль
-------------------------
Для работы через консоль используется скрипт 
/bitrix/modules/sprint.migration/tools/migrate.php

Можно запускать его напрямую или сделать алиас, 
создав файл, например, /local/bin/migrate.php и прописав в нем:

```
#!/usr/bin/env php
<?php

require_once __DIR__ . '/../../bitrix/modules/sprint.migration/tools/migrate.php';

```

Примеры команд
-------------------------
* php migrate.php add (создать новую миграцию)
* php migrate.php ls  (показать список миграций )
* php migrate.php up (накатить все миграции) 
* php migrate.php up version (накатить выбранную миграцию)
* php migrate.php down (откатить все миграции)
* php migrate.php down version (откатить выбранную миграцию)

Все команды: https://github.com/andreyryabin/sprint.migration/blob/master/commands.txt


Скриншоты
-------------------------
Админка миграций
![bitrix-sprint-migration-1.png](https://raw.githubusercontent.com/wiki/andreyryabin/sprint.migration/assets/bitrix-sprint-migration-1.png)

Формы создания миграций
![bitrix-sprint-migration-2.png](https://raw.githubusercontent.com/wiki/andreyryabin/sprint.migration/assets/bitrix-sprint-migration-2.png)


Пример файла миграции
-------------------------
/bitrix/php_interface/migrations/Version20150520000001.php

```
<?php
namespace Sprint\Migration;

class Version20150520000001 extends Version {

    protected $description = "";

    public function up(){
        //
    }

    public function down(){
        //
    }
}
```

в нем необходимо реализовать 2 метода up и down, которые запускаются при установке и откате миграции,
например создание инфоблоков или какое либо другое изменение, которое должны получить все копии проекта.

Все примеры: https://github.com/andreyryabin/sprint.migration/tree/master/examples

Состояния миграций
-------------------------
* New                               Новая миграция (только файл)
* Installed                         Установленная миграция (файл + запись об установке)
* Unknown                           Неизвестная миграция (только запись об установке)

Сообщения выполняющихся миграций
-------------------------
* Version0000 (up) success          Установка миграции прошла успешно
* Version0000 (down) success        Откат миграции прошел успешно
* Version0000 (down) error: (text)  Откат миграции не произошел из-за ошибки (текст ошибки)

Тегирование миграций
-------------------------
При установке новых миграций их можно пометить произвольным тегом: 
* php bin/migrate up --add-tag=release001
* php bin/migrate up Version2019020200000 --add-tag=release001

Это бывает удобно в случае отката релиза, когда требуется вернуть его в начальное состояние, 
при условии что написан код отката 

Откат миграций по тегу:
php bin/migrate down --tag=release001

* Тег можно поставить только установленной миграции, он хранится в табличке миграций в базе данных
* По тегу можно искать миграции в админке через поле поиска
* По тегу можно отфильтровать список миграций в консоли
* При откате миграции тег сбрасывается, так как удаляется запись о миграции из базы данных

Пример создания конструктора миграции
-------------------------
Создайте класс-конструктор и объявите его в конфиге
```
<?php return array (
  'version_builders' => array(
    'MyVersion' => '\MyNamespace\MyVersion',
  ),
);
```

Ваш класс должен наследоваться от Sprint\Migration\AbstractBuilder

Реализуйте алгоритм создания миграции по аналогии 

с конструктором /modules/sprint.migration/classes/Sprint/Migration/Builders/IblockExport.php

и шаблоном для него /modules/sprint.migration/templates/IblockExport.php

Пример создания миграции, которая наследуется от вашего класса
-------------------------

Укажите ваш класс в конфиге
```
<?php return array (
	'migration_extend_class' => '\Acme\MyVersion',
    //'migration_extend_class' => '\Acme\MyVersion as MyVersion',
);
```

Создайте этот класс
```
<?php
namespace Acme;
use \Sprint\Migration\Version;

class MyVersion extends Version
{
    // ваш код
}
```

Создайте миграцю migrate.php add, результат:
```
<?php

namespace Sprint\Migration;
use \Acme\MyVersion as MyVersion;

class Version20151113185212 extends MyVersion {

    protected $description = "";

    public function up(){
        //
    }

    public function down(){
        //
    }

}
```


Информация для разработчиков
--------------------------------
Использовать какие-либо внутренние классы модуля не рекомендуется.

Совместимость от версии к версии модуля гарантируется для:
* методов класса Version (который наследуют ваши миграции)
* методов в хелперах (подключаются в классе миграции)
* консольных команд описанных в commands.txt
* конфигах migrations.{NAME}.php

Миграция не выполняется если в методах up() или down()
вызывается return false или произошло исключение, в остальных случаях миграция выполняется успешно

Миграции при установке всех сразу выполняются от более старых к новым, при откате наоборот - от более новых к старым

При установке\откате всех миграций сразу, в случае если одну из миграций не удается выполнить, 
она пропускается и выполняются следующие миграции после нее, 
это поведение можно отрегулировать параметром в конфиге stop_on_errors = true , при таком варианте 
выполнение миграций остановится на миграции с ошибкой.

Код миграций должен быть независимым друг от друга, например если в одной миграции создается инфоблок, то в другой, 
перед тем как добавить какое-либо свойство, необходимо проверить существование этого инфоблока.

Такие методы есть в Sprint\Migration\Helpers\IblockHelper, например addIblockIfNotExists, addPropertyIfNotExists

При работе из консоли можно указать пользователя, от которого будут запускаться миграции, 
это регулируется параметром в конфиге console_user, с вариантами значений:
admin - авторизоваться под первым найденным админом (по умолчанию)
login:userlogin - авторизоваться под логином userlogin
false - не авторизовываться  
