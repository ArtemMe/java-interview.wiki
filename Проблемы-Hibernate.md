Конспект стать: https://habr.com/ru/post/416851/     

## Отображение ООП на реляцилнную модель. Если есть наследник то как отображать поля:
Варианты:    
1. Отоброжать все поля в одной таблице.
2. Создать отдельные таблицы под каждую сущнсть, под родителя и наследника.
3. Создать общую таблицу и создать отдельные таблицы под отличные атрибуты.      
``` @Inheritance(strategy = InheritanceType.JOINED) ```

## Отношение композии. 
Для отображения композиции в общую таблицу существуют аннотации **@Embedable** и **@Embeded**. Первая ставится над полем, а вторая над классом. Они взаимозаменяемые.

## Entity manager.
1. Какие поля использовать для переопределения hashcode и equals. 
* Все поля плохая идея т.к можно попасть на lazy поля.  
* id - тоже не очень так как у persisted сущнсоти вместо id генератор. 
* Использовать бизнес ключ - not null поля. 
* Можно вообще не переопределять методы.    
2. Когда работает flush - сохранение в БД. 
* При выполнение query
* При закрытии транзакции.
* Иногда при создании persited сущности когда id можно получить только при insert.
Можно запретить сливать в БД используя стратегию MANUAL
3. Dirty checking. Цель обновить сущности которые долждны сохраниться. Для этого хибер хранит несколько сущностей - старую и новую. Операция дорогая фичи для удишевления:
* em.detach / em.clear
* FlushMode=MANUAL
* @Immutable     
## Генераторы.
* AUTO - на основе диалекта- отстой
* IDENTITY - на основе инкремент колонки
* SEQUENCE
* TABLE - юзает отдельную строчку.

## Set, Bag, List.
* Set - неупорядоченное множество сущностей без изменений
* Bag - неупорядоченное множество
* List - упорядоченное множество
Нюанс использования
```
// используем bag
spaceCraft.getCrew().add( luke ); // весь экипаж не загружается из бд
// используем set
spaceCraft.getCrew().put( luke ); // весь экипаж загружается из бд
// хотя вышеописанный вариант связывания мне не очень нравится. На мой взгляд связь ManyToOne удобнее указывать так:
luke.setCurrentSpaceCraft( spaceCraft );
```

## Дата и время
Если у нас проставлен тип TIMESTAMP WITH TIMEZONE то проблем быть не должно, если же стоит TIMESTAMP (WITHOUT TIMEZONE) то есть вероятность, что дата запишется/прочитается неверная. (за исключением LocalDate и LocalDateTime)

Когда мы сохраняем дату, используется метод со следующей сигнатурой:
```
setTimestamp(int i, Timestamp t, java.util.Calendar cal)
```
Calendar нужен для того, чтобы преобразовать timestamp в строковое представление. т.е он хранит в себе timezone-у. Если Calendar не передается, то используется Calendar по-умолчанию с таймзоной JVM
Как исправить:
* проставить нужну таймзону jvm
* Использовать параметр hibernate — hibernate.jdbc.time_zone
* Использовать тип TIMESTAMP WITH TIMEZONE 

## Bathing
Собирает несолько инсертов в один и исполняет в одной транзакции. Чтобы включить нужно:
* Включить batching и задать максимальное количество statement-ов:
hibernate.jdbc.batch_size (Рекомендуется от 5 до 30)
* Включить сортировку insert-ов и update-ов:
hibernate.order_inserts
hibernate.order_updates
* Если мы используем версионирование, то нам также нужно включить
hibernate.jdbc.batch_versioned_data 

## N+1

```
@Entity
public class Book extends AbstractBook {

    @ManyToMany(fetch = FetchType.EAGER)
    private List<Author> authors = new ArrayList<>();

    @ManyToMany
    private List<Category> categories = new ArrayList<>();

    /*...*/
}
```

Если мы выполним запрос:   

```
List books = getCurrentSession().createQuery("select b from Book b").list(); 
```
То хибер сделает n+1 запрос. Один селект на выборку 
```
select * from book;
select * from author where id = ?
select * from author where id = ?
...
select * from author where id = ?
```
Как исправиьт:
1. FetchMode.SUBSELECT
2. FetchMode.JOIN

По проблеме:      
* https://www.waveaccess.ru/blog/2017/oct/10/hibernategorm-%D1%80%D0%B5%D1%88%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BF%D1%80%D0%BE%D0%B1%D0%BB%D0%B5%D0%BC%D1%8B-nplus1.aspx 
* https://dou.ua/lenta/articles/hibernate-fetch-types/
