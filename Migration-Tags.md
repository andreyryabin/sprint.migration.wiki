При установке новых миграций можно отмечать их произвольным тегом:

**php bin/migrate up --add-tag=release001**

**php bin/migrate up Version2019020200000 --add-tag=release001**

Это бывает удобно в случае отката релиза, когда требуется вернуть его в начальное состояние, при условии что написан код отката, метод down()  для каждой миграции
Откат миграций по тегу:

**php bin/migrate down --tag=release001**

Тег можно поставить только установленной миграции, он хранится в табличке миграций в базе данных
По тегу можно искать миграции в админке через поле поиска
По тегу можно отфильтровать список миграций в консоли

**php bin/migrate ls --tag=release001**

При откате миграции тег сбрасывается, так как удаляется запись о миграции из базы данных

Маркетплейс 
[http://marketplace.1c-bitrix.ru/solutions/sprint.migration/](http://marketplace.1c-bitrix.ru/solutions/sprint.migration/)

Composer
[https://packagist.org/packages/andreyryabin/sprint.migration](https://packagist.org/packages/andreyryabin/sprint.migration)