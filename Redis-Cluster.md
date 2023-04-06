# Introduction

![Redis Cluster Architecture](https://user-images.githubusercontent.com/29953421/229580018-b8341c2e-4e31-4aa7-98dc-4da18b301742.png)

## Goals

* Distributed.
* High performance and linear expansion, can be expanded horizontally to `1000` nodes online.
* There are no proxies, asynchronous replication is used (`Gossip Protocol`), and no merge operations are performed on values.
* The system tries to save all write operations made by clients connected to the majority of nodes. However, it is recognized that a small number of writes will still be lost.
* Most of the master nodes are reachable, and for each unreachable master node has at least one of its slave nodes reachable, the Redis cluster can still perform partition (`Hash Slot`) operations.

## Command Set

Redis Cluster implements all commands for processing single key values ​​that appear in non-distributed Redis versions (stand-alone or active/standby).

Complex operations that use multiple keys, such as unions and intersections in sets, are not implemented.

Redis Cluster does not support multiple databases like the stand-alone version of Redis. The cluster only has database 0, and it does not support the SELECT command.

## Protocol

In Redis Cluster, nodes are responsible for storing data and recording the state of the cluster (including the mapping of key-value pairs to the correct node). Cluster nodes can also automatically discover other nodes, detect nodes that are not working properly, and select a master node from slave nodes when needed.

In order to perform these tasks, all cluster nodes communicate through a TCP connection and a binary protocol (cluster connection, cluster bus). In this way, each node is connected to each other node on the cluster through a cluster connection (cluster bus). After connecting, all nodes use a gossip protocol to propagate cluster information, which can: discover new nodes, send ping packets (used to ensure that all nodes are working normally), and send cluster messages when certain conditions occur. Cluster connections are also used to publish or subscribe to messages in the cluster.

![Model](https://user-images.githubusercontent.com/29953421/230291094-36c674a5-53f7-4b76-8f44-c83fde775e92.png)

Since cluster nodes cannot proxy requests, clients may be redirected to other nodes using redirection errors -MOVED and -ASK. In theory, the client is free to send requests to all nodes in the cluster and be redirected when needed, so the client does not need to save the state of the cluster. However, clients that are able to cache mappings between keys and nodes can improve processing request performance.

## How to Store Key

The Redis Cluster solution uses hash slots (Hash Slot) to handle the mapping relationship between data and instances. In the Redis Cluster solution, a slice cluster has a total of 16384 hash slots. These hash slots are similar to data partitions, and each key-value pair is mapped to a hash slot according to its key.

The specific mapping process is divided into two steps: first, calculate a 16-bit value according to the CRC16 algorithm according to the key of the key-value pair; The number represents a correspondingly numbered hash slot.

So, how are these hash slots mapped to specific Redis instances?

When we deploy the Redis Cluster solution, we can use the cluster create command to create a cluster. At this time, Redis will automatically distribute these slots evenly on the cluster instances. For example, if there are N instances in the cluster, then the number of slots on each instance is 16384/N. Of course, we can also use the cluster meet command to manually establish a connection between instances to form a cluster, and then use the cluster addslots command to specify the number of hash slots on each instance.

![Map Distribution](https://user-images.githubusercontent.com/29953421/230287413-65386b10-36b4-4701-98c0-9a5da094e07e.png)

There are 3 instances in the slice cluster in the figure, and assuming that there are 5 hash slots, we can first manually allocate hash slots through the following command: instance 1 saves hash slot 0 and 1, instance 2 saves hash slot 2 and 3, instance 3 holds hash slot 4.

```bash
redis-cli -h 172.16.19.3 –p 6379 cluster addslots 0,1
redis-cli -h 172.16.19.4 –p 6379 cluster addslots 2,3
redis-cli -h 172.16.19.5 –p 6379 cluster addslots 4
```

During the running of the cluster, after calculating the CRC16 value of key1 and key2, the total number of hash slots 5 is taken modulo, and then can be mapped to the corresponding instance 1 and instance 3 according to the respective modulus results. In addition, when manually assigning hash slots, all 16384 slots need to be allocated, otherwise the Redis cluster cannot work normally.

How does the client access it?

As we said above, Redis Cluster handles errors by redirecting them. The so-called "redirection" means that when the client sends a data read and write operation to an instance, there is no corresponding data on this instance, and the client needs to send an operation command to a new instance. Then how does the client know the access address of the new instance during redirection? When the client sends an operation request for a key-value pair to an instance, if there is no hash slot for the key-value pair mapping on the instance, then the instance will respond to the MOVED command to the client with the result. It contains the access address of the new instance.

```bash
GET hello:key
(error) MOVED 13320 172.16.19.5:6379
```

Among them, the MOVED command indicates that the hash slot 13320 where the key-value pair requested by the client is located is actually on the instance 172.16.19.5. Through the returned MOVED command, it is equivalent to telling the client the information of the new instance where the hash slot is located. In this way, the client can directly connect to 172.16.19.5 and send operation requests.

If the number you are accessing is being migrated at this time, an error will be reported ASK:

```bash
GET hello:key
(error) ASK 13320 172.16.19.5:6379
```

The ASK command in this result indicates that the hash slot 13320 where the key-value pair requested by the client is located is on the instance 172.16.19.5, but this hash slot is being migrated. At this point, the client needs to send an ASKING command to the instance 172.16.19.5 first. The meaning of this command is to let this instance allow the execution of the command sent by the client next. Then, the client sends a GET command to this instance to read data.

## The use of Hash Tag

When Redis Cluster calculates the hash slot, it will calculate a special case at the same time, which is the hash tag. What is the role of this? is to ensure that both keys are in the same hash slot. So how to ensure this thing? First look at a piece of C source code:

```c
unsigned int HASH_SLOT(char *key, int keylen) {
    int s, e; /* start-end indexes of { and } */

    /* Search the first occurrence of '{'. */
    for (s = 0; s < keylen; s++)
        if (key[s] == '{') break;

    /* No '{' ? Hash the whole key. This is the base case. */
    if (s == keylen) return crc16(key,keylen) & 16383;

    /* '{' found? Check if we have the corresponding '}'. */
    for (e = s+1; e < keylen; e++)
        if (key[e] == '}') break;

    /* No '}' or nothing between {} ? Hash the whole key. */
    if (e == keylen || e == s+1) return crc16(key,keylen) & 16383;

    /* If we are here there is both a { and a } on its right. Hash
     * what is in the middle between { and }. */
    return crc16(key+s+1,e-s-1) & 16383;
}
```

The general effect is as follows: basically, if a key contains a pattern like "{...}", only the string between { and } will be used for hashing to obtain the hash slot. However, since multiple { or } may appear, the calculation algorithm is as follows:

* If the key contains a { character.
* Then there will be a } to the right of {.
* There will be one or more characters between { and }, the first } must appear after the first {.


Only the content between the first { and the first } on its right will be used to calculate the hash value, if the middle content is empty, then the entire key will be calculated, see the following example:


* For example, the two keys {user1000}.following and {user1000}.followers will be hashed into the same hash slot, because only the substring user1000 will be used to calculate the hash value.
* For the key foo{}{bar}, the entire key is used to calculate the hash value because there is no character between the first occurrence of { and the first occurrence of } to its right.
* For the key foo{{bar}}zap, the substring {bar will be hashed because it is the substring between the first occurrence of { and the first occurrence of } to its right.
* For the key foo{bar}{zap}, the substring bar is used to calculate the hash value, because the algorithm matches characters between {}.

According to this algorithm, if a key starts with {}, then it will be used to calculate the hash value as the whole key.

So if you want to map all the relevant keys of a user to the same hash slot, then you can do it according to the hash tag.
