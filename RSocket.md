# Introduction

It is an efficient binary network communication protocol that can be used in many scenarios. RSocket is fully reactive; even its APIs are integrated seamlessly with reactive programming.

## Communication Modes

### FireAndForget

This mode supports sending a request without sending a response message. It can be applied to scenarios, such as event tracking and log reporting. A response in these scenarios is not needed, and it does not matter if several requests are lost.

![FireAndForget](https://user-images.githubusercontent.com/29953421/233847527-d6f87ed3-ed58-40f9-a564-f01b697c9b0a.png)

### RequestResponse

The requestor sends a request, and the responder receives the request and returns a response. HTTP typically uses the `RequestResponse` mode.

![RequestResponse](https://user-images.githubusercontent.com/29953421/233847505-95b75393-c4fb-4cac-a4a4-6a2f3c58409a.png)

### RequestStream

The requester sends a request, and the responder returns N responses. Conventional MQ typically uses the `RequestStream` mode.

![RequestStream](https://user-images.githubusercontent.com/29953421/233847469-17e95536-5583-4cef-91c8-d16689dc2e3e.png)

### RequestChannel

Create a channel context so both parties can send messages. IM is a typical `RequstChannel` scenario.

![RequestChannel](https://user-images.githubusercontent.com/29953421/233847453-9ae67a5f-04dd-494a-b6eb-88bbe7f28e49.png)

## Bi-Directional Communication

The process of the Client in RSocket connecting to the Server is called Setup. After the connection is established, the direction logic of message sending and receiving is specified:

* When the Client sends a request to the Server, the request ID is always an odd number.
* When the Server sends a request to the Client, the request ID is always an even number.

![Bi-Directional Communication](https://user-images.githubusercontent.com/29953421/233793836-18da4942-b3a3-4e7d-84a7-eef2311f89e4.png)

Unlike traditional HTTP requests, RSocket can implement bi-directional communication based on the feature that says parity determines the direction.


## Other Features

* Compact and efficient binary protocol.
* Multiplexing.
* Frame-based backpressure is consistent with Reactive Streams semantics.
* Flexible Switching of the Transport Layer: TCP, UDP, and WebSocket.
* Support for advanced features, such as Cancel, breakpoint resume, and lease.

In summary, RSocket is more efficient and supports more scenarios than HTTP. It eliminates head-of-line blocking. Compared with event-based frameworks, such as SocketIO, RSocket requests have a clear context, are refined, and APIs are easy to use.

![Features](https://user-images.githubusercontent.com/29953421/233793875-c5c61fa9-5cb2-4313-b417-d9b2060e229c.png)

# Internal Implementation

## Frame

Frame is the minimum unit of RSocket message.

* A frame consists of a header of 6 bytes and a body. The 4 bytes in the header represent StreamID, 6 bits represent Frame Type, and 10 bits represent Flags. The structure of the body varies among different frame types. Commonly used frames with Payload contain Metadata and Data.
* If the transport layer does not support frame division (such as TCP), RSocket uses uint24 of 3 bytes to represent the frame length, so the maximum frame size is 16 MB.
* If a frame exceeds 16 MB, RSocket supports frame division and recombination. In other words, a frame is divided into smaller frames, and the receiver recombines them automatically.

![Frame](https://user-images.githubusercontent.com/29953421/233793861-ca87cc1e-b642-4fc0-8a69-e9cc6d1d2e06.png)

## Payload

Developers generally deal with Payload, which is similar to an HTTP message. Payload can be a request or response. It consists of two binary parts:

* Metadata: Similar to HTTP header.
* Data: Similar to HTTP body.

![Payload](https://user-images.githubusercontent.com/29953421/233839789-7168aa7b-f550-40ab-8f37-5aa13480937a.png)

## Architecture

The following figure shows the architecture in implementing the Golang SDK. The architecture in Java is similar:

![Architecture](https://user-images.githubusercontent.com/29953421/233846306-7384553d-4ef2-4b0b-951d-59a5664e9e4d.png)

* The transport layer supports encoding and decoding binary streams into frames.
* RSocket allows you to customize the maximum frame size, which is 16 MB by default. When a frame exceeds 16 MB, it is divided into N small frames and recombined when received. As mentioned when introducing frames, this feature is called Fragmentation.
* DuplexConnection converts frames into Payloads and takes them as Request/Response contexts. It also performs read and write operations.
* RSocket assembles Connection as the RSocket Interface, among which Resumable supports breakpoint resume. Reconnection problems can also be handled. Personally, I think this feature is a bit useless but has some advantages in a weak network environment. However, as the unprocessed frames are cached during this period, a lot of system resources are consumed.
* RSocket uses the Reactor core library to support four communication modes, which are abstracted as advanced APIs.

## Applications

RSocket can be used in many scenarios, such as in traditional RPC. It also can be used in IM. Some of its features can be used in proxy or network penetration.

It can also be used in IoT scenarios. For example, Roy has a smart air conditioner at home. Roy wants to control the air conditioner when he is outside through a mobile phone app. How can he solve this control problem gracefully? The most refined solution is "Roy calls the API of the switch of the air conditioner."

![Applications1](https://user-images.githubusercontent.com/29953421/233840147-f902cdea-e1df-40a7-8b0c-d297d9ae8255.png)

Moreover, the most typical application of RSocket is Broker, which is similar to a soft route solution that simplifies service release and access. It can connect to the Broker to release services. The caller can make the Broker forward data transparently using reverse requests. Traditional service governance methods, such as registry and port management, are abandoned in this process.

![Applications2](https://user-images.githubusercontent.com/29953421/233846287-e56a3d8b-24b8-4989-b2a1-0e8d010db59e.png)

## RSocket Broker

Broker has many advantages. For example, port listening is not required for releasing services, and Sidecar is not required. Service registration becomes easier. Load balancing becomes easier and safer as zk and etcd are not required. It is less likely to be attacked without a listening port, but there are also a lot of disadvantages. It has some performance losses. Broker is a centralized design similar to global NGINX, but the elegant start-stop of Broker is more complex and limited by the bottlenecks of the entire Broker cluster. In a word, nothing is given without a disadvantage in it.

Many FaaS services implemented by AMap use Broker based on the RSocket architecture. This enabled AMap to handle the large network traffic during the 2021 May Day holiday. The peak QPS exceeded 200,000, while its system remained stable with zero faults.

![RSocket Broker1](https://user-images.githubusercontent.com/29953421/233839521-4f913d62-f5ff-4183-a32c-6100dc508ca6.png)

Here, I prepared a Mini Broker to show its mechanism, which demonstrates the scenario where two browsers call each other's services in context. If you are interested, you can refer to the following figure:

![RSocket Broker2](https://user-images.githubusercontent.com/29953421/233839527-e1503f08-58bf-4b3d-a2da-a4ec207b1f26.png)

# Reactive Programming

Reactive programming is very common and has been everywhere for a long time. Even the SUM function in Excel is essentially reactive. Reactive programming is to respond to changing data streams. RSocket is based on reactive programming but has extended it to the network layer.

## What It Looks Like

```go
// Imperative programming
var a := b + c

// Functional programming
(println (+ b c))

// Reactive programming
var a := b + c
a.subscribe(v => println v)
```

In our daily work, various operations and transformations are bound to be introduced:

![Reactive Programming](https://user-images.githubusercontent.com/29953421/233839486-7d387072-ac2d-43b3-9059-3a052478fd27.png)

### Reactive Streams

JDK has launched reactive standard APIs. Apart from the Processor, its core interfaces only contain Publisher, Subscriber, and Subscription.

* `Publisher` is responsible for producing data. The only method in it is subscribe, which starts a new subscription after receiving a Subscriber.
* `Subscriber` is responsible for subscribing to consumption data.
* `Subscription` defines the context of a Subscription, such as canceling or notifying of obtaining the next N data entries.

Spring Reactor is a standard implementation, and its complete execution process is listed below:

![Reactive Streams](https://user-images.githubusercontent.com/29953421/233839382-08f40643-e578-4e45-9be6-a5f9b2f9fe43.png)

* Create a subscriber and start subscribing to Publisher.
* Generate the context subscription.
* When Publisher is ready, call `onSubscribe`.
* Publisher begins to produce data.
* Call back `onNext` for each successfully produced data entry.
* If production fails, call back `onError` and end the current subscription.
* When all the data is produced, call back `onComplete` and end the current subscription.
* You can call subscription during the process to cancel the subscription at any time or send a notification about producing the next N elements by `request(n)`. This process is called `backpressure`.

Since there are inherent advantages, Java is suitable for frameworks, such as RxJava or Reactor, and the code logic is clearly readable.