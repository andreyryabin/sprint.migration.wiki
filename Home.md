Миграции для разработчиков
-------------------------
sprint.migration - это инструмент для управления миграциями базы данных в 1С-Битрикс.

Зачем это нужно? Если вы работаете в команде или развёртываете проект на нескольких стендах (dev, staging, prod), важно, чтобы все изменения БД применялись одинаково и предсказуемо. 
Миграции решают эту проблему: вы описываете изменения в коде, а модуль применяет их автоматически.

Модуль позволяет описывать изменения в БД в виде файлов-миграций, которые хранятся в git вместе с остальным кодом. 
Это делает развёртывание предсказуемым и безопасным: вы не забываете применить изменения на другом стенде.

Работает и в админке (удобный интерфейс), и в консоли (быстрые команды для CI/CD).

Что нового в 6.0
-------------------------
* Vue 3 и D7-контроллеры (быстрый и современный UI).
* Автоматическое описаний миграции (вы видите, что именно изменится, до применения).
* Поддержка bitrix-console (удобно для CI/CD).
* Типизированные поля форм (StringField, TextareaField, CheckboxListField).

Как обновиться до 6.0
-------------------------
https://github.com/andreyryabin/sprint.migration/wiki/Обновление-до-версии-6

Админка
-------------------------
### Список миграций
![bitrix-sprint-migration-1.png](https://raw.githubusercontent.com/wiki/andreyryabin/sprint.migration/assets/bitrix-sprint-migration-1.png)

### Формы создания миграций
![bitrix-sprint-migration-2.png](https://raw.githubusercontent.com/wiki/andreyryabin/sprint.migration/assets/bitrix-sprint-migration-2.png)

Консоль
-------------------------
Работа в консоли
https://github.com/andreyryabin/sprint.migration/wiki/%D0%A0%D0%B0%D0%B1%D0%BE%D1%82%D0%B0-%D0%B2-%D0%BA%D0%BE%D0%BD%D1%81%D0%BE%D0%BB%D0%B8

### Список миграций
![bitrix-sprint-migration-3.png](https://raw.githubusercontent.com/wiki/andreyryabin/sprint.migration/assets/bitrix-sprint-migration-3.png)

### Формы создания миграций
![bitrix-sprint-migration-4.png](https://raw.githubusercontent.com/wiki/andreyryabin/sprint.migration/assets/bitrix-sprint-migration-4.png)

### Создание миграции
![bitrix-sprint-migration-5.png](https://raw.githubusercontent.com/wiki/andreyryabin/sprint.migration/assets/bitrix-sprint-migration-5.png)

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
* php migrate.php bs (список форм для создания миграций)
* php migrate.php make [builder] (создать новую миграцию используя форму)
* php migrate.php ls  (показать список миграций)
* php migrate.php up (накатить все миграции) 
* php migrate.php up [version] (накатить выбранную миграцию)
* php migrate.php down (откатить все миграции)
* php migrate.php down [version] (откатить выбранную миграцию)

Все команды: https://github.com/andreyryabin/sprint.migration/blob/master/commands.txt


Пример файла миграции
-------------------------
/bitrix/php_interface/migrations/Version20150520000001.php

```
<?php
namespace Sprint\Migration;

class Version20150520000001 extends Version {

    protected $description = "Создание инфоблока новости";

    public function up(): void
    {
        $helper = $this->getHelperManager();
        $helper->Iblock()->saveIblock([
            'CODE' => 'news',
            'NAME' => 'Новости',
            'LID' => ['s1'],
            'IBLOCK_TYPE_ID' => 'content',
        ]);
    }

    public function down(): void
    {
        $helper = $this->getHelperManager();
        $helper->Iblock()->deleteIblockIfExists('news', 'content');
    }
}
```

В классе необходимо реализовать 2 метода up и down, которые запускаются при установке и откате миграции,
например создание инфоблоков или какое-либо другое изменение, которое должны получить все копии проекта.

Все примеры: https://github.com/andreyryabin/sprint.migration/tree/master/examples

Статусы миграций
-------------------------
* new - новая миграция, только файл, подсвечен красным
* installed - установленная миграция, файл + запись об установке, подсвечен зелёным
* unknown - неизвестная миграция, только запись об установке, подсвечен синим

**Пример:**
* Version20240101000001.php есть в папке миграций, но нет записи в БД - статус new.
* Version20240101000001.php есть и запись в БД - статус installed.
* Файл удалён, но запись в БД есть - статус unknown

Информация для разработчиков
--------------------------------
* Миграция не выполняется если в методах up() или down() вызывается return false или произошло исключение, в остальных случаях миграция выполняется успешно.
* Миграции, при установке всех сразу, выполняются от более старых к новым, при откате наоборот - от более новых к старым.
* При установке\откате всех миграций сразу, в случае если одну из миграций не удается установить, выполнение миграций остановится.

**Что делать при ошибке?** 

* Проверьте лог (в админке или консоли), исправьте миграцию и запустите установку заново. 
* Если миграция уже была применена частично, используйте down(), чтобы откатить её, и попробуйте снова.
* Если метод down() пустой - отметьте миграцию как новую и установите снова.