Tesseract - опенсорсный OCR движок. Используется для распозняния текста.

### Заметки
1. На java либа называется tess4j
```
 <dependency>
        <groupId>net.sourceforge.tess4j</groupId>
         <artifactId>tess4j</artifactId>
         <version>4.2.2</version>
</dependency>
```  
2. Чтобы либа заработала ей нужно предоставить тестовые данные на английском языке + тот язык который нужно распознать. Например:
```
ITesseract instance = new Tesseract();  // JNA Interface Mapping
// ITesseract instance = new Tesseract1(); // JNA Direct Mapping
instance.setDatapath("E:\\tesdata"); // path to tessdata directory
instance.setLanguage("rus");
```
[Тут](https://github.com/tesseract-ocr/tessdata) ссылка на тестовые данные для всех языков.   

3. Перед тем как скармливать картики tesseract ипользуй opencv для первичной обработки изображения.   
4. Путь до testdata указывай без кириллицы иначе кидает ошибку.