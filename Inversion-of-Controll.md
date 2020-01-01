* Inversion of Controll - абстрактный принцип для написания слабосвязанного кода.
* Dependencty Injection - реализация этого принципа
* Dependency Inversion - описание подхода для инверсии зависимости.
* Ioc - контейнеры - это фреймворки реализующие подход Iversion of Controll      

## Dependency Inversion    
```
public class Foo {
  private Bar itsBar;

  public Foo() {
     itsBar = new Bar();
  }
}
```
Сейчас Foo зависит от Bar. Добавляем интерфейс чтобы Foo не зависил от реализации Bar.
```
public class Foo {
  private IBar itsBar;

  public Foo() {
     itsBar = new Bar();
  }
}
```
## Dependency Injection
Используем этот подходи чтобы вынести код инстантинации в другое место.
```
public class Foo {
  private IServer itsServer;

  public Foo(IServer server) {
     itsServer = server;
  }
}
```

Как внедрять зависимости уже решает сам фреймворк.
Техники для добавления зависимостей:    
* Setter injection
* Constructor injection
* Method injection

