# 

It is an efficient binary network communication protocol that can be used in many scenarios. RSocket is fully reactive; even its APIs are integrated seamlessly with reactive programming.

## Communication Modes

### FireAndForget

This mode supports sending a request without sending a response message. It can be applied to scenarios, such as event tracking and log reporting. A response in these scenarios is not needed, and it does not matter if several requests are lost.


### RequestResponse

The requestor sends a request, and the responder receives the request and returns a response. HTTP typically uses the RequestResponse mode.



### RequestStream

The requester sends a request, and the responder returns N responses. Conventional MQ typically uses the RequestStream mode.


### RequestChannel

Create a channel context so both parties can send messages. IM is a typical RequstChannel scenario.



## Bi-Directional Communication

The process of the Client in RSocket connecting to the Server is called Setup. After the connection is established, the direction logic of message sending and receiving is specified:

* When the Client sends a request to the Server, the request ID is always an odd number.
* When the Server sends a request to the Client, the request ID is always an even number.



Unlike traditional HTTP requests, RSocket can implement bi-directional communication based on the feature that says parity determines the direction.


## Other Features

* Compact and efficient binary protocol.
* Multiplexing.
* Frame-based backpressure is consistent with Reactive Streams semantics.
* Flexible Switching of the Transport Layer: TCP, UDP, and WebSocket.
* Support for advanced features, such as Cancel, breakpoint resume, and lease.

In summary, RSocket is more efficient and supports more scenarios than HTTP. It eliminates head-of-line blocking. Compared with event-based frameworks, such as SocketIO, RSocket requests have a clear context, are refined, and APIs are easy to use.

# Internal Implementation

## Frame

Frame is the minimum unit of RSocket message.

* A frame consists of a header of 6 bytes and a body. The 4 bytes in the header represent StreamID, 6 bits represent Frame Type, and 10 bits represent Flags. The structure of the body varies among different frame types. Commonly used frames with Payload contain Metadata and Data.
* If the transport layer does not support frame division (such as TCP), RSocket uses uint24 of 3 bytes to represent the frame length, so the maximum frame size is 16 MB.
* If a frame exceeds 16 MB, RSocket supports frame division and recombination. In other words, a frame is divided into smaller frames, and the receiver recombines them automatically.

## Payload

Developers generally deal with Payload, which is similar to an HTTP message. Payload can be a request or response. It consists of two binary parts:

* Metadata: Similar to HTTP header.
* Data: Similar to HTTP body.



## Architecture

