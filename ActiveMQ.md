ActiveMQ - опенсорсный брокер для JMS.

### Установка
1. Качать [тут](http://activemq.apache.org/download.html)
2. Распаковать куда душе угодно.
3. Запускать и стопать так:
```
activemq.bat start // на винде
./activemq start // на линуксе

activemq.bat stop // на винде
./activemq stop // на линуксе
``` 
4. Веб консоль по адресу:
```
http://127.0.0.1:8161/admin/
```
логин\пароль admin\admin    

5. Дефолтный порт 61616
```
netstat -an|find "61616"  //винда
netstat -nl|grep 61616  //линукс
```

## Настройка для WildFly 12
Оригинал настройки [тут](https://blog.coffeebeans.at/archives/988)   
Для подключения WildFly к брокеру можно воспользоваться ActiveMQ Resource Adapter.

1. [Качаем](http://wildfly.org/downloads/) WildFly если нет
2. [Качаем](http://activemq.apache.org/download.html) ActiveMQ если нет
3. [Качаем](https://repository.apache.org/content/repositories/releases/org/apache/activemq/activemq-rar/) ActiveMQ Resource Adapter 
4. Файлы из архива с адаптером кладем сюда
```
$WILDFLY/modules/org/apache/activemq/main
```
5. Правим файл `$WILDFLY/modules/org/apache/activemq/main/META-INF/ra.xml` нужно удалить часть помеченную:
```
<!– NOTE disable the following property if you do not wish to deploy an embedded broker –>
```
6. Добаввить файл `$WILDFLY/modules/org/apache/activemq/main/module.xml` этот файл для версии ActiveMQ 5.15.6. Если будет какая то другая веврсия то возможно что придется поменять версии спринга и других библиотек.
```
<module xmlns="urn:jboss:module:1.1" name="org.apache.activemq" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"> 
  <resources>
    <resource-root path="."/>
    <resource-root path="activemq-broker-5.15.6.jar"/>
    <resource-root path="activemq-client-5.15.6.jar"/>
    <resource-root path="activemq-jms-pool-5.15.6.jar"/>
    <resource-root path="activemq-kahadb-store-5.15.6.jar"/>
    <resource-root path="activemq-openwire-legacy-5.15.6.jar"/>
    <resource-root path="activemq-pool-5.15.6.jar"/>
    <resource-root path="activemq-protobuf-1.1.jar"/>
    <resource-root path="activemq-ra-5.15.6.jar"/>
    <resource-root path="activemq-spring-5.15.6.jar"/>
   <!-- <resource-root path="aopalliance-1.0.jar"/>-->
    <resource-root path="commons-pool2-2.4.2.jar"/>
    <resource-root path="commons-logging-1.2.jar"/>
    <resource-root path="hawtbuf-1.11.jar"/>
    <resource-root path="spring-aop-4.3.18.RELEASE.jar"/>
    <resource-root path="spring-beans-4.3.18.RELEASE.jar"/>
    <resource-root path="spring-context-4.3.18.RELEASE.jar"/>
    <resource-root path="spring-core-4.3.18.RELEASE.jar"/>
    <resource-root path="spring-expression-4.3.18.RELEASE.jar"/>
    <resource-root path="xbean-spring-4.2.jar"/>
  </resources>
  <exports>
    <exclude path="org/springframework/**"/>
    <exclude path="org/apache/xbean/**"/>
    <exclude path="org/apache/commons/**"/>
    <exclude path="org/aopalliance/**"/>
    <exclude path="org/fusesource/**"/>
  </exports>
  <dependencies>
    <module name="javax.api"/>
    <module name="org.slf4j"/>
    <module name="javax.resource.api"/>
    <module name="javax.jms.api"/>
    <module name="javax.management.j2ee.api"/>
  </dependencies>
</module>
```
7. Правим файл `$WILDFLY/standalone/configuration/standalone.xml` в теге `<subsystem xmlns="urn:jboss:domain:ejb3:5.0">` добавить:
```
 <mdb>
    <resource-adapter-ref resource-adapter-name="activemq-rar.rar"/>
    <bean-instance-pool-ref pool-name="mdb-strict-max-pool"/>
 </mdb>
```
8. В теге ` <subsystem xmlns="urn:jboss:domain:resource-adapters:5.0">` добавить:
```
            <resource-adapters>
                <resource-adapter id="activemq-rar.rar">
                    <module slot="main" id="org.apache.activemq"/>
                    <transaction-support>NoTransaction</transaction-support>
                    <config-property name="ServerUrl">
                        tcp://localhost:61616
                    </config-property>
                    <connection-definitions>
                        <connection-definition class-name="org.apache.activemq.ra.ActiveMQManagedConnectionFactory" jndi-name="java:/ConnectionFactory" enabled="true" use-java-context="true" pool-name="ConnectionFactory"/>
                    </connection-definitions>
                    <admin-objects>
                        <admin-object class-name="org.apache.activemq.command.ActiveMQQueue" jndi-name="queue/test-queue" use-java-context="true" pool-name="test_queue">
                            <config-property name="PhysicalName">
                                testQueue
                            </config-property>
                        </admin-object>
                    </admin-objects>
                </resource-adapter>
            </resource-adapters>
```
9. В своем проекте в WEB-INF папке нужно аквтивировать `javax.jms.api` :
```
<jboss-deployment-structure xmlns="urn:jboss:deployment-structure:1.1">
    <deployment>
        <dependencies>
            <module name="javax.jms.api" export="true"/>
        </dependencies>
    </deployment>
</jboss-deployment-structure>
```
10. Теперь можно писать такой код:
```
import javax.ejb.ActivationConfigProperty;
import javax.ejb.MessageDriven;
import javax.jms.Message;
import javax.jms.MessageListener;

@MessageDriven(activationConfig = {
    @ActivationConfigProperty(propertyName = "acknowledgeMode", propertyValue = "Auto-acknowledge"),
    @ActivationConfigProperty(propertyName = "destination", propertyValue = "queue/test-queue"),
    @ActivationConfigProperty(propertyName = "destinationType", propertyValue = "javax.jms.Queue"),
})
public class TestMDB implements MessageListener {
    @Override
    public void onMessage(Message msg) {
        // do something
    }
}
```

### Настройки для springframework (jmsTemplate)  
1. В контексте прописываешь объявление вот таких бинов, данные для подключения берешь из пункта 8:
```
 <jdbc:initialize-database data-source="dataSource">
      <jdbc:script location="classpath*:init-db.sql" />
   </jdbc:initialize-database>

   <jee:jndi-lookup id="queueConnectionFactory" jndi-name="java:/ConnectionFactory" expected-type="javax.jms.QueueConnectionFactory" resource-ref="true" />

   <jee:jndi-lookup id="epInSpecQueue" jndi-name="queue/test-queue" expected-type="javax.jms.Queue" resource-ref="true" />

   <bean id="jmsTemplateEpInSpecQueue" class="org.springframework.jms.core.JmsTemplate" >
      <property name="connectionFactory" ref="queueConnectionFactory" />
      <property name="defaultDestination" ref="epInSpecQueue" />
      <property name="sessionTransacted" value="true"/>
   </bean>
```
2. Далее в коде можешь писать что типо такого:
```
@Autowired
private JmsTemplate jmsTemplateEpInSpecQueue;
//...
jmsTemplateEpInSpecQueue.send(session ->
                session.createTextMessage("hello")
);
```