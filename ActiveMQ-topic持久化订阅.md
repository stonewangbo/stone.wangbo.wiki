# ActiveMQ topic持久化订阅


# 使用普通topic方式
这种方式,接收端仍可按照标准topic进行接收，但注意需设置唯一的ClientID，适合接收方只有一个实例接收的情况

例如，发送topic名称为 sampleTopic
按普通topic发送即可:
需注意发送时应制定持久化参数：

MessageProducer.setDeliveryMode(DeliveryMode.PERSISTENT);

接收时需使用Session.createDurableSubscribe进行持久订阅
接收代码如下
```java
 Connection connection = activeMQConnectionFactory.createConnection();
        connection.setClientID("222"); //持久订阅需要设置这个且需要唯一
#####         connection.start();

// 创建session
        Session session = connection.createSession(false,Session.AUTO_ACKNOWLEDGE);

// 创建destination
        Topic topic = session.createTopic("sampleTopic"); //Topic名称

   
        MessageConsumer consumer = session.createDurableSubscriber(topic,"bbb"); //持久订阅
        ActiveMQTextMessage message = null;
        do {
            message = (ActiveMQTextMessage)consumer.receive(500);
            if(message==null)break;
            log.info("receive:{}", message.getText());
        }while (message!=null);
```


# 使用visualTopic方式
接收方使用Queue方式接收，适合接收方多个实例的情况

发送队列名称需使用VirtualTopic.开头 
例如VirtualTopic.sampleTopic
按普通topic发送即可:
需注意发送时应制定持久化参数：
MessageProducer.setDeliveryMode(DeliveryMode.PERSISTENT);

接收方使用Queue方式接受，队列名称规则为：
Consumer.[应用名称].VirtualTopic.sampleTopic

接收代码如下
```java
Connection connection = activeMQConnectionFactory.createConnection();
        connection.start();

        // 创建session
        Session session = connection.createSession(false,Session.AUTO_ACKNOWLEDGE);

        // 创建destination
        Queue queue = session.createQueue("Consumer.[应用名称].VirtualTopic.sampleTopic"); //VirtualTopic名称

        MessageConsumer consumer = session.createConsumer(queue); //持久订阅
        ActiveMQTextMessage message = null;
        do {
            message = (ActiveMQTextMessage)consumer.receive(500);
            if(message==null)break;
            log.info("receive:{}", message.getText());
        }while (message!=null);
```

# 发送消息代码
一次向多个topic发送，topic初始化时，多个topic使用逗号分隔，例如：
Topic topic = session.createTopic("sampleTopic,VirtualTopic.sampleTopic");

发送代码，同时发送两种topic
```java
Connection connection = activeMQConnectionFactory.createConnection();
            connection.start();

            // 创建session
            Session session = connection.createSession(false, Session.AUTO_ACKNOWLEDGE);

            Topic topic = session.createTopic("sampleTopic,VirtualTopic.sampleTopic"); //Topic名称

            MessageProducer prductor = session.createProducer(topic);
            prductor.setDeliveryMode(DeliveryMode.PERSISTENT);

            TextMessage message = session.createTextMessage();
            message.setText("Hello World" + LocalDateTime.now());
            prductor.send(message);
```