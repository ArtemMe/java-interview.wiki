**SessionFactory vs EntiryManager**

https://stackoverflow.com/questions/5640778/hibernate-sessionfactory-vs-entitymanagerfactory

Prefer EntityManagerFactory and EntityManager. They are defined by the JPA standard.

SessionFactory and Session are hibernate-specific. The EntityManager invokes the hibernate session under the hood. And if you need some specific features that are not available in the EntityManager, you can obtain the session by calling: