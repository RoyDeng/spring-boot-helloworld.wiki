# Message Queue

Also called message middleware. It refers to the platform-independent data exchange with efficient and reliable message delivery mechanism, and the integration of distributed systems based on data communication. Communication of processes can be extended in a distributed environment by providing a message passing and message queue model.

![Architecture](https://user-images.githubusercontent.com/29953421/230618791-69a8b7c6-825a-4352-bc67-0e8aea77cd9e.png)

# RabbitMQ

## Why We Use It?

* Realize asynchronous communication.
* Realize system decoupling.
* Realize traffic peak clipping.

To sum it up:

* For operations with a large amount of data or time-consuming processing, we can introduce MQ to realize asynchronous communication, reduce the waiting of the client, and improve the response speed.
* For systems that have a large impact on changes, MQ can be introduced to achieve decoupling and reduce direct dependencies between systems.
* For systems with instantaneous traffic peaks, we can introduce MQ to implement traffic peak clipping to protect applications and databases.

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

If all producers send messages and consumers receive messages, they directly create and release TCP long connections, which will definitely cause a lot of performance loss for Broker, because TCP connections are very precious resources, and creation and release also require time consuming. Therefore, the concept of channel is introduced in AMQP, which is a virtual connection. We translate it into channel, or message channel. In this way, we can create and release Channels in the maintained TCP long-term connection, which greatly reduces resource consumption. Another thing to note is that Channel is the most important programming interface in RabbitMQ's native API, which means that we define switches, queues, and binding relationships, send messages and consume messages, and call methods on the interface.

### Queue

Now that we are connected to the broker, we can send and receive messages. In some other message queues, such as ActiveMQ and Kafka, our messages are sent to the queue.

The queue is really used to store messages. It is an independently running process and has its own database (Mnesia).

There are two modes for consumers to obtain messages, one is Push mode, as long as the producer sends it to the server, it will be pushed to the consumer immediately. The other is the Pull mode, where messages are stored on the server, and only when consumers actively obtain them can they get the messages. Does the consumer need to write a while loop to continuously obtain messages from the queue? No, we can implement the consumer's monitoring of the queue based on the event mechanism.

Due to the `FIFO` feature of the queue, the message will be deleted from the database only after the previous message is confirmed to be received by the consumer, and the next message will continue to be delivered.

### Exchange

In RabbitMQ, messages are never sent directly to queues. Because the concept of exchange (Exchange) is introduced in AMQP to realize flexible routing of messages.

A switch is a list of bindings used to find matching bindings.

The queue uses the binding key (Binding Key) to establish a binding relationship with the exchange. The message sent by the producer needs to carry the routing key (Routing Key). When the switch receives the message, it will decide which queues to route the message to according to the binding list it saves.

```
Note: Switches and queues, queues and consumers are all in a many-to-many relationship.
```

### Virtual Host

Each of our systems that need to implement RabbitMQ-based asynchronous communication needs to create switches, queues, and their binding relationships on the server. What if a certain business system does not want to mix a system with others? Purchase another hardware server and install a RabbitMQ service separately? This method is too costly. What about installing multiple RabbitMQ services on the same hardware server? For example, run another 5673 port? It is not necessary, because RabbitMQ provides a virtual host virtual host.

In addition to improving the utilization of hardware resources, virtual host can also realize resource isolation and authority control. Its function is similar to namespace and package in programming language. Different virtual hosts can have Exchange and Queue with the same name, and they are completely transparent.

At this time, we can create different users for different business systems, and then assign virtual host permissions to these users. For example, assign the virtual host permission of the wind control system to the user of the wind control system, and this user can access the switches and queues inside. Assign all virtual host privileges to the super administrator.

## Exchange Types

### Direct Exchange

A queue is bound to a direct-connected switch, and an exact binding key needs to be specified.

When the producer sends a message, it will carry a routing key. Only when the routing key exactly matches one of the binding keys, the message will be routed from the exchange to the queue that satisfies the routing relationship.

![Direct Exchange](https://user-images.githubusercontent.com/29953421/230730041-b5da576f-873c-4cfc-8487-ba50db6703ae.png)


### Topic Exchange

When a queue is bound to an exchange of topic type, wildcards can be used in the binding key.

![Topic Exchange](https://user-images.githubusercontent.com/29953421/230730190-ee94c540-f576-421c-9fcf-ec94725a7bd3.png)


### Fanout Exchange

When an exchange of topic type is bound to a queue, it is not necessary to specify a binding key. Therefore, the producer does not need to carry a routing key when sending a message to a broadcast-type exchange. When a message arrives at an exchange, all queues bound to it will receive a copy of the same message.

![Fanout Exchange](https://user-images.githubusercontent.com/29953421/230730278-7ba659b9-0b20-40c9-8ece-4818514b3029.png)


### Headers Exchange

### Default Exchange

### Dead Letter Exchange