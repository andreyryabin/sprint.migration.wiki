Обновление до 6 версии
-------------------------
Уважаемые разработчики, не спешите обновляться на продакшене. 

Проверьте работу своих интеграций с модулем на тестовом стенде.
 
Некоторые ваши формы могут сломаться, они отобразятся в списке форм как "сломанные", с указанием причины.

![v6-broken-form.png](https://raw.githubusercontent.com/wiki/andreyryabin/sprint.migration/assets/v6-broken-form.png)

### Исправления в своих классах-билдерах (extends VersionBuilder, extends Builder)

* Уберите parent::initialize(); - метод и раньше был с пустым телом, теперь явно объявлен абстрактным.
* Уберите isBuilderEnabled() - теперь его нет, он задумывался как предикат, однако ловил исключение от инициализации хелпера, 
вызов которого запускал загрузку зависимых модулей через checkModules(). 

**Плохой пример**

```php
<?php
class ContentBlockBuilderOld extends VersionBuilder
{
    protected function isBuilderEnabled() //убираем метод
    {
        return $this->getHelperManager()->Iblock()->isEnabled();
    }

    protected function initialize(): void
    {
        parent::initialize(); //убираем вызов

        $this->setGroup('Моя группа');
        $this->setTitle('Создание контентного блока');

        $this->addVersionFields();
    }
    //...
}
```

**Хороший пример**

* Добавлен метод $this->setEnabled(bool), который включает или отключает отображение формы в списке.
* Добавлен метод $this->getHelperManager()->has(helper::class), который проверяет доступность хелпера по имени класса.


```php
<?php
class ContentBlockBuilder extends VersionBuilder
{

    protected function initialize(): void
    {
        $this->setGroup('Моя группа');
        $this->setTitle('Создание контентного блока');

        //Проверяем доступность хелпера
        $this->setEnabled($this->getHelperManager()->has(IblockHelper::class));

        $this->addVersionFields();
    }
```

### Исправления в своих классах-хлеперах (extends Helper)

Уберите isEnabled() - метод тоже никогда не работал как нужно, он вызывался уже в конструкторе хелпера и бросал исключение.
Он неявно делал загрузку зависимых модулей и предикатом не был.

Уберите parent::__construct(); - теперь конструктора в Helper нет создавайте его явно и явно загружайте зависимости.

* checkModules(array $modules) - теперь не возвращает bool - он загружает зависимые модули и бросает исключение если не удалось.
* checkClasses(array $classes) - новый метод, загружает классы через class_exists() и бросает исключение если не удалось.

**Плохой пример**

```php
<?php
class ContentBlockHelperOld extends Helper
{
    private int $blocksIblockId;

    private IblockHelper $iblockHelper;

    public function __construct()
    {
        parent::__construct();

        $this->iblockHelper = new IblockHelper();

        $this->blocksIblockId = $this->iblockHelper->getIblockIdIfExists('blocks', 'content');
    }

    public function isEnabled(): bool
    {
        return $this->checkModules(['iblock']);
    }
}
```

**Хороший пример**

Явно указывайте зависимости в своих хелперах и бросайте исключение HelperException, если его не удаётся инициализировать.  

```php
<?php
class ContentBlockHelper extends Helper
{
    private int $blocksIblockId;

    private IblockHelper $iblockHelper;
    
    /**
     * @throws HelperException
     */
    public function __construct()
    {
        $this->checkModules([
            'iblock',
            'lists',
        ]);
        
        $this->checkClasses(
            [
                '\Bitrix\Main\ORM\Data\DataManager',
                '\Bitrix\Main\Config\Option',
            ],
        );
    }
}
```

### Внутренние методы в хелперах

* $this-exportCollection(...)
* $this-mergeCollection(...)
* $this-makeNonEmptyArray(...)
* $this-export(...)
* $this-unsetKeys(...)

и т.д. вынесены в Sprint\Migration\Helpers\ArrayHelper - сделаны публичными и статическими.


### Замена полей у форм (необязательно)

Новые методы для отображения полей на формах

```php
<?php
    /**
     * Показать поле в форме (без возврата значения).
     * Используйте, когда нужно добавить несколько несвязанных полей.
     */
    protected function showField(string $code, BuilderField $field): void

    /**
     * Показать поле и вернуть его значение (спросить пользователя).
     * Форма не пропустит этот шаг, пока поле не будет заполнено
     */
    protected function askField(string $code, BuilderField $field): mixed
```

Старые методы объявлены устаревшими, написана фабрика, которая конвертирует их в новый формат.

Желательно их также заменить, чтобы более предсказуемо работать с полями формы, раньше в массив передавалось 
много неиспользуемых значений, теперь каждое поле явно предоставляет список методов с которыми работает.

* Меняем addField(string $code, array $field) на showField(string $code, BuilderField $field)
* Меняем addFieldAndReturn(string $code, array $field) на askField(string $code, BuilderField $field)

**Плохой пример**

```php
<?php
class ContentBlockBuilder extends VersionBuilder
{
    protected function execute(): void
    {
        $blockCode = $this->addFieldAndReturn(
            'blockCode',
            [
                'title' => 'Символьный код блока',
                'width' => 300,
            ],
        );
        
        $blockText = $this->addFieldAndReturn(
            'blockText',
            [
                'title'  => 'Детальное описание',
                'width'  => 400,
                'height' => 80,
                'note'   => 'Добавьте детальное описание для создания нового блока',
            ],
        );

        $sectionId = $this->addFieldAndReturn(
            'sectionId',
            [
                'title'  => 'Категория',
                'select' => $this->createSelect(
                    $helper->Iblock()->getSections($contentIblockId),
                    'ID',
                    'NAME',
                ),
            ],
        );

        $sectionIds = $this->addFieldAndReturn(
            'sections',
            [
                'title'  => 'Категории',
                'multiple' => true 
                'select' => $this->createSelect(
                    $helper->Iblock()->getSections($contentIblockId),
                    'ID',
                    'NAME',
                ),
            ],
        );
    }
}
```

**Хороший пример**

```php
<?php
class ContentBlockBuilder extends VersionBuilder
{
    protected function execute(): void
    {
        $blockCode = $this->askField(
            'blockCode',
            (new StringField('Символьный код блока'))
                ->setSize(30),
        );

        $blockText = $this->askField(
            'blockText',
            (new TextareaField('Детальное описание'))
                ->setCols(40)
                ->setRows(8)
                ->setNote('Добавьте детальное описание для создания нового блока'),
        );

        $sectionId = $this->askField(
            'sectionId',
            (new RadioListField('Категория'))
                ->setOptions(
                    $helper->Iblock()->getSections($contentIblockId),
                    'ID',
                    'NAME',
                ),
        );

        $sectionIds = $this->askField(
            'sections',
            (new CheckboxListField('Категории'))
                ->setOptions(
                    $helper->Iblock()->getSections($contentIblockId),
                    'ID',
                    'NAME',
                ),
        );

    }
}
```

Старые методы в формах также больше не нужны

* $this->createSelect ($items, $idKey, $titleKey)
* $this->createStructure($items, $idKey, $titleKey, $groupKey)

Теперь это публичные методы конкретных полей

* (new CheckboxListField())->setOptions($items, $idKey, $titleKey, $groupKey)
* (new RadioListField())->setOptions($items, $idKey, $titleKey, $groupKey)