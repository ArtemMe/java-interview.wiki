## Просмотр процессов
Команды: ps, top, htop.

```
ps опции | grep параметры
```
* PID – идентификатор процесса. Каждый процесс имеет свой 5 значный код. Эти числа могут закончиться и начать повторяться, но в любое другое время у каждого процесса свой уникальный PID.
* PPID – родительский идентификатор процесса. Идентификатор процесса который запустил этот конкретный процесс.

## Просмотр состояния памяти
[Статья состояние памяти](https://losst.ru/ispolzovanie-operativnoj-pamyati-linux)
```
free // - соклько на диске
cat /proc/meminfo // - это файлик показывающий состояние оперативной памяти
free -h // сколько оперативки
```
## Поиск в логах
Ищет в файлах строчку mydomain.com рекурсивно перебирая файлы.
```
grep -r "mydomain.com" /etc/apache2/ 
grep -w "abc" имя_файла - поиск слов
find путь образец_для_поиска - поиск фалов
```

## curl
```
сurl опции сслыка

//загрузка файла
curl -o readme.txt https://raw.githubusercontent.com/curl/curl/master/README.md
//Передача фала на ftp
curl -T login.txt ftp://speedtest.tele2.net/upload/
//по http
curl -T ~/login.txt http://posttestserver.com/post.php
//отправка данных POST
 curl -d "field1=val&fileld2=val1"http://posttestserver.com/post.php
//сделал вид что отправили форму
curl -F "password=@pass;type=text/plain" http://posttestserver.com/post.php
//передача и анализ заголовков
curl -I https://losst.ru
```