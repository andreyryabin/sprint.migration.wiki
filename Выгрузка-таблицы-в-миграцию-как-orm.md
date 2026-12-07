Сейчас есть такая практика:

1) создаём orm-классы для своих таблиц
```php
<?php

namespace Table\Bitrix\Form;

use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\BooleanField;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;

class FormGroupsTable extends DataManager
{
    public static function getTableName(): string
    {
        return 'my_form_groups';
    }

    public static function getMap(): array
    {
        return [
            new IntegerField(
                'ID',
                [
                    'autocomplete' => true,
                    'primary'      => true,
                ]
            ),
            new StringField(
                'NAME',
                [
                    'required' => true
                ]
            ),
            new BooleanField(
                'ACTIVE',
                [
                    'values'        => ['N', 'Y'],
                    'default_value' => 'Y'
                ]
            ),
        ];
    }

}
```

2) переносим их в миграциях
```php
    public function up()
    {
        $helper = $this->getHelperManager();

        //для новых таблиц
        $helper->Sql()->createTable(FormGroupsTable::getEntity());
        
        //для сущуствующих
        $helper->Sql()->restoreColumns(FormGroupsTable::getEntity());
    }
```


Т.е. если нужно добавить новые поля в таблицу - указываем их в своём orm-классе и "восстанавливаем колонки"  через миграцию.

Сейчас метод restoreColumns только добавляет недостающие колонки.

Если нужно добавить больше возможностей - присылайте пулл-реквесты и предложения.
