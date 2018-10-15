# Как установить датасорсы для postgres на wildFly

```  
jboss-cli.bat --connect controller=localhost   
```    
```
module add --name=org.postgres --resources="E:\postgresql-42.2.5.jar" --dependencies=javax.api,javax.transaction.api    
```    
```   
/subsystem=datasources/jdbc-driver=postgres:add(driver-name="postgres",driver-module-name="org.postgres",driver-class-name=org.postgresql.Driver)    
```
```   
data-source add --jndi-name=java:/PostGreDS --name=PostgrePool --connection-url= --driver-name=postgres --user-name=postgres --password=PostgPasS#55     
```