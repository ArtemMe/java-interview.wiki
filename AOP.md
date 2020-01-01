# Аспектно-ориентированное программирование
Был метод такой - чистая бизнес логика:
```
public BookDTO getBook(Integer bookId) {
  BookDTO book = bookDAO.readBook(bookId);
  return book;
}
```
Добавим логирование, обработку ошибок, проверка прав, кеширование запросов:
```
public BookDTO getBook(Integer bookId) throws ServiceException, AuthException {
  if (!SecurityContext.getUser().hasRight("GetBook"))
    throw new AuthException("Permission Denied");

  LOG.debug("Call method getBook with id " + bookId);
  BookDTO book = null;
  String cacheKey = "getBook:" + bookId;

  try {
    if (cache.contains(cacheKey)) {
      book = (BookDTO) cache.get(cacheKey);
    } else {
      book = bookDAO.readBook(bookId);
      cache.put(cacheKey, book);
    }
  } catch(SQLException e) {
    throw new ServiceException(e);
  }

  LOG.debug("Book info is: " + book.toString());
  return book;
}
```
Эту служебную, сквозную функциональность можно вынести в отдельный модуль. Примеры сквозной функциональности:   
* логирование
* обработка транзакций
* обработка ошибок
* авторизация и проверка прав
* кэширование
* элементы контрактного программирования.

Пример аспекта:
```
@Aspect // сам аспект
public class WebServiceLogger {
  private final static Logger LOG =
    Logger.getLogger(WebServiceLogger.class);

  @Pointcut("execution(* example.WebService.*(..))") // срез привязанный к классу
  public void webServiceMethod() { }

  @Pointcut("@annotation(example.Loggable)") / срез привзя
  public void loggableMethod() { }

  @Around("webServiceMethod() && loggableMethod()")// определяется совет - сквозная функциональность. И к каким срезам ее применять
  public Object logWebServiceCall(ProceedingJoinPoint thisJoinPoint) {
    String methodName = thisJoinPoint.getSignature().getName();
    Object[] methodArgs = thisJoinPoint.getArgs();

    LOG.debug("Call method " + methodName + " with args " + methodArgs);

    Object result = thisJoinPoint.proceed();

    LOG.debug("Method " + methodName + " returns " + result);
  
    return result;
  }
}
```

В картинках:
![](https://habrastorage.org/webt/wh/bo/5d/whbo5d_vyupqimqrjalrvsx0y50.png)