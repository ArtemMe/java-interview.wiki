3 вида кеша:   
1. First-level cache - привязан к объекту сессии. Нельзя отключить.
2. Second-level cache - привязан к фабрике сесиий.
3. Query cache - кеш запросов.

1.First-level cache

```
SharedDoc persistedDoc = (SharedDoc) session.load(SharedDoc.class, docId);
System.out.println(persistedDoc.getName());
user1.setDoc(persistedDoc);

persistedDoc = (SharedDoc) session.load(SharedDoc.class, docId);
System.out.println(persistedDoc.getName());
user2.setDoc(persistedDoc);
```

Выполнитсяч один запрос к БД несмотря на два load.

2. Second-level cache
```
Session session = factory.openSession();
SharedDoc doc = (SharedDoc) session.load(SharedDoc.class, 1L);
System.out.println(doc.getName());
session.close();

session = factory.openSession();
doc = (SharedDoc) session.load(SharedDoc.class, 1L);   
System.out.println(doc.getName());       
session.close();    
```

Его нужно включитб в файле     
a) persistence.xml     
б) провайдер кеширование (EHCache, OSCache, SwarmCache, JBoss TreeCache)     
в) Добавить аннотацию:     
```
@Entity
@Table(name = "shared_doc")
@Cache(usage = CacheConcurrencyStrategy.READ_WRITE)
public class SharedDoc{
    @Cache(usage = CacheConcurrencyStrategy.READ_WRITE)
    private Set<User> users;
}
   
```
     
3. Кеш запросов.
```
Query query = session.createQuery("from SharedDoc doc where doc.name = :name");
query.setCacheable(true)

SharedDoc persistedDoc = (SharedDoc) query.setParameter("name", "first").uniqueResult();
System.out.println(persistedDoc.getName());
user1.setDoc(persistedDoc);

persistedDoc = (SharedDoc) query.setParameter("name", "first").uniqueResult();
System.out.println(persistedDoc.getName());
user2.setDoc(persistedDoc);
```
Чтобы включить нужно 
1. ```<property name="hibernate.cache.use_query_cache" value="true"/>```    
2. К запросу прилепить ```uery.setCacheable(true);```



### Стратегиии кеширования
Read-only    
Read-write    
Nonstrict-read-write   
Transactional   