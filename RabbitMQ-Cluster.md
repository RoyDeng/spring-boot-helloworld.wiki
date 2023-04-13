# Message Queue

Also called message middleware. It refers to the platform-independent data exchange with efficient and reliable message delivery mechanism, and the integration of distributed systems based on data communication. Communication of processes can be extended in a distributed environment by providing a message passing and message queue model.

![Architecture](https://user-images.githubusercontent.com/29953421/230618791-69a8b7c6-825a-4352-bc67-0e8aea77cd9e.png)

# RabbitMQ

## Why We Use It?

* Realize asynchronous communication.
* Realize system decoupling.
* Realize traffic peak clipping.

To sum it up:

* For operations with a large amount of data or time-consuming processing, we can introduce message queue to realize asynchronous communication, reduce the waiting of the client, and improve the response speed.
* For systems that have a large impact on changes, message queue can be introduced to achieve decoupling and reduce direct dependencies between systems.
* For systems with instantaneous traffic peaks, we can introduce message queue to implement traffic peak clipping to protect applications and databases.

# RabbitMQ

## Characteristics

* High reliability: RabbitMQ provides a variety of features to allow you to make a trade-off between reliability and performance, including persistence, sending acknowledgments, release confirmations, and high availability.
* Flexible routing: realize flexible routing of messages through switches (Exchange).
* Support for multiple clients: There are client implementations for mainstream development languages ​​(Python, Java, Ruby, PHP, C#, JavaScript, Go, Elixir, Objective-C, Swift, etc.).
* Cluster and scalability: Multiple nodes form a logical server to support load.
* Highly available queue: The data in the queue is replicated through the mirror queue.
* Rights management: Realize rights management through users and virtual machines.
* Plug-in system: supports a variety of rich plug-in extensions, and also supports custom plug-ins. Integration with Spring: Spring encapsulates AMQP.

## Protocol

AMQP: Advanced Message Queuing Protocol, is a protocol that works at the application layer, the latest version is version 1.0.
In addition to RabbitMQ, AMQP implementations include OpenAMQ, Apache Qpid, Redhat Enterprise MRG, AMQP Infrastructure, ØMQ, and Zyre.

In addition to AMQP, RabbitMQ supports multiple protocols, STOMP, MQTT, HTTP and WebSockets.
You can use tools such as WireShark to capture the AMQP protocol of RabbitMQ communication.

## Working Model

![Working Model](https://user-images.githubusercontent.com/29953421/230615492-09a870e9-b5e4-4ff9-b974-ff326cd5e4f4.png)

### Broker

If we want to use RabbitMQ to send and receive messages, we must install a RabbitMQ service, which can be installed on Windows or Linux. The default port is 5672. We call this RabbitMQ server Broker, and the Chinese translation is a proxy/intermediary, because what the message queue server helps us do is store and forward messages.

### Connection

Whether the producer sends a message or the consumer receives a message, a connection must be established with the Broker. This connection is a TCP long connection.

### Channel

If all producers send messages and consumers receive messages, they directly create and release TCP long connections, which will definitely cause a lot of performance loss for Broker, because TCP connections are very precious resources, and creation and release also require time consuming. Therefore, the concept of channel is introduced in AMQP, which is a virtual connection. We translate it into channel, or message channel. In this way, we can create and release Channels in the maintained TCP long-term connection, which greatly reduces resource consumption. Another thing to note is that Channel is the most important programming interface in RabbitMQ's native API, which means that we define exchanges, queues, and binding relationships, send messages and consume messages, and call methods on the interface.

### Queue

Now that we are connected to the broker, we can send and receive messages. In some other message queues, such as ActiveMQ and Kafka, our messages are sent to the queue.

The queue is really used to store messages. It is an independently running process and has its own database (Mnesia).

There are two modes for consumers to obtain messages, one is Push mode, as long as the producer sends it to the server, it will be pushed to the consumer immediately. The other is the Pull mode, where messages are stored on the server, and only when consumers actively obtain them can they get the messages. Does the consumer need to write a while loop to continuously obtain messages from the queue? No, we can implement the consumer's monitoring of the queue based on the event mechanism.

Due to the `FIFO` feature of the queue, the message will be deleted from the database only after the previous message is confirmed to be received by the consumer, and the next message will continue to be delivered.

### Exchange

In RabbitMQ, messages are never sent directly to queues. Because the concept of exchange (Exchange) is introduced in AMQP to realize flexible routing of messages.

A exchange is a list of bindings used to find matching bindings.

The queue uses the binding key (Binding Key) to establish a binding relationship with the exchange. The message sent by the producer needs to carry the routing key (Routing Key). When the exchange receives the message, it will decide which queues to route the message to according to the binding list it saves.

```
Note: exchanges and queues, queues and consumers are all in a many-to-many relationship.
```

### Virtual Host

Each of our systems that need to implement RabbitMQ-based asynchronous communication needs to create exchanges, queues, and their binding relationships on the server. What if a certain business system does not want to mix a system with others? Purchase another hardware server and install a RabbitMQ service separately? This method is too costly. What about installing multiple RabbitMQ services on the same hardware server? For example, run another 5673 port? It is not necessary, because RabbitMQ provides a virtual host virtual host.

In addition to improving the utilization of hardware resources, virtual host can also realize resource isolation and authority control. Its function is similar to namespace and package in programming language. Different virtual hosts can have Exchange and Queue with the same name, and they are completely transparent.

At this time, we can create different users for different business systems, and then assign virtual host permissions to these users. For example, assign the virtual host permission of the wind control system to the user of the wind control system, and this user can access the exchanges and queues inside. Assign all virtual host privileges to the super administrator.

## Exchange Types

### Direct Exchange

A queue is bound to a direct-connected exchanges, and an exact binding key needs to be specified.

When the producer sends a message, it will carry a routing key. Only when the routing key exactly matches one of the binding keys, the message will be routed from the exchange to the queue that satisfies the routing relationship.

![Direct Exchange](https://user-images.githubusercontent.com/29953421/230730041-b5da576f-873c-4cfc-8487-ba50db6703ae.png)

For example, if an iPhone 14 is added to the product inventory, and the consumer of the iPhone 12 promotion activity specifies the routing key as iphone14, only this promotion activity will receive the message, and other promotion activities will not care about and will not consume the news of this routing key.

### Topic Exchange

When a queue is bound to an exchange of topic type, wildcards can be used in the binding key.

![Topic Exchange](https://user-images.githubusercontent.com/29953421/230730190-ee94c540-f576-421c-9fcf-ec94725a7bd3.png)

The iPhone promotion can receive messages with the subject of iPhone, such as iPhone 13, iPhone 14, etc.

### Fanout Exchange

When an exchange of topic type is bound to a queue, it is not necessary to specify a binding key. Therefore, the producer does not need to carry a routing key when sending a message to a broadcast-type exchange. When a message arrives at an exchange, all queues bound to it will receive a copy of the same message.

![Fanout Exchange](https://user-images.githubusercontent.com/29953421/230730278-7ba659b9-0b20-40c9-8ece-4818514b3029.png)

### Headers Exchange

It is similar to a topic exchange, but unlike a topic exchange whose routing is based on a routing key, a head exchange's routing value is based on the message's header data. A topic exchange has routing keys that are only strings, while a header exchange can be integers and hashes.

The matching rules (x-match) are divided into `all` and `any`. all means that all key-value pairs must match, and any means that only one key-value pair must match. Its default matching rule (x-match) is any.

For the header RabbitMQ exchange type, `amq.headers` is the default topic exchange that AMQP brokers must supply.

![Headers Exchange](https://user-images.githubusercontent.com/29953421/230734085-9bc12f68-9882-49c9-acc8-0fbd02631fe9.png)

It is commonly used for multicast routing. For example, news updates involving categories or tags.

### Default Exchange

The default exchange is a pre-declared direct exchange with no name, usually referred by an empty string. When you use default exchange, your message is delivered to the queue with a name equal to the routing key of the message. Every queue is automatically bound to the default exchange with a routing key which is the same as the queue name.

![Default Exchange](https://user-images.githubusercontent.com/29953421/231224335-37a5ada3-cd0e-4ff0-aa28-60fd0129ceae.png)

For example, put the sent email into the message queue, and then the mail service gets the mail in the queue and sends it to the recipient.

### Dead Letter Exchange

Messages can become Dead Letters in some cases.

A dead letter exchange can be specified when the queue is created. The queue bound to the dead letter exchange is called a dead letter queue. dead letter exchange is actually an ordinary exchange, and dead letter queue is also an ordinary queue.

![Dead Letter Exchange](https://user-images.githubusercontent.com/29953421/231221425-20befaec-2ab8-4ce7-b029-007d502f29ee.png)

#### How Does a Message Become Dead Letter?

* The message is rejected by the consumer and is not set to return to the queue: (NACK || Reject) && requeue == false.
* Message is expired.
* The queue reaches the maximum length, exceeding Max length (number of messages) or Max length bytes (number of bytes), and the first queued message will be sent to dead letter exchange.

#### How to Use the Dead Letter Queue?

1. Declare the original exchange (ORI_USE_EXCHANGE), the original queue (ORI_USE_QUEUE), and bind each other. The message in the queue expires in 10 seconds, because there is no consumer, it will become a dead letter. Specifies the dead letter exchange (DEAD_LETTER_EXCHANGE) of the original queue.

```java
@Bean("oriUseExchange")
public DirectExchange exchange() {
    return new DirectExchange("ORI_USE_EXCHANGE", true, false, new HashMap<>());
}
​
@Bean("oriUseQueue") public Queue queue() {
    Map<String, Object> map = new HashMap<String, Object>();
    // Dead letter after 10 seconds.
    map.put("x-message-ttl", 10000);
    // After the message in the queue becomes a dead letter, it enters the dead letter exchange.
    map.put("x-dead-letter-exchange", "DEAD_LETTER_EXCHANGE");
    return new Queue("ORI_USE_QUEUE", true, false, false, map);
}
​
@Bean
public Binding binding(@Qualifier("oriUseQueue") Queue queue,@Qualifier("oriUseExchange") DirectExchange exchange) {
    return BindingBuilder.bind(queue).to(exchange).with("gupao.ori.use");
}
```

2. Declare dead letter exchange (DEAD_LETTER_EXCHANGE), dead letter queue (DEAD_LETTER_QUEUE), bind each other.

```java
@Bean("deatLetterExchange")
public TopicExchange deadLetterExchange() {
    return new TopicExchange("DEAD_LETTER_EXCHANGE", true, false, new HashMap<>());
}
@Bean("deatLetterQueue")
public Queue deadLetterQueue() {
    return new Queue("DEAD_LETTER_QUEUE", true, false, false, new HashMap<>());
}
@Bean
public Binding bindingDead(@Qualifier("deatLetterQueue") Queue queue,@Qualifier("deatLetterExchange") TopicExchange exchange) {
    // Unconditional routing.
    return BindingBuilder.bind(queue).to(exchange).with("#");
}
```

3. The final consumer monitors the dead letter queue.
4. The producer sends a message.



## More

### TTL (Time To Live)

There are two settings:

1. Set the message expiration time through the queue properties. All messages in the queue will expire when they are not consumed for a period of time.
2. Set the expiration time of a single message Specify the message attribute when sending the message.

If both Message TTL and Queue TTL are specified, the smaller time takes effect.

### Delay Queue

In our actual business, we have some scenarios that need to delay sending messages, for example:

1. There is a smart water heater at home, which needs to be turned on after 30 minutes.
2. Unpaid orders will be closed after 15 minutes.

RabbitMQ does not support delay queues. In general, there are three implementations:

1. Store it in the database first, and scan it with a scheduled task.
2. Use RabbitMQ's `Dead Letter Queue` to implement.
3. Use the `rabbitmq-delayed-message-exchange` plugin.

### Flow Control

When RabbitMQ produces MQ messages much faster than it consumes messages, it will generate a large amount of message accumulation, occupy system resources, and cause machine performance to decline. We want to control the number of messages received by the server, what should we do?

Queues have two properties that control their length:

* x-max-length: The maximum number of messages stored in the queue. If this number is exceeded, the message at the head of the queue will be discarded.
* x-max-length-bytes: The maximum message capacity (in bytes) stored in the queue. If this capacity is exceeded, the message at the head of the queue will be discarded.

```
It should be noted that setting the queue length is only meaningful in the case of message accumulation, and will delete the messages that entered the queue first, and cannot truly implement server-side current limiting.
```

#### Memory Control

RabbitMQ will detect the physical memory value of the machine at startup. By default, when MQ occupies more than 40% of the memory, MQ will actively throw a memory warning and block all connections (Connections). You can adjust the memory threshold by modifying the rabbitmq.config file, the default value is 0.4, as follows:

```
[{rabbit, [{vm_memory_high_watermark, 0.4}]}].
```

It can also be set dynamically with commands. If it is set to 0, all messages cannot be published.

```
rabbitmqctl set_vm_memory_high_watermark 0.3
```

#### Disk Control

Another way is to control the publishing of messages through disk. When the disk space is lower than the specified value (50MB by default), flow control measures will be triggered.

```
# To specify 30% of the disk or 2GB
disk_free_limit.relative = 3.0
disk_free_limit.absolute = 2GB
```

#### Client Control

By default, if not configured, RabbitMQ will send queued messages to consumers as quickly as possible. Because consumers will cache messages locally, if there are too many messages, it may cause OOM or affect the normal operation of other processes.

When consumers have limited ability to process messages, for example, the number of consumers is too small, or the processing time of a single message is too long, if we want to stop pushing messages before a certain number of messages are consumed, we must use Traffic restriction measures on the consumer side.

The value of prefetch count can be set based on Consumer or channel, which means the maximum number of unacked messages on the Consumer side. When messages exceeding this value are not confirmed, RabbitMQ will stop delivering new messages to the consumer.

```java
// If more than 2 messages have not sent ACK, the current consumer will no longer accept queue messages
channel.basicQos(2);
channel.basicConsume(QUEUE_NAME, false, consumer);
```

SimpleMessageListenerContainer

```java
container.setPrefetchCount(2);
```

Spring Boot configuration:

```
spring.rabbitmq.listener.simple.prefetch=2
```

## Reliable Delivery of Messages

![Send and receive messages in RabbitMQ](https://user-images.githubusercontent.com/29953421/231473451-547926cd-6069-44d8-ae0b-a4edfcb90a96.png)

1. Messages are sent from Producers to broker: After the producer sends the message to the Broker, how can he know whether his message has been successfully received by the Broker?
2. Messages are routed from exchange to queue: Exchange is a list of bindings, what happens if a message cannot be routed to the correct queue? How should it be handled?
3. Messages are stored in queue: The queue is an independently running service with its own database (Mnesia), which is actually used to store messages. If there is no consumer to consume, the message must always be stored in the queue. If there is a problem with the queue, the message will definitely be lost. How to ensure that messages are stored stably in the queue?
4. Consumers subscribe to queue and consume messages: What is the characteristic of the queue? FIFO. The messages in the queue are delivered one by one, that is to say, only after the last message is received by the consumer, can this message be deleted from the database and continue to deliver the next message. So the question is, how does the broker know that the consumer has received the message?

### Messages Sent to RabbitMQ Server

When the producer sends a message to the broker, it may fail to send the message due to network or broker problems, and the producer cannot be sure whether the broker has received it correctly.

Two server confirmation mechanisms are provided in RabbitMQ, that is, when the producer sends a message to the RabbitMQ server, the server will return a response in some way. As long as the producer receives this response, it will know that the message has been sent successfully. up.

#### Transaction

We set the channel to transaction mode through a `channel.txSelect()` method, and then we can publish messages to RabbitMQ. If the `channel.txCommit()` method is called successfully, it means that the transaction commits successfully, and the message must have reached RabbitMQ middle.

If an exception is thrown due to RabbitMQ abnormal crash or other reasons before the transaction is committed, we can capture it at this time, and then implement the transaction rollback by executing the `channel.txRollback()` method.

![Transaction](https://user-images.githubusercontent.com/29953421/231472202-5434252d-1e89-4d34-9904-cfbe516888ef.png)

In the transaction mode, only after receiving the `Commit-OK` command from the server can the commit be successful. Therefore, the problem of producer and server confirmation can be solved. But the transaction mode has a disadvantage, it is blocking, a message has not been sent, and the next message cannot be sent, it will drain the performance of the RabbitMQ server. Therefore, it is not recommended to use it in a production environment.

In SpringBoot:

```java
rabbitTemplate.setChannelTransacted(true);
```

#### Confirm

##### Common

On the producer side, set the channel to Confirm mode by calling the `channel.confirmSelect()`, and then send the message. Once the message is delivered to all matching queues, RabbitMQ will send a confirmation (Basic.Ack) to the producer, that is, call `channel.waitForConfirms()` to return true, so that the producer knows that the message has been received by the server.

This method of sending 1 confirmation and 1 message is not very efficient.

##### Batch

After enabling the confirm mode, send a batch of messages first. As long as the `channel.waitForConfirmsOrDie()` does not throw an exception, it means that the message has been received by the server.

The batch method is more efficient than the single method, but there are two problems. The first is the determination of the batch quantity. For different businesses, how many messages are sent for confirmation? The number is too small, and the efficiency cannot be improved. If the number is large, it will bring another problem. For example, we only confirm once after sending 1000 messages. If the first 999 messages are received by the server, and if the 1000th message is rejected, then all previous messages must be resend.

##### Asynchronous

Need to add a ConfirmListener, and use a SortedSet to maintain unconfirmed messages.
The Confirm mode is enabled on the Channel, because the RabbitTemplate encapsulates the Channel, which is called ConfirmCallback.

```java
rabbitTemplate.setConfirmCallback((correlationData, ack, cause) -> {
    if (!ack) {
        System.out.println("Failed to send message: " + cause);
        throw new RuntimeException("Send exception: " + cause);
    }
});
```

### Messages are Routed from Exchange to Queue

Under what circumstances would a message not be routed to the correct queue? Maybe because the routing key was wrong, or the queue didn't exist.

We have two ways to deal with messages that cannot be routed, one is to let the server resend to the producer, and the other is to let the exchange route to another backup exchange.

* The way of posting messages: use mandatory parameters and ReturnListener.

```java
rabbitTemplate.setMandatory(true);
rabbitTemplate.setReturnsCallback(returned -> {
    System.out.println("replyCode: " + returned.getReplyCode());
    System.out.println("replyText: " + returned.getReplyText());
    System.out.println("exchange: " + returned.getExchange());
    System.out.println("routingKey: " + returned.getRoutingKey());
});
```

* The way messages are routed to the backup exchange: When creating the exchange, specify the backup exchange from the properties.

```java
Map<String,Object> arguments = new HashMap<String,Object>();
// Backup exchange for the specified exchange.
arguments.put("alternate-exchange","ALTERNATE_EXCHANGE");
channel.exchangeDeclare("TEST_EXCHANGE","topic", false, false, false, arguments);
```

```
Queues can specify dead-letter exchange; exchanges can specify backup exchange.
```

### Messages are Stored in Queue

Queues persist in the database as long as there are no consumers.

If RabbitMQ's service or hardware fails, such as system downtime, restart, shutdown, etc., it may cause the loss of messages in memory, so we need to save the message itself and metadata (queues, exchanges, bindings) to disk.

How to solve:

#### Queue Persistence

```java
@Bean("Queue")
public Queue Queue() {
    // QueueName, Durable, Exclusive, AutoDelete, Properties
    return new Queue("TEST_QUEUE", true, false, false, new HashMap<>());
}
```

#### Exchange Persistence

```java
@Bean("Exchange")
public DirectExchange exchange() {
    // ExchangeName, Durable, Exclusive, AutoDelete, Properties
    return new DirectExchange("TEST_EXCHANGE", true, false, new HashMap<>());
}
```

#### Message Persistence

```java
MessageProperties messageProperties = new MessageProperties();
messageProperties.setDeliveryMode(MessageDeliveryMode.PERSISTENT);
Message message = new Message("persistent_message".getBytes(), messageProperties);
rabbitTemplate.send("TEST_EXCHANGE", "gupao.test", message);
```

#### Cluster

If there is only one RabbitMQ node, even if the exchange, queue, and messages are persisted, if the service crashes or the hardware fails, the RabbitMQ service will be unavailable. Therefore, in order to improve the availability of MQ services and ensure the transmission of messages, we need There are multiple RabbitMQ nodes.

### Consumers Subscribe to Queue and Consume Messages

If the consumer does not have time to process the message after receiving the message, an exception occurs, or an exception occurs during the processing, which will cause 4 to fail. The server should know the consumer's reception of the message in some way, and decide whether to re-deliver the message to other consumers.

RabbitMQ provides a message acknowledgment mechanism for consumers (message acknowledgment), consumers can automatically or manually send ACK to the server.

If the ACK message is not received, after the consumer disconnects, RabbitMQ will send this message to other consumers. If there are no other consumers, the consumer will re-consume the message after restarting and execute the business logic repeatedly.

When consumers subscribe to the queue, they can specify the autoAck parameter. When autoAck is equal to false, RabbitMQ will wait for the consumer to explicitly reply to the confirmation signal before removing the message from the queue.

How to set manual ACK?

SimpleRabbitListenerContainer or SimpleRabbitListenerContainerFactory

```java
factory.setAcknowledgeMode(AcknowledgeMode.MANUAL);
```

application.properties

```
spring.rabbitmq.listener.direct.acknowledge-mode=manual
spring.rabbitmq.listener.simple.acknowledge-mode=manual
```

Note the difference between these three values:

* NONE: Automatic ACK
* MANUAL: Manual ACK
* AUTO: If the method does not throw an exception, send an ack.

When an `AmqpRejectAndDontRequeueException` is thrown, the message will be rejected,
And do not re-enter the team. When an `ImmediateAcknowledgeAmqpException` is thrown, the consumer will send an ACK. Other exceptions, the message will be rejected, and `requeue = true` will re-enqueue.

In Spring Boot, How do consumers call ACK, or how to get Channel parameters?

```java
public class SecondConsumer {
    @RabbitHandler
    public void process(String msgContent,Channel channel, Message message) throws IOException {
        System.out.println("Second Queue received msg : " + msgContent );
        channel.basicAck(message.getMessageProperties().getDeliveryTag(), false);
    }
}
```

If the message cannot be processed or the consumption fails, there are also two rejection methods, Basic.Reject() rejects a single message, and Basic.Nack() rejects in batches. If the requeue parameter is set to true, this message can be re-stored in the queue to be sent to the next consumer (of course, when there is only one consumer, this method may cause infinite loop repeated consumption. Can be delivered to new queue, or just print the exception log).

If the message cannot be processed or the consumption fails, there are also two rejection methods, Basic.Reject() rejects a single message, and Basic.Nack() rejects in batches. If the requeue parameter is set to true, this message can be re-stored in the queue to be sent to the next consumer (of course, when there is only one consumer, this method may cause infinite loop repeated consumption. Can be delivered to new queue, or just print the exception log).

Thinking: Will the producer know that the server has received ACK or NACK? Even if the consumer does not receive the message, or there is an exception during consumption, the producer is completely unaware.

For example, when we send out a courier, how do we know whether the recipient has received it? Because of the logistics tracking and receipt feedback, the sender can know.

In the era when there were no telephones, how did we know whether the recipient had received the letter when we sent a letter? Only when we received a reply did we know that the letter we sent had been received.

So, these are two ways for the producer to finally determine whether the consumer has successfully consumed:

1. After receiving the message, the consumer calls the producer's API after processing it (thinking: does it destroy decoupling?)
2. After receiving the message, the consumer sends a response message to the producer after processing.

#### Consumer Callback

1. Call the producer API For example: after the bill of lading system sends a broken screensaver message to other systems, other systems must call the API provided by the bill of lading system to modify the status of the data in the bill of lading system after processing the message. As long as the API is not called and the data status is not modified, the bill of lading system will consider that the downstream system has not received this message.

2. Send response messages to the producer.

![Send response messages to the producer](https://user-images.githubusercontent.com/29953421/231765570-40054ac3-5a4c-45c7-ac3c-05c8d10b07cb.png)

#### Compensation Mechanism

What if the producer's API is not called and no response message from the consumer is received?

Don't worry, it may be that the consumer processing time is too long or the network timed out.

A timeout period should be agreed between the producer and the consumer, such as 5 minutes. For messages that do not receive a response beyond this time, a timing retransmission mechanism can be set, but the sending interval and the number of times of control must be sent, such as every 2 minutes 1 time, and resend up to 3 times, otherwise it will cause message accumulation.

Resending can be achieved through message storage and scheduled tasks. Do we send exactly the same message?

The system running on the ATM machine is called C terminal (ATMC), and the front-end system is called P terminal (ATMC). It receives ATMC messages and forwards them to the card system or core system.

1. If the customer deposits, but does not receive a response from the core system, and does not know whether the account has been successfully booked, the deposit confirmation message will be sent at most once, because the money has already been swallowed, so it must be successful;

2. If the customer withdraws money and ATMC does not get a response, it will send up to 5 deposit reversal messages. Because there is no money spit, it is guaranteed to fail.

#### Message Idempotency

If the consumer receives the producer's message successfully every time, but there is a problem when responding or calling the API, will there be repeated processing of the message? For example: deposit 100 yuan, ATM resends 5 times, the core system A total of 6 transactions were processed, and the balance increased by 600 yuan.

Therefore, in order to avoid repeated processing of the same message, certain measures must be taken. The RabbitMQ server does not have this kind of control (the same batch of messages has an incremental DeliveryTag), it does not know whether you are going to send a message twice, and it can only be controlled on the consumer side.

How to avoid repeated consumption of messages?

Duplicate messages can occur for following reasons:

* The problem of the producer is that link 1 repeatedly sends messages. For example, when the confirm mode is turned on but no confirmation is received, the consumer repeatedly delivers.
* There was a problem in link 4, because the consumer did not send ACK or other reasons, the message was delivered repeatedly.
* Producer code or network problem. For messages that are sent repeatedly, a unique business ID can be generated for each message, and repeated control can be done through logs or message storage.

#### Eventually Consistent

If the consumer is indeed down, or there is a bug in the code that makes it impossible to consume normally, and after we try to resend it many times, the message is not processed in the end, what should we do?

For example, in the deposit scenario, the customer’s money has been swallowed, but the balance has not increased. At this time, the bank has a long loan, how should it be handled? If the customer did not take the initiative to notify the bank, how did this problem be discovered? How did the bank finally handle this account? Do things evenly?

In the financial system, there will be two-party reconciliation or multi-party reconciliation operations, usually after the end of one day's business and before the next day's business. We will agree on a standard, such as reconciliation between the ATM and the core system, which must be based on the core system. ATMC obtains the core reconciliation file, then parses it, registers it as data, and then compares it with the flow recorded by itself to find out whether the core has an ATM, or whether the ATM has a core, or has data on both sides but the amount is inconsistent.

After reconciliation, we will rebalance the accounts manually. For example, if the withdrawal is recorded but the money is not dispensed, a correction will be made. If the banknotes are swallowed and not kept in the account, the money must be returned to the customer or an account will be made up.

#### Order of Messages

The sequence of messages means that the order in which consumers consume messages is consistent with the order in which producers produce messages.

For example: merchant information is synchronized to other systems, there are three business operations:

1. Add a store.
2. Bind products.
3. Activate a store.

In this case, the order of message consumption cannot be reversed (the product cannot be bound and activated when the store does not exist).

Another example:

1. Publish a post.
2. Post a reply.
3. Delete a post.

The order cannot be reversed.

In RabbitMQ, when a queue has multiple consumers, the order cannot be guaranteed because different consumers consume messages at different speeds. Only when there is only one consumer in a queue can sequential consumption be guaranteed (different business messages are sent to different dedicated queues).

![Order of Messages](https://user-images.githubusercontent.com/29953421/230775299-91b69cd9-e84a-4fdb-a03f-b0d7fab16588.png)

## Cluster and High Availability

### Why We Use It

Clusters are mainly used to achieve high availability and load balance.

* High availability: If some MQ servers in the cluster are unavailable, the client can also connect to other MQ servers.
* Load balance: In a high-concurrency scenario, a single MQ server can handle limited messages, which can be distributed to multiple MQ servers.

RabbitMQ has two cluster modes:

* Common Cluster
* Mirrored Queues

### How It Supports Cluster

When an application is used as a cluster, it needs to face the problems of data synchronization and communication. Because Erlang is inherently distributed, RabbitMQ naturally supports clusters and does not need to import ZK or databases to achieve data synchronization.

RabbitMQ authenticates through `/var/lib/rabbitmq/.erlang.cookie`, which needs to be consistent on all nodes.

### Node Type

There are two types of nodes in the cluster:

* Disk node: Put metadata (including queue name attribute, exchange type name attribute, binding, virtual host) on disk.
* Memory Node: Put metadata in memory.

```
The memory node will store the address of the disk node on the disk (otherwise there will be no way to synchronize data after restarting). If it is a persistent message, it will be stored in memory and disk at the same time.
```

At least one disk node in the cluster is required to persist metadata. Otherwise, when all memory nodes crash, metadata cannot be synchronized. If no type is specified, it defaults to a disk node.

We generally connect applications to memory nodes (reading and writing are fast), and disk nodes are used for backup.

The cluster communicates in pairs through port 25672, and the port of the firewall needs to be opened.

It should be noted that the RabbitMQ cluster cannot be built on the WAN unless plug-ins such as federation or shovel are used (it is not necessary to do the cluster in the same computer room).

Cluster configuration steps:

1. Configure hosts.
2. Synchronize erlang.cookie.
3. Join cluster.

### Normal Cluster

In normal cluster, different nodes only synchronize metadata with each other.

![Exchange and queue distribution in a cluster](https://user-images.githubusercontent.com/29953421/231491226-8716d65c-8461-4e07-a57c-4f6df571d2cb.png)

Why not just copy the content (message) of the queue on all nodes?

Mainly due to the consideration of the network overhead of storing and synchronizing data, if all nodes store the same data, the purpose of linearly increasing performance and storage capacity (heap machine) cannot be achieved.

If the producer is connected to node 3, and the message needs to be routed to queue 1 through exchange A, the final message will still be forwarded to node 1 for storage, because the content of queue 1 is only on node 1.

Similarly, if the consumer connection is node 2, to pull a message from queue 1, the message will be forwarded from node 1 to node 2. The other nodes act as a route, similar to pointers.

Normal cluster mode cannot guarantee high availability of queues because queue contents are not replicated. If the node fails, the relevant queue will be unavailable, so we need other cluster modes.

### Mirrored Queues

In the mirror queue, the message content will be synchronized between the mirror nodes, and the availability is higher. However, there are also certain side effects, the system performance will be reduced, and the cost of synchronization is relatively high when there are too many nodes.

![Chain Replication](https://user-images.githubusercontent.com/29953421/230896927-8e75ef41-4cdb-4026-bb26-b71de088246f.png)

There are also some pain points regarding this replication algorithm which centre on how it handles mirrors that leave the ring either because of a server restart, a node failure or a network partition.

When a mirror has been out of communication with its peers beyond a certain time limit, it is removed from the ring and the queue continues to be available. The problems occur upon the mirror rejoining the ring again. First the mirror discards all its data and then, optionally, a process called synchronisation begins. 

Synchronisation is where the master replicates its current messages to a mirror. This is a stop the world process where the queue becomes frozen until synchronisation is complete. This becomes a problem if the queue is very big as the period of unavailability can be long.

![Stop the world synchronisation.](https://user-images.githubusercontent.com/29953421/230896992-008d6ef9-f740-491a-ba52-dabdb3ee3e73.png)

Another option is to not synchronise a rejoining mirror with the master. In this case we end up with lower redundancy but avoid potentially painful synchronisation. Of course, if the queue is empty or has few messages then synchronisation doesn’t pose a big problem.

Another important topic is how it handles network partitions. When a partition occurs that splits a cluster into two halves, we’ll end up with one or more mirrors that lose communications with the master. As an administrator we can choose availability or consistency at this point. The cluster_partition_handling configuration determines how RabbitMQ handles the partition.

If we don’t want to lose messages, then we’ll configure the cluster to use pause-minority mode. This basically stops all brokers on the minority side of a partition. On the majority side (if there is one) the queue continues to operate, just with reduced redundancy. Once the partition is resolved, the cluster returns to normality. This strategy chooses consistency (albeit with less redundancy) over availability.

![Pause minority mode causes unavailability for clients connected to minority side.](https://user-images.githubusercontent.com/29953421/230897195-8e24fe85-6bea-4bba-b75d-bdaf52a846b5.png)

If we want continued availability on both sides of the partition then we can choose ignore or auto-heal mode. This will allow a mirror to be promoted to master, meaning we have a master on both sides. This allows the queue to continue to receive and deliver messages no matter which side of the partition a client is connected to. Unfortunately, on resolving the partition one side of the partition is chosen as the victim and restarted, losing any messages in the queue on that side. This is not an ideal option, but in some scenarios it can still better suit your needs than becoming unavailable.

![Auto-heal provides continued availability at the cost of potential data loss.](https://user-images.githubusercontent.com/29953421/230897200-6c4c6671-c399-49f7-9632-498c64e25a6b.png)

We needed a better replication algorithm and that is how quorum queues were born.

### Quorum Queues

[Quorum queues](https://www.rabbitmq.com/quorum-queues.html) do not use chained replication but are based on the well established and mathematically proven Raft protocol. `Raft` is a consensus algorithm for replicating a log of operations across a cluster of nodes. It requires a quorum (a majority) of participating nodes to be available and to agree on each new operation appended to the distributed log. This is where quorum queues get their name. 

What operations does a queue have? We have enqueue operations and consumer acknowledgement operations. Just like with mirrored queues, all clients interact with a leader, whose job it is to then replicate the enqueues and acks to its followers.

![A quorum queue with one leader and two followers.](https://user-images.githubusercontent.com/29953421/230899665-9342dcd9-90ae-4f98-8529-88a165e3989c.png)

The algorithm is more efficient and can achieve higher throughput than mirrored queues. It does have higher end-to-end latencies and those latencies closely correspond to the throughput/latency of your disks. Quorum queues only confirm messages once written to disk on a majority and so disk performance plays a large role in quorum queue performance.

#### No Difficult Decisions

There is no stop the world synchronisation, no throwing away data on rejoining, no difficult decisions to make about automatic vs manual synchronisation at all. There is no availability vs consistency choice to make; a quorum queue will only confirm a message once it has been replicated to a majority of nodes. If a majority is down then you lose availability.

#### Network Partitions

When it comes to network partitions quorum queues are much simpler. Firstly they use a separate and much faster failure detector that can detect partitions rapidly and trigger fast leader elections meaning that availability is either not impacted or is quickly restored. The cluster_partition_handling configuration does not apply to quorum queues though the pause_minority mode can still affect a quorum queue as when a minority side is paused, any quorum queue leaders hosted on that node will become unavailable. However due to the speed of the failure detector, in the event of a partition, a leader election should have selected a new leader well before this pause is triggered.

Quorum queues are for those scenarios where data safety trumps all. Just remember though that data safety starts with applications doing the right thing, using publisher confirms and consumer acks correctly. Quorum queues do have some limitations and gotchas and we’ll be taking a look at those later in the series.

#### How to Use It

Declare a queue by setting the `x-queue-type` argument to quorum. This will declare a quorum queue with up to five replicas, which is the default. For example, a cluster of three nodes will have three replicas, one on each node. If you had a cluster of seven nodes, five out of the seven nodes would each host one replica while two particular nodes would not have any replicas.

After declaring a quorum queue, you can bind it to any exchange just as with other queue types.

### High Availability

After the cluster is built successfully, if there are multiple memory nodes, which memory node should the producer and consumer connect to? If we choose the server to use according to a certain strategy in our code, then every place must be modified. There will be a lot of repetitions in the client code, and it will be more troublesome to modify.

Therefore, a load balance component (such as HAProxy, LVS, Nginx) is required, and the load component is used for routing. At this time, you only need to connect to the IP address of the load component.

![Connect to brokers with a load balancer](https://user-images.githubusercontent.com/29953421/230930718-7cb68462-3eb5-46b7-bcce-2544135e0b56.png)

However, what if the components of this load also hang up? The client cannot connect to any server. Therefore, the load software itself also needs to be a cluster. Here comes a new question, if there are two loaded software, which one should the client connect to?

![Connect to brokers with load balancers](https://user-images.githubusercontent.com/29953421/230931807-187a28a7-b9d3-46d0-9cb5-7596ff69bfa5.png)

Loading on top of load is not a good idea. At this time, we have to change our thinking.

We should need such a component:

1. It has a routing (load) function, which can monitor the status of nodes in the cluster (such as monitoring HAProxy). If a node is abnormal or fails, it will be removed.

2. In order to improve availability, it can also deploy multiple services, but there is only one automatically elected MASTER server (called the master router), which is realized by broadcasting heartbeat messages.

3. The MASTER server provides a virtual IP to the outside world and provides various network functions. That is, whoever grabs the virtual internet protocol address will provide network services to the outside world. The application only needs to connect to this IP.

This protocol is called VRRP (Virtual Router Redundancy Protocol), and this component is `Keepalived`, which has the functions of Load Balance and High Availability.

### Build RabbitMQ High Availability Cluster Based on HAProxy + KeepAlived

![Load-balanced RabbitMQ Cluster Architecture](https://user-images.githubusercontent.com/29953421/230944623-af7e193a-c31d-434f-86d7-c3bb0629b4ce.png)

1. We have planned two memory nodes and one disk node. All nodes synchronize data through mirrored queues. Memory nodes are used for application access, and disk nodes are used to persist data.

2. In order to realize the load on the two memory nodes, we installed two HAProxy, listening to two ports of 5672 and 15672.

3. Install two Keepaliveds, one master and one backup. Two Keepalives preempt a virtual internet protocol address. Whoever preempts this virtual internet protocol address, the application will connect to whom to execute the load on message queue.

In this case, our Keepalived hangs a node, which has no effect, because backup will become master and preempt virtual internet protocol address. If HAProxy hangs up a node, there is no impact, and our virtual internet protocol address will automatically route the available HAProxy service. If RabbitMQ hangs a node, it has no effect, because HAProxy will automatically load to the available node.

## Summary

### Resource Management

Is it created by the consumer or by the producer?

Different projects send and receive messages to each other, how many virtual hosts and exchanges should be created?

Exchanges and queues are actually created by operation and maintenance administrators as resources.

### Configuration Files and Naming Conventions

1. The naming of metadata is concentrated in the properties file. If there are multiple systems, multiple profiles can be configured.

2. Name reflects the type of metadata.


* Virtual Machine Name

    ```
    []_VHOST
    ```
* Exchange Name

    ```
    []_EXCHANGE
    ```

* Queue name

    ```
    []_QUEUE
    ```

3. Naming reflects the source and destination of data.

For example, the exchange from the sales system to the product system.

```
SALE_TO_PRODUCT_EXCHANGE
```

### Encapsulation

Template can be further encapsulated in the project to simplify the sending of messages.

For example, if the switch and the routing key are fixed, only one parameter is needed after encapsulation, that is, the message content.

In addition, if you want to migrate different message queues smoothly, you can also do another layer of simple encapsulation.

### Message storage and Timed Tasks

Storing the messages that need to be sent in the database can realize the traceability and repeat control of the messages, which needs to be realized with timing tasks.

1. Register the message to be sent in the message table.
2. The scheduled task scans once a minute or half a minute, sends unsent messages to the MQ server, and modifies the status to sent.
3. If the message needs to be resent, just change the status of the specified message to unsent.

### Operation and Maintenance Monitoring

Although RabbitMQ provides a simple management interface, if there are some customized monitoring requirements for system performance, high availability and other parameters, we need to implement monitoring in other ways.

Main concerns:

* Disk.
* Memory.
* Number of connections.

[[RabbitMQ monitoring and integration with Zabbix](https://www.zabbix.com/integrations/rabbitmq)](https://www.zabbix.com/integrations/rabbitmq#rabbitmq_agent)

![Zabbix](https://user-images.githubusercontent.com/29953421/231116652-270b364d-bea6-42c2-b3d0-0c8be0ccae72.png)

### Log Trace

RabbitMQ can use the [Firehose](https://www.rabbitmq.com/firehose.html) function to record the inflow and outflow of messages for debugging and troubleshooting.

It is implemented by creating a TOPIC type exchange (amq.rabbitmq.trace), and sending the message sent by the producer to the Broker or the message sent by the Broker to the consumer to the default exchange.

In addition, RabbitMQ also provides a GUI version of Firehose, which is the Tracing plug-in.

After the Tracing plug-in is enabled, there will be an additional Tracing tab on the right side of the management interface, and corresponding policies can be added. RabbitMQ also provides other plugins to enhance functionality.

### How to Reduce the Number of Connections

In the case of sending large batches of messages, creating and releasing connections still has a lot of overhead. We can agree with the receiver on the format of batch messages, such as supporting the format of JSON arrays. By merging message content, the connection between producers/consumers and Broker can be reduced.

For example, after the event, if you want to offline all products, import the template through Excel, usually tens of thousands to hundreds of thousands of unbound data, and the efficiency of merging and sending is higher.

It is recommended that a single message should not exceed 4MB (4096KB), and the number of messages sent at one time should be reasonably controlled.

### Polling Distribution

In RabbitMQ, messages are sent by round-robin distribution by default. Specifically, it is to sequentially send messages to each consumer bound to the same queue. On average, each consumer gets the same number of messages.

### Fair Distribution

Sometimes the polling distribution strategy is not suitable for the actual business, which may cause some consumers to be very busy, but others are very idle.

For example, in the following example, the number of dots in the message indicates the number of seconds of Sleep, and the more dots, the heavier the work.

The odd messages sent by producer 1 are very heavy, and the even messages are easy, causing consumer 2 to be busy and consumer 3 to be easy.

![Fair Distribution 1](https://user-images.githubusercontent.com/29953421/231505302-d8e6ca3a-5582-4e4f-bad1-e53bdaa50a94.png)

To avoid this extreme situation, we can set the prefetch value to 1. In this case, it is equivalent to telling RabbitMQ not to distribute new messages to him before the worker consumes a message, so that subsequent messages will be distributed to other idle workers.

![Fair Distribution 2](https://user-images.githubusercontent.com/29953421/231505684-facba668-950a-4aa4-8295-1c66d9ec28c7.png)

It can be seen that the consumers in window 2 and window 3 are assigned to tasks that take a long time.

```
This operation is easy to make the RabbitMQ queue full, and a suitable monitoring mechanism is required to monitor the number of messages.
```