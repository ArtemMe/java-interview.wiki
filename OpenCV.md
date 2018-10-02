OpenCv - библиотека для компьюторного виденья. Есть интерфейсы для с++ java python.

### Заметки:
1. Ни в коем случае не используй формат jpg для работы. Лучше используй png.    
2. Как подготовить картинку к [обработке](https://stackoverflow.com/questions/9480013/image-processing-to-improve-tesseract-ocr-accuracy):
     * Установить dpi 300 (min)   
     * Установить размер текста 12pt
     * Попытаться убрать искажения текста
     * Убрать шумы
  В простейшем случае шумы можно убрать как то так(для отсканированных бухгалтерских документов подойдет):
```
Imgproc.cvtColor(img, img, Imgproc.COLOR_BGR2GRAY);
// Операция threshold выбирает пиксели больше определннго значения (есть специальные функции для вычисления порогового значения).
// Пиксель может иместь значение в диапазоне от 0(black) до 255(white)
Imgproc.threshold(img,img,127,255,Imgproc.THRESH_BINARY | Imgproc.THRESH_OTSU);
```
3. [Откуда скачать](https://sourceforge.net/projects/opencvlibrary/files/opencv-win/3.4.3/) . Далее запускаешь exe файл, он распаковывает нужные файлы, в том числе opencv\build\java\opencv-343.jar его и используй.
4. Чтобы седелать буквы толще/тоньше используй [функции](https://docs.opencv.org/2.4/doc/tutorials/imgproc/erosion_dilatation/erosion_dilatation.html): Erodу и Dilate.

### Пример
Смотри модуль "object-detection" - делал распознование таблиц в документе.

### Полезные ссылки:    
[Офф сайт](https://opencv.org/)    
[Как найти таблицу](https://medium.com/coinmonks/a-box-detection-algorithm-for-any-image-containing-boxes-756c15d7ed26)     
[Как найти таблицу другой подход](http://answers.opencv.org/question/63847/how-to-extract-tables-from-an-image/)    
[Откуда скачать](https://sourceforge.net/projects/opencvlibrary/files/opencv-win/3.4.3/)    
