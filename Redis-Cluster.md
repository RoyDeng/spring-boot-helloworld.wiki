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

* Bitmap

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

* Geospatial

  ```
  {A: (50.1, 0, 5)}
  ```

* Hyperlog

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

## No persistence

If you wish, you can disable persistence altogether. This is the fastest way to run Redis and has no durability guarantees.

## RDB Files (Full Persistence)

* How to record memory snapshots.
* Use bgsave to fork a child process without blocking the set operation, similar to the GC guard.
* Copy On Write, the copy-on-write mechanism, when a write operation occurs during backup, the data before the write is backed up, so there will be data loss.
* It is performed periodically, usually every 5 minutes, and more data may be lost due to power failure.
* Fast recovery and long backup.
* RDB snapshot files may be placed in remote storage periodically, usually for cold backup.
* RDB backup files are small in size and can be restored quickly.

## AOF (Incremental Persistence)

* The log append method is similar to the redo.log in the MySQL innoDB engine, backing up the current operation command.
* Slow recovery, backup blocks.
* Whether data will be lost depends on the appendfsync configuration. If it is configured as real-time backup, every write operation will be backed up. The performance is low. Generally, it is configured as once per second, so that at most one second of data will be lost.
* It's suitable for disaster recovery.
* As time grows, the AOF file will become larger and larger. Redis provides a log rewriting function that can compress commands. After rewriting, the new AOF file only contains the minimum set of old AOF file commands.
* The file size of AOF backup is large, even after rewriting, it is still very large, and the recovery is very slow.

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
* It has two main functions:

  * Monitor the running status of the Redis server through the heartbeat mechanism, including Master and Slave.
  * When the Sentinel detects that the master is down, it will automatically switch the slave to the master, and then notify other Sentinels and slaves through the publish-subscribe mode, modify the configuration file, and let them switch the host.

### Auto Failover

* When a Sentinel detects that the Master is down, the system does not fail over immediately. It is just that Sentinel 1 subjectively believes that the Master server is unavailable, and this phenomenon is called subjectively down.
* When the following sentries also detect that the main server is unavailable, and the number reaches a certain value, a vote will be conducted among the sentries, and the result of the vote is initiated by a sentinel for failover.
* After the switch is successful, each sentinel will switch the host from the slave server it monitors through the publish-subscribe mode. This process is called objectively down.

![Sentinel Auto Failover](https://user-images.githubusercontent.com/29953421/234044959-b59e7905-b1f8-4ec9-be0c-171f1600840b.png)

### Advantages

It realizes disaster recovery backup and automatic failover, and is a highly available solution.

### Disadvantages

It is not easy to expand online (multiple slaves can be configured at any time to improve read concurrency, but there is only one master, which cannot improve write concurrency), configuration is troublesome, and only one master node provides external services, which cannot support high concurrency.

## Redis Cluster

![Redis Cluster](https://user-images.githubusercontent.com/29953421/234034638-45b9b2bc-91bc-47b2-b67a-4b2a62298edc.png)

## Goals

* Distributed.
* High performance and linear expansion, can be expanded horizontally to `1000` nodes online.
* There are no proxies, asynchronous replication is used (`Gossip Protocol`), and no merge operations are performed on values.
* The system tries to save all write operations made by clients connected to the majority of nodes. However, it is recognized that a small number of writes will still be lost.
* Most of the master nodes are reachable, and for each unreachable master node has at least one of its slave nodes reachable, the Redis cluster can still perform partition (`Hash Slot`) operations.

## Protocol

In Redis Cluster, nodes are responsible for storing data and recording the state of the cluster (including the mapping of key-value pairs to the correct node). Cluster nodes can also automatically discover other nodes, detect nodes that are not working properly, and select a master node from slave nodes when needed.

In order to perform these tasks, all cluster nodes communicate through a TCP connection and a binary protocol (cluster connection, cluster bus). In this way, each node is connected to each other node on the cluster through a cluster connection (cluster bus). After connecting, all nodes use a gossip protocol to propagate cluster information, which can: discover new nodes, send ping packets (used to ensure that all nodes are working normally), and send cluster messages when certain conditions occur. Cluster connections are also used to publish or subscribe to messages in the cluster.

![Model](https://user-images.githubusercontent.com/29953421/230291094-36c674a5-53f7-4b76-8f44-c83fde775e92.png)

Since cluster nodes cannot proxy requests, clients may be redirected to other nodes using redirection errors -MOVED and -ASK. In theory, the client is free to send requests to all nodes in the cluster and be redirected when needed, so the client does not need to save the state of the cluster. However, clients that are able to cache mappings between keys and nodes can improve processing request performance.

## The Principle of the Cluster

### Data Sharding

#### Way to Find Address

It should be noted that redis cluster does not use consistent hashing to calculate the node corresponding to the key, but records a mapping table hash slots. Due to the hierarchical two-layer structure, the step from key to slotId still uses the hash algorithm.

* Hash algorithm or specify manually

    In order to improve the client to quickly find the slot where the key is located, the hash method is adopted here, and the calculation formula is: `slotId = crc16(key) % 16384`.

    Of course, the system also provides a manual way to specify a fixed slotId for each key. The key specified in this way also needs to specify the previously specified slotId when reading, otherwise the client will use CRC16 to calculate by default. slotId, resulting in no data found. details as follows:

    ```bash
    set mykey1:{100} 1
    set mykey2 2
    (error) MOVED 14119 192.168.99.172:7005
    get mykey2:{100}
    "2"
    ```

* Hash Slot

    Quickly locate the node through the slotId calculated in the previous step. Here, it is realized by recording a mapping table (slotId->nodeId). Nodes broadcast this relationship through the gossip protocol, which can quickly converge.

    If the client sends a slot request that does not belong to the node to the node, redis will quickly find the node that the slot request should go to by looking up the table, and then return a MOVED message to the client.

#### How to Store Key

The Redis Cluster solution uses hash slots (Hash Slot) to handle the mapping relationship between data and instances. In the Redis Cluster solution, a slice cluster has a total of `16384` hash slots. These hash slots are similar to data partitions, and each key-value pair is mapped to a hash slot according to its key.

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

#### Client

The implementation methods of single-node redis and redis cluster clients are different. The general processing flow of redis cluster clients is as follows:

![ASK redirect](https://user-images.githubusercontent.com/29953421/230345181-5b28a2e9-fa3c-4290-9fab-f748c7ad30d2.png)

* Initialization and normal access

  1. The client initializes, randomly selects a node for communication, and obtains the hashslot->node mapping table and nodes information.
  2. Establish connections to all nodes in the cluster, and create a connection pool for each node.
  3. When sending a request, first calculate the hashslot of the key locally, and then find the corresponding node in the local mapping table.
  4. If the target node happens to hold that hashslot, it will be processed normally.

* Slot is migrating

  1. If the client requests and the target node is migrating the slot, it will return an ASK redirection to the client, which including the redirection target node.
  2. Based on the node information, the client requests the key from the redirected node; but because the slot is being migrated, the client does not update the new local hashslot->node mapping table.
  3. The node that is accepting the migration receives the request, queries the key information, and returns the result.

* Slot has been migrated.

  1. If the hashslot is no longer in the target node after reshard or slot migration, it will return MOVED.
  2. The client updates the local hashslot->node mapping table when it receives the node return MOVED.
  3. The client requests the key based on the moved node information.

#### Limitations

Redis Cluster implements all commands for processing single key values ​​that appear in non-distributed Redis versions (stand-alone or active/standby).

Complex operations that use multiple keys, such as unions and intersections in sets, are not implemented.

Redis Cluster does not support multiple databases like the stand-alone version of Redis. The cluster only has database 0, and it does not support the SELECT command.

The following are typical scenarios:

* Limited support for key batch operations.
* Limited support for transaction operations.
* Large key-value objects, such as lists and hashes, cannot be mapped to different nodes, but can only be mapped based on key.
* Only one database is supported.
* Slave replication Only one layer is allowed.

### High Availability

#### Replica and Fault Tolerance

In the Redis cluster solution, each master has a corresponding slave. When the master node fails, the cluster can elect a new master node from the alternative slaves, so as to continue to provide external service capabilities for the slots on the master.

![Failover](https://user-images.githubusercontent.com/29953421/230424426-0ac8a068-7f91-4059-984c-235d7c78d119.png)

* Offline Faulty Node

  1.  Obtain the list of subjectively offline nodes judged by other nodes from the Gossip message (need to determine whether the source is the main node, if a node thinks that a node is subjectively offline, then it will ping in the Gossip ping message to other nodes).
  2. Based on this information, update the local clusterNodes offline list.
  3. Based on the local offline list, try to objectively offline the target node, if more than half of the nodes think that they are subjectively offline, it will become objective offline.
  4. Notify other nodes of the objective offline message of the target node, notify other nodes that the faulty node will go offline immediately, and notify the slave node to switch to the master.

* Failover

After the slave node perceives that the master node is down, all the slave nodes of the master will participate in the election vote, and the node that wins the election will become the new master and provide external services.

* Election Process

  1. Confirm the election eligibility, unqualified slaves cannot participate in the election; judge whether the slave node has been out of contact with the master node for more than the specified time, each slave node can set a factor to determine its switching priority.
  2. Prepare election time (delay trigger), the time of each node is affected by the offset, the closer to the master's offset, the faster.
  3. Voting, the master node in the cluster votes for the slave that initiated the voting application.
  4. If the slave gets most of the master's votes, it will switch to the master.

* Switch the role of Slave

  1. Cancel slaveof and become master.
  2. Use clusterDelSlot to cancel the slot on the previous master, and use clusterAddSlot to delegate the slot to yourself.
  3. Announce to the cluster that it has become the master.

#### Consistency

There are two types of epochs in the Redis cluster:

* currentEpoch
    The topology version information of the entire cluster. Initialization starts from 0. If the node receives packets from other nodes and the sender's currentEpoch is greater than the currentEpoch of the current node, the current node updates the currentEpoch to the sender's currentEpoch. The current currentEpoch is only used for the failover process of the slave.

  * When the slave finds that its master is offline, it will try to initiate a failover process. First increase the value of currentEpoch, and then initiate a canvassing request to all nodes.
  * After other nodes receive the packet and find that the sender's currentEpoch is larger than their own, they will update their own currentEpoch and vote.

* configEpoch

    The version information of a single node configuration (responsible slots). The master notifies the list of slots it is responsible for externally, which will correspond to a configEpoch, and the configEpoch of all slaves is consistent with it. If a node receives two masters claiming conflicting slot mapping messages at the same time, it will judge the configEpoch in the two messages respectively, and believe the mapping relationship in the larger configEpoch message.

  * The slave initiates an election, and after being successfully elected, it will try to replace the old master that has gone offline.
  * The slave increases its own configEpoch to be the maximum of the current configEpoch of all cluster nodes.
  * The slave sends a broadcast packet to all nodes, forcing other nodes to update the responsible node of the relevant slots as itself.

#### Scalability

That is to modify the number of master nodes, usually because the number of machines is not enough (shrinkage), or because you want to adjust the response to external throughput based on actual business conditions. Need to use the command:

```bash
cluster setslot <slot> (importing|migrating|stable|node <node-id>)
```

Its purpose is to copy the slot from one node to another, the specific command is as follows:

* Execute on the target node: cluster setslot {slot} importing {sourceNodeId}.
* Execute on the source node: cluster setslot {slot} migrating {targetNodeId}.

## Learn More

### Why is the Hash Slot of Redis Cluster 16384?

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

### Why is it not recommended to use publish and subscribe in Redis Cluster?

In cluster mode, all publish commands will be broadcast to all nodes (including slave nodes), causing each publish data to be transmitted once to all nodes in the cluster, which increases the bandwidth burden and is frequently used in clusters with a large number of nodes pub will seriously consume bandwidth and is not recommended.

## Other Solutions

### Hash Tag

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

