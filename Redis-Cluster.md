# Redis

Redis is an open-source high-performance key-value pair _memory database_ developed in C language. It can be used as a database, cache, message middleware and other scenarios. It is a NoSQL database.

## Characteristics

* Excellent performance, the data is stored in the memory, the reading and writing speed is very fast, and it can support concurrent 10W QPS.
* Single-threaded but process, thread-safe, using IO multiplexing.
* Can be used as a distributed lock.
* Support data persistence to disk.
* It can be used as message middleware and supports message publishing and subscription.

## Data Types

* String: Common caches, storage login sessions, etc.

  ```
  hello world
  ```

* Bitmap: It is used to implement check-in and Bloom filters.

  ```
  011011010110111101101101
  ```

* Bitfield

  ```
  {23334}{6634728}{916}
  ```

* Hash: Store objects, modify object properties individually.

  ```
  {a: "hello", b: "world"}
  ```

* List: An ordered list can implement a simple message queue and a blocking queue.

  ```
  [A>B>C>C]
  ```

* Set: Distributed deduplication.

  ```
  [A<B<C]
  ```

* Sorted set: An ordered collection, associated with a score of double type, sorted according to the score, can realize the leaderboard and delay queue.

  ```
  {A:1, B: 2, C: 3}
  ```

* Geospatial: Save the geographic location, calculate the location distance, and realize the function of who is nearby.

  ```
  {A: (50.1, 0, 5)}
  ```

* Hyperlog: It is used to achieve imprecise deduplication statistics, such as page visits and user visits.

  ```
  01101101 01101111 01101101
  ```

* Stream: Consumers can be grouped. A message can only be consumed by one consumer in the same group, but it can be consumed repeatedly by multiple consumers in different groups, thereby achieving a durable publish & subscribe function.

  ```
  {id1=time1.seq((a: "foo", a: "bar"))}
  ```

# Data Access Patterns

## Cache-Aside

![Cache-Aside](https://user-images.githubusercontent.com/29953421/233951265-adbc1e5b-ccde-428c-81b5-9203154631cf.png)

* The application connects to the cache and database at the same time.
* When querying, the cache is queried first, and the database is queried if the cache misses, and the database is updated at the same time.
* When updating, update the database first, and delete the cache cache.
* It is the most commonly used mode.
* There will be data inconsistencies.
* Applicable to scenarios with more reads and fewer writes.
* There are two ways to load the cache, load after reading, or load at startup.

## Read-Through Cache

![Read-Through Cache](https://user-images.githubusercontent.com/29953421/233951369-fcdbc23c-e379-48d4-a28f-2861641cb4ca.png)

* The application only connects to the cache, and the cache connects to the database, which is equivalent to encapsulating the database in the cache provider.
* If the cache misses during the query, the cache provider will query the database, set it to the cache and then return.
* When updating, the cache provider updates the cache and the database at the same time, and there is a transaction guarantee here.
* This mode is time-consuming, but guarantees data consistency.
* It is an uncommon mode.

## Write-Through Cache

![Write-Through Cache](https://user-images.githubusercontent.com/29953421/233952398-91217a3e-a23b-4240-947a-bb89ccff805e.png)

* The application only updates the cache, not the database directly.
* Trigger asynchronous writing to the database at a certain time.
* It is similar to the MySQL InnoDB buffer pool.
* There is a possibility of losing data when the power is turned off and hung up before writing to the database.
* It magnifies data inconsistencies, but it's fast.
* It is suitable for scenarios with high concurrent writes but low requirements for data consistency and loss is allowed.

# Problems

## Cache Avalanche

The hotspot data on the e-commerce homepage will be cached, the scheduled tasks will be refreshed, and all keys will expire at the same time. Hotspot keys fail in a large area, and a large number of requests hit the database at once, causing the database to hang up.

* Add a random value to the expiration time to prevent them from failing centrally.
* Set the hotspot key to never expire, and update the cache when there is an update.
* If Redis is deployed in a cluster, hotspot keys can be distributed in different Redis libraries.

## Cache Penetration

The data that does not exist in the cache or the database is used by the attacker. For example, if the id is -1, it will be bypassed when the attack is launched, and the database will be continuously queried.

Check the legality of the parameters.
Using [Bloom filter](https://github.com/RoyDeng/spring-boot-helloworld/wiki/Bloom-Filter), there will be some misjudgment.
When the database query is null, the agreed data can be cached, such as "please try again later", and the cache time should be set to a short time, such as 30 seconds, to prevent normal use of the data under this id.
Limiting.

## Hotspot Invalid

At the moment when a hot key becomes invalid, encountering high concurrency, a large number of requests cannot be found in the cache, and the data will be checked directly.

* Set the hotspot key to never expire.
* Use distributed mutual exclusion locks to ensure that only one request can find the database when the cache fails.

## Data Consistency

It refers to the problem of data consistency between the database and the cache. According to the three data access patterns, data consistency and efficiency are two extremes, and only an intermediate balance point can be taken.

In the above scenario, the final version of the data in the cache is v1, while the final version of the database is v2, which may cause major problems for the application.

![Data Consistency Problem1](https://user-images.githubusercontent.com/29953421/234294106-439cd305-9c5f-44b5-84d2-0b09b403d385.png)

Even if you use lock to do the updating, there are still corner cases that can cause inconsistency.

![Data Consistency Problem2](https://user-images.githubusercontent.com/29953421/234294174-1f3c2d5d-1662-432f-9e8c-35e042d2ac9c.png)

Generally, the cache-aside pattern is adopted, and the database is updated first, and then the cache is deleted.

![Remove Cache Retry Mechanism](https://user-images.githubusercontent.com/29953421/234256410-648104fd-baad-493e-b43f-7ae5a24ee599.png)

But at this time, there will still be a small number of requests to read old data because the cache is not deleted in time, but generally the cache can be deleted smoothly, which is already the method that has the least impact on the business. At this time, if the short-term data is allowed to be inconsistent and will not affect the business, as long as the next update can be successful and the final consistency can be guaranteed, then no further processing is required.

If you want to be more perfect, you can catch the exception that occurs when deleting the cache, add retries, and perform asynchronous compensation retries for time-sensitive ones, that is, put them in the message queue for monitoring, but this is relatively intrusive to the business. You can also retry by listening to the MySQL bin-log.

### Read bin-log Asynchronously Delete
* Update the database.
* The database will record the operation information in the bin-log log.
* Use canal to subscribe bin-log log to get target data and key.
* The cache deletion system obtains canal data, parses the target key, and tries to delete the cache.
* If the deletion fails, send the message to the message queue.
* The cache deletion system obtains data from the message queue again and performs the deletion operation again.

## Update the Same Key in High Concurrency

* Use [distributed lock](#distributed-lock) to ensure thread safety.
* If you also want to update the database, which involves double writing, there will be data consistency problems. You can refer to the above method of deleting keys.
* If the key cannot be deleted, compare the update time of the data when updating the cache.

# Distributed Lock

Our microservice act as a middleware to fetch the data from multiple third party service and convert that data to our own json contract and pass it to our mobile apps.

So to avoid repeating network calls and reduce the latency we decided to cache master data that does not change too often with fixed TTL. Here is how our caching flow were before caching.

![Distributed Lock](https://user-images.githubusercontent.com/29953421/234179939-177c0ede-227e-4606-98cf-b5679ebfdd6b.png)

There was one problem with this approach. As our service has multiple nodes running in the cloud and our service scale horizontally. When multiple user requests trying to access the same data at the same time then each service node will try to reload the cache if cache is not present in the Redis. With this problem we were sending huge traffic to upstream server resulting in `429 'Too many requests'`.

So to solve this problem we have added distributed locking solution to our caching workflow. Where each request will try to acquire lock before reloading/refreshing a cache. If any request already acquired lock then incoming request will return with the error. We did not added retry or waiting for a request which has failed to acquire a lock. We just failed it with error. Because we don’t want to add more complexity in our caching workflow and total no of request those are failing because of this lock failure were very less as compared to a total traffic that we have. So we just ignored the retrial and waiting.

## Distributed Mutual Exclusion

There are several resources in a system that mustn't be used simultaneously by multiple processes if the program operation must be correct. For example, a file mustn't be simultaneously updated by multiple processes or the use of printers must be restricted to a single process simultaneously. Therefore, exclusive access to such a shared resource by a process must be ensured. This exclusiveness of access is called mutual exclusion between processes. The sections of a program that need exclusive access to shared resources are referred to as critical sections. Solutions are needed to grant mutual exclusive access by processes. We can use distributed locking for mutually exclusive access to resources.

## Features

* Mutual exclusion: Only one client can hold a lock at a given moment. This is an essential property of a distributed lock.
* Deadlock free: Every request for a lock must be eventually granted; even clients that hold the lock crash or encounter an exception.

## Implementations

### Common

The most common implementation method is to use SET key value [EX seconds] [PX milliseconds] NX to create a key in Redis, which is regarded as a lock.

* NX: It means that the setting will be successful only when the key does not exist. If the key exists in redis at this time, the setting will fail and nil will be returned.
* EX seconds: Set the expiration time of the key, accurate to the second level. It means that the lock is automatically released after seconds seconds, and if someone else creates it, if it is found that it already exists, it cannot be locked.
*PX milliseconds: also set the expiration time of the key, accurate to milliseconds.

For example, execute the following command:

```bash
SET resource_name my_random_value PX 30000 NX
```

To release the lock is to delete the key, but generally you can delete it with a lua script, and delete it only after judging that the value is the same:

```bash
if redis.call("get",KEYS[1]) == ARGV[1] then
    return redis.call("del",KEYS[1])
else
    return 0
end
```

Why use random_value random value? Because if a client acquires the lock, but blocks for a long time before finishing execution, for example, more than 30s, the lock may have been automatically released at this time, and other clients may have acquired the lock at this time, if you At this time, there will be problems if you delete the key directly, so you have to use a random value plus the above lua script to release the lock.

But this is definitely not possible. Because if it is an ordinary Redis single instance, it is a single point of failure. Or Redis ordinary master-slave, then Redis master-slave asynchronous replication, if the master node hangs up (the key is gone), the key has not been synchronized to the slave node, at this time the slave node switches to the master node, and others can set the key, thus get the lock.

### RedLock

Suppose there is a Redis cluster with 5 Redis master instances. Then perform the following steps to acquire a lock:

1. Get the current timestamp in milliseconds.
2. Similar to the above, try to create locks on each master node in turn, and the timeout period is short, generally tens of milliseconds. The timeout period used by the client to acquire the lock is shorter than the total time for automatically releasing the lock. For example, if the automatic The release time is 10 seconds, so the timeout period could be in the range of `5 to 50` milliseconds.
3. Try to establish a lock on most nodes, for example 5 nodes requires 3 nodes `n / 2 + 1`.
4. The client calculates the time to establish the lock. If the time to establish the lock is less than the timeout time, the establishment is successful.
5. If the lock creation fails, then delete the previously created locks in turn.
6. As long as someone else creates a distributed lock, you have to keep polling to try to acquire the lock.

![RedLock](https://user-images.githubusercontent.com/29953421/234190544-13f39146-54e3-4bd6-8d4c-f46a7ae91b06.png)

### Zookeeper

#### Session

A node tries to create a temporary node. At this time, the lock is acquired if the creation is successful. At this time, other clients will fail to create the lock, so they can only register a listener to listen to the lock. To release the lock is to delete the node. Once it is released, the client will be notified, and then there is a waiting client that can re-lock it again.

```java
public class ZooKeeperSession {
    private static CountDownLatch connectedSemaphore = new CountDownLatch(1);

    private ZooKeeper zookeeper;
    private CountDownLatch latch;

    public ZooKeeperSession() {
        try {
            this.zookeeper = new ZooKeeper("192.168.31.187:2181,192.168.31.19:2181,192.168.31.227:2181", 50000, new ZooKeeperWatcher());
            try {
                connectedSemaphore.await();
            } catch (InterruptedException e) {
                e.printStackTrace();
            }

            System.out.println("ZooKeeper session established......");
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    public Boolean acquireDistributedLock(Long productId) {
        String path = "/product-lock-" + productId;

        try {
            zookeeper.create(path, "".getBytes(), Ids.OPEN_ACL_UNSAFE, CreateMode.EPHEMERAL);
            return true;
        } catch (Exception e) {
            while (true) {
                try {
                    // Register a listener for node to see if the listener exists.
                    Stat stat = zk.exists(path, true);

                    if (stat != null) {
                        this.latch = new CountDownLatch(1);
                        this.latch.await(waitTime, TimeUnit.MILLISECONDS);
                        this.latch = null;
                    }
                    zookeeper.create(path, "".getBytes(), Ids.OPEN_ACL_UNSAFE, CreateMode.EPHEMERAL);
                    return true;
                } catch (Exception ee) {
                    continue;
                }
            }

        }
        return true;
    }

    public void releaseDistributedLock(Long productId) {
        String path = "/product-lock-" + productId;
        try {
            zookeeper.delete(path, -1);
            System.out.println("release the lock for product[id=" + productId + "]......");
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    private class ZooKeeperWatcher implements Watcher {

        public void process(WatchedEvent event) {
            System.out.println("Receive watched event: " + event.getState());

            if (KeeperState.SyncConnected == event.getState()) {
                connectedSemaphore.countDown();
            }

            if (this.latch != null) {
                this.latch.countDown();
            }
        }

    }

    private static class Singleton {

        private static ZooKeeperSession instance;

        static {
            instance = new ZooKeeperSession();
        }

        public static ZooKeeperSession getInstance() {
            return instance;
        }

    }

    public static ZooKeeperSession getInstance() {
        return Singleton.getInstance();
    }

    public static void init() {
        getInstance();
    }

}
```

#### Temporary Sequence Nodes

If there is a lock that is competed by multiple people, multiple people will line up at this time, the first person to get the lock will execute it, and then release the lock; everyone behind will listen to the node created by the person in front of them In general, once someone releases the lock, the person behind him will be notified by ZooKeeper. Once notified, it is ok, he has acquired the lock and can execute the code.

![Zookeeper](https://user-images.githubusercontent.com/29953421/234214720-9f29f3e5-1496-4689-b994-bb068c3697f6.png)

```java
public class ZooKeeperDistributedLock implements Watcher {
    private ZooKeeper zk;
    private String locksRoot = "/locks";
    private String productId;
    private String waitNode;
    private String lockNode;
    private CountDownLatch latch;
    private CountDownLatch connectedLatch = new CountDownLatch(1);
    private int sessionTimeout = 30000;

    public ZooKeeperDistributedLock(String productId) {
        this.productId = productId;
        try {
            String address = "192.168.31.187:2181,192.168.31.19:2181,192.168.31.227:2181";
            zk = new ZooKeeper(address, sessionTimeout, this);
            connectedLatch.await();
        } catch (IOException e) {
            throw new LockException(e);
        } catch (KeeperException e) {
            throw new LockException(e);
        } catch (InterruptedException e) {
            throw new LockException(e);
        }
    }

    public void process(WatchedEvent event) {
        if (event.getState() == KeeperState.SyncConnected) {
            connectedLatch.countDown();
            return;
        }

        if (this.latch != null) {
            this.latch.countDown();
        }
    }

    public void acquireDistributedLock() {
        try {
            if (this.tryLock()) {
                return;
            } else {
                waitForLock(waitNode, sessionTimeout);
            }
        } catch (KeeperException e) {
            throw new LockException(e);
        } catch (InterruptedException e) {
            throw new LockException(e);
        }
    }

    public boolean tryLock() {
        try {
            // The input is locksRoot + "/" + productId.
            // Suppose productId represents a product id, such as 1.
            // locksRoot = locks
            // /locks/10000000000, /locks/10000000001, /locks/10000000002
            lockNode = zk.create(locksRoot + "/" + productId, new byte[0], ZooDefs.Ids.OPEN_ACL_UNSAFE, CreateMode.EPHEMERAL_SEQUENTIAL);

            // See if the node just created is the smallest node.
            // Locks: 10000000000, 10000000001, 10000000002
            List<String> locks = zk.getChildren(locksRoot, false);
            Collections.sort(locks);

            if (lockNode.equals(locksRoot + "/" + locks.get(0))) {
                // If it is the smallest node, it means to acquire the lock.
                return true;
            }

            // If not the smallest node, find a node smaller than itself by 1.
            int previousLockIndex = -1;
            for (int i = 0; i < locks.size(); i++) {
                if (lockNode.equals(locksRoot + "/" +locks.get(i))){
                    previousLockIndex = i - 1;
                    break;
                }
            }

            this.waitNode = locks.get(previousLockIndex);
        } catch (KeeperException e) {
            throw new LockException(e);
        } catch (InterruptedException e) {
            throw new LockException(e);
        }
        return false;
    }

    private boolean waitForLock(String waitNode, long waitTime) throws InterruptedException, KeeperException {
        Stat stat = zk.exists(locksRoot + "/" + waitNode, true);
        if (stat != null) {
            this.latch = new CountDownLatch(1);
            this.latch.await(waitTime, TimeUnit.MILLISECONDS);
            this.latch = null;
        }
        return true;
    }

    public void unlock() {
        try {
            // Delete /locks/10000000000 node.
            // Delete /locks/10000000001 node.
            System.out.println("unlock " + lockNode);
            zk.delete(lockNode, -1);
            lockNode = null;
            zk.close();
        } catch (InterruptedException e) {
            e.printStackTrace();
        } catch (KeeperException e) {
            e.printStackTrace();
        }
    }

    public class LockException extends RuntimeException {
        private static final long serialVersionUID = 1L;

        public LockException(String e) {
            super(e);
        }

        public LockException(Exception e) {
            super(e);
        }
    }
}
```

However, there is another problem with using ephemeral nodes. Since Zookeeper relies on the regular heartbeat of the session to maintain the client, if the client enters a long-term garbage collection, it may cause zk to think that the client is down and release the lock, allowing other clients to acquire the lock, but the client recovers after garbage collection After that, it will think that it still holds the lock, so there may be a situation where multiple clients acquire the lock at the same time.

In response to this situation, JVM tuning can be used to avoid long-term garbage collection as much as possible.

### Redis vs. Zookeeper

| Redis                                                                                                                           | Zookeeper                                                                                                                                              |
|---------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| It needs to constantly try to acquire locks, which consumes performance.                                                        | If the lock cannot be acquired, just register a listener. There is no need to actively try to acquire the lock, and the performance overhead is small. |
| The client that acquires the lock has a bug and crashes, so the lock can only be released after waiting for the timeout period. | Because a temporary node is used, as long as the client crashes, the node will be gone, and the lock will be automatically released at this time.      |

# Persistence Models

![Persistence Models](https://user-images.githubusercontent.com/29953421/233937301-513f668c-a09f-4881-9e5f-02423c393ab2.png)

Redis is an in-memory database of key-value pairs, which stores data in memory. The client sends commands to the server, and then the server searches for data in memory. Once the Redis server process exits, the data stored in memory will be lost. In order to solve this problem, Redis provides a persistence mechanism, which saves data to disk, so that the Redis server process can reload data after initialization or restart to avoid data loss.

![Persistence](https://user-images.githubusercontent.com/29953421/235189162-b89601f0-64d7-4fba-b68a-9e18f8a8cd52.png)

## No persistence

If you wish, you can disable persistence altogether. This is the fastest way to run Redis and has no durability guarantees.

## RDB Files (Full Persistence)

* How to record memory `snapshots`.
* Use bgsave to fork a child process without blocking the set operation, similar to the GC guard.
* Copy On Write, the copy-on-write mechanism, when a write operation occurs during backup, the data before the write is backed up, so there will be data loss.
* It is performed periodically, usually every 5 minutes, and more data may be lost due to power failure.
* Fast recovery and long backup.
* RDB snapshot files may be placed in remote storage periodically, usually for cold backup.
* RDB backup files are small in size and can be restored quickly.

### SAVE

The SAVE command will block the Redis server process until the RDB file is created. During the blocking period of the server process, the server cannot process any command requests.

![SAVE](https://user-images.githubusercontent.com/29953421/235189719-1b08100d-b555-45b5-ac61-f15e39efe70d.png)

### BGSAVE

Unlike the SAVE command that directly blocks the server process, the BGSAVE command will fork a child process to be responsible for creating the RDB file, and the server process continues to process command requests.

![BGSAVE](https://user-images.githubusercontent.com/29953421/235190355-ee7a0775-7aa5-41da-b082-a132e41786ac.png)

### Automatic Trigger

Redis allows users to let the server automatically execute the BGSAVE command at regular intervals by setting the save option of the server configuration. Users can set multiple conditions through the save option, as long as any one of the conditions is met, the server will execute the BGSAVE command.

```
save 900 1 // The server has at least 1 modification within 900 seconds.
save 300 10 // The server has at least 10 modifications within 300 seconds.
save 60 10000 // The server has at least 10,000 modifications within 60 seconds.
```

## AOF (Incremental Persistence)

![PSYNC-AOF Data Relationship](https://user-images.githubusercontent.com/29953421/235153744-d98ef298-4210-42e6-ab5e-180e53882786.png)

* The log append method is similar to the redo.log in the MySQL innoDB engine, `backing up the current operation command`.
* Slow recovery, backup blocks.
* Whether data will be lost depends on the appendfsync configuration. If it is configured as real-time backup, every write operation will be backed up. The performance is low. Generally, it is configured as once per second, so that at most one second of data will be lost.
* It's suitable for disaster recovery.
* As time grows, the AOF file will become larger and larger. Redis provides a log rewriting function that can compress commands. After rewriting, the new AOF file only contains the minimum set of old AOF file commands.
* The file size of AOF backup is large, even after rewriting, it is still very large, and the recovery is very slow.

![Incremental Synchronization Flow](https://user-images.githubusercontent.com/29953421/235138172-77b6e064-7a34-4ad1-87c0-b3b59b74ee40.png)

## RDB + AOF

If durability in exchange for some speed is a tradeoff, you are willing to make it. If both are enabled, Redis will use AOF to reconstruct the data since it's the most complete. It will generate RDB files for re-recording. At this time, the AOF log is no longer a full amount, but an incremental log record with a small volume.

# Forking

RDB takes snapshots of the current data set in the Redis service every once in a while, and in addition to the Redis configuration file, which can be set for the snapshot interval, the Redis client also provides two commands to generate RDB storage files, `SAVE` and `BGSAVE`.

* SAVE: This command blocks the current thread when executed, and since Redis is single-threaded, the SAVE command blocks all other requests from the client, which is unacceptable for many This is often unacceptable for Redis services that need to provide strong availability guarantees.
* BGSAVE: When we use this command, Redis will immediately fork a child process, which will perform the process of saving the data in memory to disk in RDB format, while the Redis service can still handle requests from the client during the BGSAVE process.

![Forking](https://user-images.githubusercontent.com/29953421/234311381-63a2bbcf-0a8e-4b55-90f8-c7511a47ceef.png)

## Copy-on-Write

After fork(), the kernel sets the permissions of all memory pages in the parent process to read-only, and then the address space of the child process points to the parent process. When both parent and child processes read-only memory, they are fine. When one of the processes writes to the memory, the CPU hardware detects that the memory page is read-only, so it triggers a page fault and falls into an interrupt routine of the kernel. In the interrupt routine, the kernel will copy a page of the triggered exception, so the parent and child processes each hold an independent copy.

![Process Shared Process](https://user-images.githubusercontent.com/29953421/234326539-b62ba9b0-cb7e-4ff6-accc-3ee7b45bb13e.png)

### Advantages

* Reduce the instantaneous delay caused by allocating and copying resources.
* Reduce unnecessary resource allocation.

### Disadvantages

* If both parent and child processes need to perform a large number of write operations, a large number of page faults will be generated.

### In Redis

* When Redis persists, if it uses the BGSAVE command or BGREWRITEAOF method, then Redis will fork a child process to read the data and write it to the disk.
* Overall, Redis still has a lot of read operations. If a large number of write operations occur during the existence of the child process, there may be a lot of paging faults, which will cost a lot of performance in copying.
* In the rehash phase, write operations are unavoidable. Therefore, after Redis forks out the child process, it increases the load factor threshold to minimize write operations, avoid unnecessary memory write operations, and save memory to the greatest extent.

# Key Expiration

Redis needs to delete invalid data to clear the memory, and the expiration strategy is how to delete expired data.

![Key Expiration](https://user-images.githubusercontent.com/29953421/233997847-7041ae5b-d4a0-4751-8aba-c7e9eed86a49.png)

* Active Way: By default, every 100ms randomly selects the key with an expiration time set by the department, checks whether the key is invalid, and deletes it if it is invalid. Not all checks are due to low efficiency, similar to MySQL full table scans.
* Lazy Way: When the application checks the key, it will delete the key if it is invalid, and return if it is not invalid.

Redis uses the above two ways to ensure that expired keys will be deleted eventually, but regular deletions will miss the net, and the application will stay in memory for a long time if it has not been queried for a long time. At this time, you need to use memory eviction policies.

# Eviction Policies

* noeviction: Do not delete memory data, and return an error if the memory overflows (default policy).
* volatile-lru: Use the [LRU](https://github.com/RoyDeng/spring-boot-helloworld/wiki/Cache-Algorithms#lru) algorithm to delete data with a timeout period set in advance.
* allkeys-lru: Use the LRU algorithm to delete all data.
* volatile-lfu: The data with the set timeout period is deleted using the [LFU](https://github.com/RoyDeng/spring-boot-helloworld/wiki/Cache-Algorithms#lfu) algorithm.
* allkeys-lfu: Use LFU algorithm to delete all data.
* volatile-random: Randomly delete data with a timeout set.
* allkeys-random: Randomly delete all data.
* volatile-ttl: Data with a timeout set is deleted according to the remaining time.

# Synchronous Replication

## Full Synchronization

It mainly occurs during the Slave initialization phase. When a Slave is started, it needs to connect to the Master and copy all the Master data.

![Full Synchronization](https://user-images.githubusercontent.com/29953421/234066736-86a0c493-73f0-4654-b3c8-65bc9954a577.png)

1. The slave connects to the master and sends the sync command to the master.
2. The master executes bgsave, generates an RDB snapshot according to the full backup method, and uses the memory buffer to record all write commands executed thereafter.
3. The master sends the RDB snapshot to the slave.
4. After the slave receives the RDB file, it discards all old data and loads the received snapshot file.
5. After the master sends the RDB snapshot, it then sends the write command in the buffer.
6. After the slave loads the RDB snapshot, it starts to receive & execute the write command sent by the master.

## Incremental Synchronization

Every time the master executes a write command, it sends the same write command to the slave, and the slave receives and executes the received write command.

![Incremental Synchronization](https://user-images.githubusercontent.com/29953421/234068686-c4ace162-072a-47ca-8e27-57a5d8b96789.png)

# Master-Slave Replication

![Master-Slave Replication](https://user-images.githubusercontent.com/29953421/234016044-5407c05f-c9bb-429d-94e3-a4f65eb9f471.png)

When the master-slave is just connected, full synchronization is performed, and after the full synchronization is completed, incremental synchronization is performed. If necessary, the slave can initiate a full synchronization at any time. The Redis strategy is that, in any case, incremental synchronization will be attempted first, and if unsuccessful, the slave machine will be required to perform full synchronization. It only implements disaster recovery and backup, and cannot fail over, nor does it achieve high availability.

# High Availability

## Sentinel + Master-Slave Replication

![Sentinel + Master-Slave Replication](https://user-images.githubusercontent.com/29953421/234031867-26e2f875-ca4e-41e9-adcd-668d60f19289.png)

### Sentinel

* It is an independent process.
* It has four responsibilities:

  * Monitoring: It ensures main and secondary instances are working as expected.
  * Notification: It notifies system admins about occurrences in the Redis instances.
  * Failover management: Sentinel nodes can start a failover process if the primary instance isn't available and enough (quorum of) nodes agree that is true.
  * Configuration management: Sentinel nodes also serve as a point of discovery of the current main Redis instance.

### Auto Failover

* When a Sentinel detects that the Master is down, the system does not fail over immediately. It is just that Sentinel 1 subjectively believes that the Master server is unavailable, and this phenomenon is called subjectively down.
* When the following sentries also detect that the main server is unavailable, and the number reaches a certain value, a vote will be conducted among the sentries, and the result of the vote is initiated by a sentinel for failover.
* After the switch is successful, each sentinel will switch the host from the slave server it monitors through the publish-subscribe mode. This process is called objectively down.

![Sentinel Auto Failover](https://user-images.githubusercontent.com/29953421/234044959-b59e7905-b1f8-4ec9-be0c-171f1600840b.png)

#### Quorum

The information about the redis cluster master and follower is required in case a failover operation has to be carried out. The information about other sentinel is required so that voting among the sentinels can be carried out.

A special value called the Quorum number is also required. Quorum number is the minimum no. of votes required before the sentinels can declare any redis master instance as down. Each sentinel has one vote. Ideally, Quorum number should be set as (n+1)/2 where n is the no. of sentinels in the cluster. So, here n is 3. and quorum number should be 2.

### Advantages

It realizes disaster recovery backup and automatic failover, and is a highly available solution.

### Disadvantages

It is not easy to expand online (multiple slaves can be configured at any time to improve read concurrency, but there is only one master, which cannot improve write concurrency), configuration is troublesome, and only one master node provides external services, which cannot support high concurrency.

## Redis Cluster

![Redis Cluster](https://user-images.githubusercontent.com/29953421/234034638-45b9b2bc-91bc-47b2-b67a-4b2a62298edc.png)

### Gossip

The Gossip protocol, also known as the epidemic protocol, is a protocol for information exchange between nodes or processes based on the way the epidemic spreads. It is widely used in P2P networks and distributed systems, and its methodology is particularly simple.

In a cluster in a bounded network, if each node randomly exchanges specific information with other nodes, after a long enough time, the cognition of each node in the cluster will eventually converge to the same information.

![Gossip](https://user-images.githubusercontent.com/29953421/235077025-08aa9857-bddf-489d-8da1-2085f0a94165.gif)

The biggest advantage of the Gossip protocol is that even if the number of cluster nodes increases, the load on each node will not increase much and is almost constant. This allows Redis Cluster to scale out to thousands of nodes.

In order to let each instance in the cluster know the status information of all other instances, the Redis cluster stipulates that each instance communicates and transfers information according to the Gossip protocol. This communication happens through `Redis Cluster Bus`.

Each node in Redis Cluster `maintains a current status of the entire cluster from its own perspective`, mainly including:

* Current cluster status.
* The slots information that each node in the cluster is responsible for, and its migrate status.
* The master-slave status of each node in the cluster.
* Survival status and suspected Fail status of each node in the cluster.

![clusterState](https://user-images.githubusercontent.com/29953421/235103362-f0cfd717-1726-4ad6-af5f-dd4771df8715.png)

That is to say, the above information is the theme of the content that nodes in the cluster communicate with each other, and it is relatively comprehensive, including their own and others'. In this way, everyone transmits to each other, and finally the information is comprehensive and consistent.

The nodes of Redis Cluster will send various messages to each other, the more important ones are as follows:

* MEET: Through the cluster meet ip port command, the nodes of the existing cluster will send an invitation to the new node to join the existing cluster, and then the new node will start to communicate with other nodes.
* PING: The node sends PING to other nodes in the cluster according to the configured time interval. The message contains its own status, cluster metadata maintained by itself, and metadata of some other nodes.
* PONG: Nodes are used to respond to PING and MEET. The structure is similar to PING. It also contains its own status and other information, and can also be used for information broadcasting and updating.
* FAIL: After the node PING fails to reach a certain node, it will broadcast the message that the node is down to all nodes in the cluster. After receiving the message, other nodes mark it as offline.

#### Scheduled PING/PONG

Nodes in Redis Cluster will send PING to other nodes regularly to exchange status information of each node and check the status of each node, including online status, suspected offline status and offline status.

![Scheduled PING_PONG](https://user-images.githubusercontent.com/29953421/234929466-90ec5e12-57d8-42b2-8d26-4049ebf134d4.png)

The following methods can ensure that the cluster status is updated in a timely manner without causing too many heartbeats:

* Each schedule sends PING or MEET to all unconnected nodes.
* Randomly select 5 nodes from all known nodes every 1 second, and send a PING to the one with the longest PONG received last time.
* Each schedule sends PING to nodes that have received PONG longer than timeout / 2.
* When you receive PING or MEET, reply PONG immediately.

#### Add a New Node

When adding new nodes to Redis Cluster, the client needs to execute the CLUSTER MEET command.

![Add a New Node](https://user-images.githubusercontent.com/29953421/235046477-0c492619-630e-4609-8228-c099c0f3cf86.png)

When node 1 executes the CLUSTER MEET command, it will first create a clusterNode data for the new node, and add it to the nodes dictionary of clusterState maintained by itself.

Then node 1 will send a MEET to the new node according to the IP address and port number in the CLUSTER MEET command. After the new node receives the MEET sent by node one, the new node will also create a clusterNode structure for node one, and add this structure to the nodes dictionary of clusterState maintained by itself.

Next, the new node returns a PONG to node one. After Node 1 receives the PONG returned by Node B, it knows that the new node has successfully received the MEET sent by itself.

Finally, node one also sends a PING to the new node. After the new node receives the PING, it can know that node A has successfully received the PONG returned by itself, thus completing the handshake operation of the new node access.

After the MEET operation is successful, the node will send the information of the new node to other nodes in the cluster through the timing PING mechanism mentioned earlier, so that other nodes will also shake hands with the new node. Finally, after a period of time, the new node will Recognized by all nodes in the cluster.

#### Offline of Nodes

The nodes in the Redis Cluster will periodically check whether the receiver node that has sent the PING returns a PONG within the specified time (cluster-node-timeout), and if not, it will be marked as a suspected offline state, that is, PFAIL.

Node 1 will pass the information that node 2 is suspected to be offline to other nodes, such as node 3, through PING. Node three receives the PING from node one and learns that node two has entered PFAIL, it will find the clusterNode structure corresponding to node two in the nodes dictionary of the clusterState maintained by itself, and add the offline report of the master node one to the fail_reports of the clusterNode structure in the linked list.

As time goes by, if node 10 also thinks that node 2 is suspected to be offline because of PONG timeout, and finds that in the fail_reports of the clusterNode of node 2 maintained by itself, more than half of the master nodes mark node 2 as PFAIL, then Node 10 will mark node 2 as FAIL, and node 10 will immediately broadcast the message that master node 2 is offline to other nodes in the cluster, and all nodes that receive FAIL will immediately mark the status of node 2 as offline.

![Offline of Nodes](https://user-images.githubusercontent.com/29953421/235055979-732a2473-7bcf-40b1-b8a6-4fc34152cd0c.png)

It should be noted that the report of suspected offline records is `time-sensitive`. If the time exceeds cluster-node-timeout * 2, the report will be ignored and node 2 will return to normal state.

### Balanced Cluster

During the running of the cluster, the slaves of some masters go down, causing the master to become an orphan master, while some masters have many slaves.

The definition of orphan masters here is those masters that originally had slaves but were all offline. For those masters that did not have slaves originally, they cannot be considered as orphan masters.

The redis cluster supports the balanced slave function, which is officially called `Replica migration`, and I think the slave of the balanced cluster understands this concept better. The cluster can migrate slaves in a group with many slaves to those orphan masters. This function is configured through the `cluster-migration-barrier` parameter, which is 1 by default.

### Data Sharding

Redis Cluster works a bit differently from the standard one. For example, to automatically shard the data and distribute it across the various nodes of the cluster, Redis Cluster uses the so-called `hash slots`.

Redis Cluster doesn't use consistent hashing to do the distribution job. Instead, it uses the hash slots.

Each cluster has 16384 hash slots that can be distributed across all the nodes, and during all operations, the Redis client uses the key to calculate the hash by taking the [CRC16](https://redis.io/docs/reference/cluster-spec/#key-distribution-model) of the key modulo 16384. Then, it uses it to route the command to the correct node.

Each node has a subset of hash slots assigned to it, and it's possible to move slots between nodes using resharding or rebalance operations. Also, given the particularities of this approach, the Redis Cluster doesn't allow multiple logical databases per node. Therefore, only the database zero is available in each node.

![Data Sharding](https://user-images.githubusercontent.com/29953421/234565569-bbf73422-b7b3-4e07-9c34-fc89dcf1e991.png)

Last, due to the distribution of the keys in hash slots, Redis Cluster has a caveat when it comes to multiple key operations. Those operations are still available, although all the keys involved have to belong to the same hash slot. Otherwise, Redis rejects the request.

#### Data Access

When initializing, the client only needs to know the address of a node. The client will first try to execute commands to this node, such as "get key". `If the slot is not in the node, the node will return a MOVED error`, and at the same time tell the client the node corresponding to the slot. Clients can go to this node to execute commands and update its internal routing cache information.

![Data Access](https://user-images.githubusercontent.com/29953421/235199575-8b0f4cbe-ac0c-415c-952f-6c3cf1e22227.png)

#### Slot Migration

1. Send the `cluster setslot <slot> importing <sourceNodeId>` command to the target node, so that the target node is ready to import the data of the slot.
2. Send the `cluster setslot <slot> migrating <targetNodeId>` command to the source node, so that the source node prepares to migrate data out of the slot.
3. The source node cyclically executes the `cluster getkeysinslot <slot> <count>` command to obtain count keys belonging to the slot.
4. Execute the `migrate <targetIp> <targetPort> "" 0 <timeout> keys <keys...>` command on the source node to migrate the obtained keys to the target node in batches through the pipeline mechanism.
5. Repeat steps 3 and 4 until all key-value data under the slot is migrated to the target node.
6. Send the `cluster setslot <slot> node <targetNodeId>` command to all master nodes in the cluster to notify that the slot is allocated to the target node. In order to ensure timely propagation of slot node mapping changes, it is necessary to traverse and send to all master nodes to update the migrated slots to point to new nodes.

![Slot Migration1](https://user-images.githubusercontent.com/29953421/235227363-acd49490-9147-476b-8d9c-71cfada603e5.png)

When Redis Cluster redistributes data, Redis Cluster will use the ask command for redirection. Because when the data is redistributed, the data of a certain hash slot may exist in the old and new nodes at the same time. So ask will only redirect, and will not update routing information.

![Slot Migration2](https://user-images.githubusercontent.com/29953421/235206750-dc26c8f8-ece7-4427-802a-ddf09bd896a6.png)

##### Atomicity of Key

Since the migrate command is `synchronously blocked`, the migration process will block the reading and writing of all keys on the engine, and the local key will be deleted only after the migration response is successful, so the migration is atomic.

##### Read-Write Conflict

Because the MIGRATE command is `synchronously blocked`, there will not be a situation where a key is being migrated and read and written at the same time. However, some keys may be migrated and some keys are waiting to be migrated under a slot. Therefore, if you read The slot to which a written key belongs is being migrated, and Redis Cluster does the following:

* The client sends the command to the source node according to the local slots cache, if there is a key object, it will be executed directly and the result will be returned to the client.
* If the key object does not exist, but the slot where the key is located belongs to this node, it may exist on the target node, and the source node will reply with an ASK redirection exception. The format is as follows:

```
(error) ASK <slot> <targetIP>:<targetPort>
```

* The client extracts the target node information from the ASK redirection exception, sends the asking command to the target node to open the client connection ID, and then executes the key command. Execute if it exists, return non-existent information if it does not exist.
* If the slot where the key is located does not belong to this node, return MOVE redirection. The format is as follows:

```
(error) MOVED <slot> <targetIP>:<targetPort>
```

### Failover

#### Failure Failover

It is manifested in the process of a slave assuming control of a master after a master fragment failure.

![Failure Failover Flow](https://user-images.githubusercontent.com/29953421/235130091-a22c9562-cc54-4df2-958f-3dfefcfffe89.png)

1. It automatically increments currentEpoch, and the reassignment gives failover_auth_epoch.
2. It initiates a failover vote to another master fragment, and awaits the voting results.
3. After the other master fragment receives a CLUSTERMSG_TYPE_FAILOVER_AUTH_REQUEST request, it will judge whether or not it accords with the following circumstances:

  * Epoch compulsory >== epoch of the master nodes of all cluster views.
  * The initiator is the salve.
  * The slave's master is already in a fail state.
  * It only votes once in the same epoch.
  * It only votes once when it is within a time of time out (cluster_node_timeout) * 2.

4. The other masters respond CLUSTERMSG_TYPE_FAILOVER_AUTH_ACK, and the slave end does the statistics after it receives this.
5. When it is judged that statistics exceed one-half of the master responses in cron, it starts executing failover.
6. It marks its own node as master.
7. Clean up duplicate links.
8. It resets the cluster topological structure information.
9. It broadcasts to all of the nodes in the cluster.

![Failure Failover](https://user-images.githubusercontent.com/29953421/234884543-2382e255-ea20-4ac9-a577-a5040a2fc122.png)

#### Artificial failover

##### Default

1. CLUSTERMSG_TYPE_MFSTART is sent to the master

2. After the master receives it, it sets clients_pause_end_time = current time + 5s * 2 and clients_paused = 1, and client suspends all requests; newly established requests will be added to the block client list.

3. The master carries the information of repl_offset in the ping packet

4. The slave examines the repl_offset of the master, and confirms that synchronization is already finished.

5. It is set to mf_can_start = 1, and the normal failover flow path is started in cron. It is not necessary to delay execution like the failure failover setting, but rather the operation is executed immediately, and it is not necessary to consider whether or not the master is in a fail state during the voting of other masters.

![Default Artificial Failover](https://user-images.githubusercontent.com/29953421/234642173-aa444718-79da-413d-9805-3dd1600881f8.png)

##### Force

The state of master-slave synchronization is ignored, mf_can_start = 1 is set, and it is marked failover and is started.

##### Takeover

Steps 6-9 of failure failover are executed directly, master-slave synchronization is ignored, and voting of the other masters of the cluster is ignored.

#### Epoch

It uses a concept similar to the Raft algorithm term called epoch, which is used to add version numbers to events.

![clusterState to clusterNode](https://user-images.githubusercontent.com/29953421/235129016-e626ee78-555b-4c50-8968-63b9fe7a4657.png)

##### currentEpoch

This is a concept related to `cluster state`, which can be regarded as an incremental version number for recording cluster state changes. Each cluster node will record the current currentEpoch through server.cluster->currentEpoch.

When a cluster node is created, whether it is a master or a slave, set currentEpoch to 0. When the current node receives packets from other nodes, if the sender's currentEpoch is greater than the currentEpoch of the current node, the current node will update the currentEpoch to the sender's currentEpoch. Therefore, the currentEpoch of all nodes in the cluster will eventually reach a consensus, which is equivalent to reaching a consensus on the cognition of the cluster state.

When the state of the cluster changes and a node needs to seek the consent of other nodes in order to perform some actions, the value of currentEpoch will be increased. Currently currentEpoch is only used for the failover process of slave, which is exactly the same as sentinel.current_epoch in Sentinel. When slave A finds that its master is offline, it will try to initiate a failover process. The first is to increase the value of currentEpoch, which is the largest among all cluster nodes. Then slave A initiates a canvassing request to all nodes, asking other masters to vote for itself so that it can become the new master. After other nodes receive the packet, they find that the sender's currentEpoch is larger than their own currentEpoch, they will update their own currentEpoch, and vote for slave A before voting, expressing their agreement to make it the new master.

Given the nature of those vote mechanisms, `Redis recommends always using an odd number of nodes in the cluster.`

##### configEpoch

This is a concept related to `cluster node` configuration, each cluster node has its own unique configepoch. The so-called node configuration actually refers to the slot information that the node is responsible for.

When each master sends packets to other nodes, it will attach its configEpoch information and a piece of slots information that it is responsible for. When the slave sends packets to other nodes, the configEpoch and responsible slot information in the packet are the configEpoch and responsible slot information of its master. After the node receives the package, it will record it in the corresponding node attributes according to the configEpoch in the package and the slots information it is responsible for.

It is mainly used to solve the situation where the configuration of different nodes conflicts. Let’s take an example to understand: Node A claims to be responsible for slot 1, and the packet it sends out contains its own configEpoch and the slots information it is responsible for. After receiving the packet from A, node C finds that it does not currently record the responsible node of slot 1, that is, server.cluster->slots[1] is NULL, and sets A as the responsible node of slot 1 (server. cluster->slots[1] = A), and record the configEpoch of node A. Later, node C received the packet from B, and it also claimed to be responsible for slot 1. At this time, how to judge who is responsible for slot 1?

This is when configEpoch comes into play. In the packet sent by B, C finds that its configEpoch is larger than that of A, indicating that B is a newer configuration. Therefore, set the responsible node of slot 1 to B (server.cluster->slots[1] = B). After the slave initiates an election and gets enough votes, when it is successfully elected, that is, when the slave tries to replace the old master that has been offline and becomes the new master, it will increase its own configEpoch, making it the current master of all cluster nodes. Maximum value in configEpoch. In this way, after the slave becomes the master, it will send a broadcast packet to all nodes, forcing other nodes to update the responsible node of the relevant slots as itself.

### Common Operations

#### Keys

* The keys command can list all keys matching a given pattern.
* Because Redis is single-threaded, using the keys command will cause the thread to block for a period of time, and the online service will stop. The service will not resume until the command is executed. For example, when listing 1 billion keys with the same prefix, the impact will be particularly large.
* You can use the `scan` command instead, but there will be some repetition, just use the code to deduplicate.

#### Cluster Establishment

```bash
// Execute the handshake.
cluster meet {ip} {port}
// View information about a node or cluster.
cluster nodes or cluster info
// Execute on the target node and allocate slots to newly added nodes.
cluster addslots {0..12345}
```

#### Cluster Replication

```bash
// Executed on the slave node, specify which slave of the master node it belongs to.
cluster replicate {master-nodeid}
```

#### Cluster Expansion

```bash
// First join the node to the cluster through cluster meet.
// Execute on the newly joined node (migration target).
cluster setslot {slot} importing {sourceNodeId}
// Execute on the source node.
cluster setslot {slot} migrating {targetNodeId}
// It is executed cyclically at the source node, and count is the number of keys in the slot.
cluster getkeysinslot {slot} {count}
// Execute to other nodes to update the slot mapping list of the node.
cluster setslot {slot} node {targetNodeId}
```

## Learn More

### Why Is the Hash Slot of Redis Cluster 16384?

The CRC16 algorithm generates a hash value with 16 bits, which can generate 65536 (2^16) values, that is to say, the values ​​are distributed between 0 and 65535.

* A normal heartbeat packet carries the complete configuration of the node, which can update the configuration in an idempotent manner. If using 16384 sockets, it takes 2KB (16384/8); if using 65536 sockets, it takes 8KB (65536/8).
* Redis Cluster is unlikely to scale to more than 1000 master nodes, too many may cause network congestion.
* A range of 16384 slots is appropriate to ensure that each master node has enough slots when the cluster scales to 1000 nodes.

During transmission, the bitmap is compressed, and the lower the filling rate of the bitmap, the higher the compression rate.

```
Bitmap filling rate = Slots / N (N represents the number of nodes)
```

So, with a low slot count, the fill ratio will be lower and the compression ratio will be higher.

Taken together, considering the size of the heartbeat packet, network bandwidth, heartbeat concurrency, and compression ratio, 16384 slots are more advantageous and can meet business needs.

### Why Is It Not Recommended to Use Publish and Subscribe in Redis Cluster?

In cluster mode, all publish commands will be broadcast to all nodes (including slave nodes), causing each publish data to be transmitted once to all nodes in the cluster, which increases the bandwidth burden and is frequently used in clusters with a large number of nodes pub will seriously consume bandwidth and is not recommended.

### Hash Tags

Redis Cluster only supports the transaction operation of multiple keys on the same node, and the transaction function cannot be used when multiple keys are distributed on different nodes.

`This mechanism helps users guarantee a group of keys go to the same hash slot.` To define a [hash tag](https://redis.io/docs/reference/cluster-spec/#hash-tags), the user has to add a substring between brackets in a key. For instance, the keys app1{user:123}.mykey1 and app1{user:123}.mykey2 would go to the same hash lot.

By doing this, Redis only uses the substring to generate the hash of the key and, consequently, for routing all keys to the same hash slot.

![Hash Tags](https://user-images.githubusercontent.com/29953421/234532725-090fa875-a2b2-428b-88d7-8d048d7b1218.png)

#### Advantages

The main function is to store a certain fixed characteristic data on an instance, so as to avoid querying the instances in the cluster one by one. For example, user information and user order quantity are stored in one instance for subsequent display statistics.

```
127.0.0.1:6380> set user:info{1}
OK
127.0.0.1:6380> set user:order{1} 2
OK
127.0.0.1:6380> key *
1) "user:order{1}"
2) "user:info{1}"
```

The user-related data with ID 1 is stored in the instance with port 6380.

#### Disadvantages

It may cause the data to be concentrated in one instance, causing data skew, for example, storing the data of users 1-10000 in one instance.

```bash
127.0.0.1:6380> set user:1:order{1-10000} 2
OK
127.0.0.1:6380> set user:2:order{1-10000} 2
OK
127.0.0.1:6380> set user:3:order{1-10000} 2
OK
```

If only users with ID 1 to 10000 have order data, it means that all data are stored in the instance with port 6380.

### Write Safety

Redis Cluster is not able to guarantee `strong consistency`.

#### Asynchronous Replication

Because master-slave replication is asynchronous, there may be some data that has not been copied to the slave, and the master will be down, and this part of the data will be lost.

![Master Down in Asynchronous Replication](https://user-images.githubusercontent.com/29953421/234499046-00cda044-6b2b-449c-b729-e698dc6b96eb.png)

#### Network Partition

The machine where a certain master is located is suddenly `disconnected from the normal network` and cannot be connected to other slave machines, but the master is still running. At this time, the sentinel `may think` that the master is down, and then start an election to switch other slaves to the master. At this time, there will be two masters in the cluster, which is the so-called `split brain`.

At this time, although a slave is switched to the master, the client may continue to write data to the old master before it can switch to the new master. Therefore, when the old master is restored again, it will be attached to the new master as a slave, its own data will be cleared, and the data will be copied from the new master again. The new master does not have the data written by the client later, so this part of the data is lost.

![Split Brain](https://user-images.githubusercontent.com/29953421/234493071-aa9fe5d9-6c50-4b8e-8e86-21edf2705454.png)

#### How to Solve Data Loss

Configure as follows:

```
min-slaves-to-write=1
min-slaves-max-log=10
```

It requires at least 1 slave, and the delay of data replication and synchronization cannot exceed 10 seconds.

If once all the slaves, the delay of data replication and synchronization exceeds 10 seconds, then at this time, the master will not receive any requests.

##### Asynchronous Replication

With the configuration of min-slaves-max-lag, it can be ensured that once the slave replicates data and the ack delay is too long, it is considered that the master may lose too much data after downtime, and then reject the write request, which can Reduce the data loss caused by partial data not being synchronized to the slave when the master is down within a controllable range.

##### Network Partition

If a master has a split brain and loses connection with other slaves, then the above two configurations can ensure that if the slave cannot continue to send data to the specified number of slaves, and the slave does not send itself an ack message for more than 10 seconds, then it will be rejected directly Client's write request. Therefore, in a split-brain scenario, up to 10 seconds of data will be lost.

### How to Optimize the Performance Bottleneck Caused by Frequent Command Round Trips?

The pipeline can send multiple commands to the server at one time. After the server finishes processing in sequence, it will return the results in one response, and reduce the round-trip delay time by reducing the number of communications between the client and Redis. The principle of pipeline implementation is queue, and the first-in-first-out feature ensures the order of data.

![Pipeline](https://user-images.githubusercontent.com/29953421/235232108-e196c596-c16b-4ad9-9e7b-92ea1600f3ba.png)

`The essence of Pipeline is to solve the problem of RTT back and forth, only to package the command and send it at one time, without any other impact on the execution of the entire Redis`, similar to Redis's native batch commands (mget and mset).

#### Compared with Native Batch Commands

* Native batch commands are atomic, while pipelines are non-atomic.
* Native batch commands can only execute one type of command at a time, and the pipeline supports batch execution of different commands.
* Native batch commands are implemented on the server side, while the pipeline needs to be completed by both the server and the client.

### Use Lua Scripts to Maintain Atomicity in High QPS Deduction Scenarios

* The same SKU, the stock quantity is shared.
* The remaining inventory must be greater than or equal to the amount deducted this time, otherwise it will be oversold and cause resource loss.
* When concurrently deducting the same number of multiple users, attention should be paid to concurrency security to ensure data consistency.
* Similar to the deduction scenario for `rush-buying products`, performance and high availability must be guaranteed.
* For the scenario of placing an order in the shopping cart, the batch deduction of multiple product inventories must ensure the transaction.
* If there is a transaction refund, it is guaranteed that the inventory deduction can be returned. The total amount of data returned cannot be greater than the total amount of deduction. The return must be idempotent and can be returned in multiples.

Using the slave database can indeed share a large part of the pressure on the master database. However, in the face of tens of thousands of QPS traffic such as rush-buying goods, MySQL’s thousand-level TPS cannot support it at all, and the reading performance needs to be further upgraded.

At this time, the cache is used to synchronize the MySQL data to the cache regularly, and the inventory verification module queries the remaining inventory data from Redis. Since the cache is based on memory operations, its performance is several orders of magnitude higher than that of the database. A single Redis instance can achieve a read performance of 100,000 QPS.

![Lua1](https://user-images.githubusercontent.com/29953421/235280350-323cce08-3687-4e78-8bbd-69f6472afe83.png)

For shopping cart ordering, multiple Redis commands are executed. But multiple Redis commands cannot guarantee atomicity. We can use Lua scripts to package these commands into a script and send them to Redis as a command for execution, thus ensuring atomicity.

![Lua2](https://user-images.githubusercontent.com/29953421/235280383-0bd62bbe-77a2-44a6-8a6e-a34d63d8fb21.png)

When the Redis deduction is successful, the application will asynchronously save the deduction to the database for persistent storage. After all, Redis is only a temporary storage, and there is a risk of downtime and data loss.

```java
private Object deductStock(int num) {
  RScript script = redissonClient.getScript();
  StringBuilder temp = new StringBuilder();

  // Get the stock in the stock hash.
  temp.append("local counter = redis.call('hget',KEYS[1],KEYS[2]);\n");

  // Current stock minus the amount to buy.
  temp.append("local result = counter - ARGV[1];\n");

  // Determine whether the stock is greater than or equal to 0 after deduction.
  temp.append("if(result>=0) then\n");

  // If the stock is sufficient, correspond the deducted stock combination to the hash, and use hincrby to increase the sold quantity accordingly.
  temp.append("redis.call('hset',KEYS[1],KEYS[2],result);\n");
  temp.append("redis.call('hincrby',KEYS[1],KEYS[3],ARGV[1]);\n");

  // Returns 1 on successful processing.
  temp.append("result 1;\n");
  temp.append("end;\n");

  // Returns 0 when out of stock.
  temp.append("return 0;\n");

  List<Object> keys = Arrays.asList("stock", "remainingStock", "quantitySold");

  Object result = script.eval(RScript.Mode.READ_WRITE, temp.toString(), RScript.ReturnType.VALUE.keys, num);

  return result;
}
```

### Common Solutions

#### Keepalived + HAProxy + Redis + Sentinel Cluster

The bottom layer is the Redis Sentinel cluster, which acts as a proxy for the Redis master and slave, and the client provides services through virtual IP. When the master node fails, such as machine failure, Redis node failure or network unreachability, the switching between Redis is guaranteed by the internal mechanism of Redis Sentinel, and the switching of virtual IP is guaranteed by Keepalived.

![Keepalived + HAProxy + Redis + Sentinel Cluster](https://user-images.githubusercontent.com/29953421/235274764-3b3db810-3c4d-452d-ab40-8a2e2d071bed.png)

#### Twemproxy

Multiple isomorphic Twemproxy (with the same configuration) work at the same time, accept the client's request, and forward it to the corresponding Redis according to the hash algorithm.

![Twemproxy](https://user-images.githubusercontent.com/29953421/235277385-1460e6f5-3fa4-4d6d-8ff4-78a6e0e2969d.png)