
Оптимизация LIMIT со смещением
Вывод N-ой страницы
```
SELECT * FROM movies
ORDER BY title LIMIT 100 OFFSET 2000;

Вывод следующей страницы

SELECT * FROM movies
WHERE title > 'Angry Video Game Nerd: The Movie'
ORDER BY title LIMIT 100;

```

## Организация данныч
* OLTP (online transaction processing)
большинство приложений такие, мелки транзакции их много меняет маленькую часть данных   

    Относительно стабильный размер базы данных;      
    Сильно нормализованные модели данных;     
    При возникновении ошибки транзакция должна целиком откатиться и вернуть систему к состоянию, которое было до начала транзакции;     
    Данные активно изменяются;    
    Обработка данных в реальном времени.    
 
* OLAP (online analitic processing)
исторические данные. Задача получить агрегированную информацию

Особенности:     
    Записи только добавляются в базу данных;      
    Версионирование всех изменяемых данных;      
    Важно сохранить не только "что изменялось", но и "почему изменялось".     

Проблемы:    
    Постоянно увеличивающийся размер базы данных;     
    Поддержка эволюции схемы данных;     
    Согласованность с актуальными данными.      


## Секционирование(partiotioning)    
Разделение одной таблиц по частям. Например одна часть будет содержать данные за одну неделю, другая часть за следудующую, третья за месяц. Эти части можно удалять, хранить на разных дисках итп.     

## Оптимизация на уровне приложения
Уменьшение времени блокировок:   
* Уменьшение времени блокировок за счет избавления от крупных запросов вида «обновить всё».
* Разбиение запроса на более мелкие;
* Модификация схемы данных для избавления от крупных запросов;
* Оптимистичные блокировки.


Разбиение запроса на более мелкие    

До:
```
DELETE FROM work_logs
WHERE created_at > NOW() - interval '90 days';
```
После (выполнять в цикле):
```
BEGIN;
DELETE FROM work_logs
WHERE id IN (
  SELECT id
  DELETE FROM work_logs
  WHERE created_at > NOW() - interval '90 days'
  LIMIT 10000
);
COMMIT;
```
Смысл в том что если мы удаляем все сразу то сервер погружается раздумья и пытается выполнить эту работу в течении 30 мин. А если мы разбиваем на несколько более мелких запросов то это размазывается во времени и не блочит работу сервера.


## Группировка UPDATE

Решение «в лоб»:
```
UPDATE items SET res_id = 73534, level = 1, meta = 1001
WHERE res_id = 40477;
UPDATE items SET res_id = 73534, level = 1, meta = 1201
WHERE res_id = 40478;
…
UPDATE items SET res_id = 73534, level = 80, meta = 7641
WHERE res_id = 70477;
```

Если апдейты однотипные то делать их по одиночке накладно, лучше сделать временну таблицу и из нее проапдейтить нужную:

```
CREATE TEMPORARY TABLE tmp_items (
  res_id INT,
  level  SMALLINT,
  meta   BYTEA
);
INSERT INTO items VALUES
  (1, 1001, 40477),
  (1, 1201, 40478),
  …
  (80, 7641, 70477);
UPDATE items i
SET
  res_id = 73534,
  level = t.level,
  meta = t.meta
FROM tmp_items t
WHERE i.res_id = t.res_id;
```

Массовая вставка данных:    

```
String sql = "INSERT INTO foo (name, description) VALUES (?, ?)";
try (PreparedStatement ps = db.prepareStatement(sql,
        Statement.NO_GENERATED_KEYS)) {
    for (int i = 0; i < 100; ++i) {
        ps.setString(1, "name-" + i);
        ps.setString(2, "description-" + i);
        ps.addBatch();
    }
    ps.executeBatch();
}
```

## Блокировки
* Пессимистичная блокировка (FOR UPDATE - блочит запись - читать можно, изменять нельзя, COMMIT сбразывает все блокировки)
```
BEGIN;
SELECT * FROM player WHERE id = 42 FOR UPDATE;
...
UPDATE player SET money = 100500 WHERE id = 42;
COMMIT;
```
* Оптимистичная блокировка (вводится версионирование ver. Запоминаем с какой версией взяли запись, делаем полезную работу и при апдейте смотрим на версию если она не поменялась то все хорошо, если поменялось то повторяем все заново. Поменять запись если она не поменялась другим)

```
BEGIN;
SELECT * FROM player WHERE id = 42;
COMMIT;
...
BEGIN;
UPDATE player SET money = 100500, ver = 13
WHERE id = 42 AND ver = 12;
COMMIT;
```

## CREATE INDEX
Блокирующее создание индекса:
```
CREATE INDEX sales_quantity_index
  ON sales_table (quantity);
```
Неблокирующее создание индекса:
```
CREATE INDEX CONCURRENTLY sales_quantity_index
  ON sales_table (quantity);
```

 
