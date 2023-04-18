# Caching

Caching is a technique for improving the speed of data retrieval by storing data or the results of a request in a temporary storage location called cache. `Cache` is high-speed data storage that stores a small proportion of critical data, specifically the most frequently requested data.

The purpose of caching is to make data retrieval more efficient by reusing previously retrieved data rather than retrieving it again from a slower storage (Disk or RAM). This will improve system performance because time required to retrieve data get significantly reduced.

## How it Works

* When a user requests some data, the system will first check that data in the cache memory. If the data is present in the cache (`cache hit`), the system will return the data directly from there. This process is much faster compared to accessing data from the original database.

* When the requested data is not present in the cache (`cache miss`), then the system delegates this request to retrieve that data from the original source database. This process is slower than a cache hit because source database access is slower compared to cache access (slower due to factors such as disk I/O or network latency). In this case, the system will also store the fetched data in the cache for future use so that subsequent requests for the same data can be served more quickly.

Cache hits and misses are critical metrics for measuring the performance and effectiveness of a cache. A `high cache hit rate` means cache is effectively storing and retrieving the most frequently accessed data. On another side, a `high cache miss rate` suggests that the cache is not being used effectively. So we need to adjust the cache size or use some other replacement policy.

![Cache](https://user-images.githubusercontent.com/29953421/232724638-fadab5ba-4b09-4435-81ef-7ff7919613f7.png)

## Examples

* Web browsers use caching to store frequently accessed HTML, CSS, JavaScript, and images. This allows browser to quickly retrieve these resources, rather than retrieving them from the server each time.
* Content Delivery Networks (CDNs) store static files like images and videos and serve them from locations closer to the user. This reduces the time it takes to retrieve data and reduces latency.
* DNS caching helps to improve the speed of accessing web pages by storing IP address of a domain name in a cache. In other words, instead of performing DNS query every time a user accesses a website, IP address can be quickly retrieved from the cache.

## Types

### Browser Caching

If you're wondering how websites load quickly and efficiently, one of the reasons is browser caching. This involves temporarily storing resources such as images, HTML, JavaScript files within a cache in web browser. 

* When you revisit the same website, the browser will retrieve these resources from the cache, rather than downloading them from the network again. This will result in a faster page load time and reduce the amount of data that needs to be transmitted. This type of caching is also known as client-side caching.
* The browser cache has limited capacity and is set to store resources for a specific time duration. When cache reaches its capacity or resources reach their expiration date, browser will automatically clear the cache and retrieve updated resources from the network during the next visit.
* Users can also manually clear their browser cache if it becomes full. This will help to ensure the most up-to-date version of the website.

### Web Server Caching

Web server caching is used to improve performance of a website by storing resources on the server side. This reduces load on the server. There are several ways to implement web server caching i.e. reverse proxy cache and key-value store such as Memcached or Redis.

* `Reverse proxy cache` acts as an intermediary between browser and web server. When user makes a request, reverse proxy cache checks if it has a copy of the requested content. If it does, it serves the cached version to the user rather than forwarding request to the origin server.
* `Key-value stores` can cache web content desired by the application. These stores are typically accessed by application code or application framework. Unlike reverse proxies, which cache HTTP responses for specific requests, key-value stores can cache any user-specific data or frequently accessed data that application developer desires.

### Content Delivery Network (CDN)

Content Delivery Network (CDN) is a system that are designed to improve delivery speed of static content, such as web pages, images, videos, and other media files. These proxy servers are located in strategic locations around the world to reduce distance between end user and origin server (reducing latency).

* When user requests content from a website that uses a CDN, CDN fetches the content from origin server and stores a copy of it.
* If user requests the same content again, CDN serve content directly rather than fetching it again from the origin server.

Think CDN like a chain of grocery stores: Instead of going all the way to farms where food is grown, which could be hundreds of miles away, customers can go to their local grocery store. Grocery store stocks food from faraway farms, allowing customers to get the food they need in a matter of minutes, rather than days.

### Distributed Caching

Distributed cache is a system that pools together random-access memory (RAM) of multiple networked machines into a single in-memory data store that is used as a cache. Unlike traditional caches, which are usually limited to the memory of a single machine, distributed cache can scale beyond the memory limits of a single machine by linking together multiple machine (`distributed cluster`) to increase capacity and processing power.

![Distributed Caching](https://user-images.githubusercontent.com/29953421/232757139-52fe8b13-4a45-40a6-a738-149448eba9de.png)

Distributed caches are useful in environments with high data volume and load, as distributed architecture allows for incremental expansion by adding more machines to the cluster. This helps cache to grow with the data growth and handle large amounts of data efficiently.

### Database Caching

Database caching is a technique that store frequently accessed data in a cache to improve performance of a database. This can significantly increase throughput and reduce data retrieval latency, resulting in improved overall performance for the application. A database cache layer can be implemented in front of any database, including relational and NoSQL databases.

## Eviction Policies

* [Least Recently Used (LRU)](#LRU): Removes data that was least recently used.
* [Least Frequently Used (LFU)](#LFU): Removes data that was least frequently used.
* Most Recently Used (MRU): : Removes data that was most recently used first.
* Random Replacement (RR): Randomly selects a data item and removes it to make space.
* [First In First Out (FIFO)](#FIFO) : This algorithm maintains a queue of objects in the order that they were added into the cache. When a cache miss occurs, one or more objects are removed from the head of the queue, and a new object is inserted at the tail.

## Cache Invalidation

When data in the database is constantly being updated, it is important to ensure that cache is also updated to reflect these changes. Otherwise, application may serve outdated or stale data to clients. So, we use cache invalidation techniques to maintain consistency of the cache with latest changes in the database. There are three different types of popular cache invalidation schemes:

### Write-Through Cache

In write-through caching, writes are first made to the cache and then to the database. If both writes are successful, write operation is considered successful. This approach ensures that cache and database remain consistent and reduces the risk of data loss in case of a crash or system disruption.

* Write-through cache comes with the trade-off of increased write latency. This is because data must be written to two separate places, which can take longer time. This may not be a problem for applications with small amounts of write operation, but it can become an issue for applications with heavy write operations.
* Write-through caching is best suited for applications that frequently re-read data. Despite the increased write latency, this approach offers lower read latency and consistent data, which can compensate for the longer write time.

### Write-Around Cache

In write-around cache, we write data directly to database and bypass the cache. This leads to increase in cache miss, resulting in higher read latency for applications that frequently write and re-read data.

* We use this approach when we update data frequently and there is a high overhead for cache update. In such cases, we only update cache when the data is read. This will reduce number of write operations and the risk of cache overloading.
* This approach may not be suitable for applications that frequently re-read the most recent data. This is because cache misses will occur frequently, which can cause slower read times.

### Write-Back Cache

The write-back cache is used in systems with high write activity to improve write performance. Writes are temporarily stored in a cache layer, where they are quickly verified and then asynchronously written to the database. This approach results in faster write latencies and higher write throughput.

However, this technique carries the risk of data loss if cache layer fails, as cache is the only copy of the written data. To minimize this risk, it is recommended to have multiple cache replicas that acknowledge the write. This way, if one cache fails, data can still be recovered from another cache.

## Advantages

* `Improved performance`: Caching significantly improves overall performance of the system by reducing the need to download data each time it is needed.
* `Reduced database cost`: Caching can reduce load on the primary database by offloading traffic to the cache server. This can significantly reduce the overall cost of the system, especially if the primary database charges per throughput.
* `Reduced backend load`: By redirecting significant parts of the read load from backend database to in-memory cache, load on the database can be reduced.
* `Predictable performance`: Caching can help mitigate unpredictable performance during high traffic or spikes in usage by providing high throughput in-memory cache to handle the increased load.
* `Increased read throughput`: In addition to lower latency, in-memory caching systems also offer much higher request rates compared to a disk-based database. A single cache instance can serve hundreds of thousands of requests per second.

## Disadvantages

* If a cache becomes corrupted, it can cause problems with the app, such as incorrect data display, glitches, or crashes. 
* Caches can sometimes prevent apps from loading the most recent version of a web page or other data. 
* To minimize the negative effects of caching, it's important to manage cache misses effectively. Cache misses introduce latency that would not be present without caching. So it's important to keep them low compared to cache hits to maximize a cache's benefits. If cache misses are not well managed, caching system can become nothing more than overhead.

## FIFO

![FIFO](https://user-images.githubusercontent.com/29953421/232759507-e44851de-0678-4727-9f92-4086e7ee0b34.png)

The feature of expiration time is added here.

```java
public class FIFOCache {
    private final Map CACHE = new LinkedHashMap<>();
    private final TreeMap EXPIRED = new TreeMap<>();
    private final int capacity;

    public FIFOCache(int capacity) {
        this.capacity = capacity;
    }

    public Object get(String key) {
        Value value = CACHE.get(key);
        
        if (value == null)
            return null;
        
        long expired = value.expired;
        long now = System.nanoTime();
        
        if (expired > 0 && expired <= now) {
            CACHE.remove(key);
            EXPIRED.remove(expired);
            return null;
        }
        
        return value.value;
    }

    public void put(String key,Object value) {
        put(key,value,-1);
    }


    public void put(String key,Object value,int seconds) {
        if (capacity < CACHE.size()) {
            long now = System.nanoTime();
            Iterator iterator = EXPIRED.keySet().iterator();
            
            while (iterator.hasNext()) {
                long _key = iterator.next();
                
                if (_key > now) {
                    break;
                }
                
                String _value = EXPIRED.get(_key);
                CACHE.remove(_value);
                iterator.remove();
            }
        }

        if (capacity < CACHE.size()) {
            Iterator iterator = CACHE.keySet().iterator();
            while (iterator.hasNext() && capacity < CACHE.size()) {
                String _key = iterator.next();
                Value _value = CACHE.get(_key);
                long expired = _value.expired;

                if (expired > 0) {
                    EXPIRED.remove(expired);
                }
                
                iterator.remove();
            }
        }
        
        Value current = CACHE.remove(key);
        
        if (current != null && current.expired > 0)
            EXPIRED.remove(current.expired);
            
        if (seconds > 0) {
            long expireTime = expiredTime(seconds);
            EXPIRED.put(expireTime,key);
            CACHE.put(key,new Value(expireTime,value));
        } else {
            CACHE.put(key,new Value(-1,value));
        }
    }

    private long expiredTime(int expired) {
        return System.nanoTime() + TimeUnit.SECONDS.toNanos(expired);
    }


    public void remove(String key) {
        Value value = CACHE.remove(key);
        
        if(value == null) return;
        
        long expired = value.expired;
        
        if (expired > 0) EXPIRED.remove(expired);
    }


    class Value {
        long expired;
        Object value;
        
        Value(long expired,Object value) {
            this.expired = expired;
            this.value = value;
        }
    }
}
```

## LRU

The Least Recently Used (LRU) cache is a caching strategy that discards the least recently used items first to make room for new elements when the cache is full. It organizes items in the order of their use, allowing us to easily identify items that have not been used for a long time. This strategy is useful for optimizing the use of limited cache space and improving the performance of caching systems.

So our goal is to design a data structure that follows the constraints of a `Least Recently Used (LRU) cache`. We need to implement LRUCache class with the following operations:

* `LRUCache(int capacity)`: Initialize LRU cache with positive size capacity.
* `int get(int key)`:  Return the value of key if key exists, otherwise, return -1.
* `void put(int key, int value)`:  Update the value of key if key exists. Otherwise, add key-value pair to the cache. If number of keys exceeds the capacity of lru cache,evict the least recently used key.

We want the following specifications from our LRU cache:

* Access time for any item should be O(1).
* Time required to get the least recently used element should be O(1).
* Time required to put any item should be O(1).
* The space required should be O(n).

### Example

![LRU Cache](https://user-images.githubusercontent.com/29953421/232515468-c2dc1ae0-3799-4746-b3d1-465cd35642d1.png)

Suppose we have five elements in the main memory, A1 to A5. And let the size of our cache be 3.

![LRU Cache](https://user-images.githubusercontent.com/29953421/232506000-46a1e5f5-638c-406d-a93a-6f8c42cc42fd.gif)

Initially, the cache is empty, and all the elements are stored in memory. We want to get A1 first. We get the value of A1 from memory and store it in the cache.

Next, we want to get A2. A2 gets stored at the topmost level, and A1 is moved down as it is no longer the most recently used element.

Next, we want to get A3.

Now suppose we want to get A2 again. Instead of getting this from memory, we can get this from our cache. Notice that the position of A2 is at the top again, as A2 is the most recently used element now.

Now we want to get A4. We have to get it from memory. But where will we store it in our cache? We have to remove some elements so that we can keep A4. So, we remove the least recently used element, A1, in this case.

Since our cache can store only three elements, we need to discard the least recently used element from our cache.

Before designing the implementation of the LRU cache, we will look at the need for a cache. Generally, retrieving data from a computer’s memory is an expensive task. A high-speed memory known as cache memory is used to avoid accessing data from memory repeatedly. A cache holds frequently requested data and instructions to be immediately available to the CPU. Thus, cache memory reduces the average time for accessing data from the main memory.

The cache memory size is generally much smaller than the main memory. So we cannot fit everything from the main memory into the cache. There are different ways of handling this; LRU cache is one such way. The main idea of the LRU cache is to store the `n` recently accessed elements (assume that the size of the cache is n).

### Doubly Linked List

#### Idea

![Hash map and doubly linked list](https://user-images.githubusercontent.com/29953421/232525149-f1e2d981-85d0-4edf-b469-a383a91b7e95.png)

To implement a Least Recently Used (LRU) cache that meets our requirements, we need to use a combination of a doubly-linked list and a hash map. The doubly-linked list allows us to store the elements in a specific order (with the least recently used element at the bottom) and move any element to the top in constant time. However, accessing an element in the doubly-linked list would take O(n) time. To address this, we use a hash map to map the elements to doubly-linked list nodes, allowing us to access an element in the doubly-linked list in O(1) time.

When inserting new data into the cache, we insert it into the head of the linked list and record it in the map. After each cache hit, we move the accessed data (nodes) to the head of the linked list. When the linked list is full, we discard the tail of the linked list and delete the corresponding map key to make room for the new element.

#### Steps

To access and update an element in the LRU cache implemented with a doubly-linked list and a hash map, we need to follow these steps:

1. Look up the element in hash map.
2. If the element is present in the hash map, it is stored in our cache and we do not need to retrieve it from memory (This is known as a cache hit). To mark the element as the most recently used, we retrieve its corresponding linked list node from the hash map and move it to the top of the list.
3. If the element is not present in the hash map, it is not stored in our cache and we need to retrieve its value from memory. This is known as a cache miss.
4. To make room for the new element, we may need to remove the least recently used element from the cache. This will be the last node of the linked list.
5. We delete this element by removing the last node from the linked list and removing it from the hash map.
6. Then, we create a new node for the element and insert it at the top of the cache (i.e. the head of the linked list).
7. We also record the element in the hash map.

If we follow all these steps, we can update our cache in O(1) time as all these steps take O(1) time. Following is the implementation code of the LRU-cache.

#### Code

```java
import java.util.Hashtable;

public class LRUCache {
  class Node {
    int key;
    int value;
    Node pre;
    Node post;
}

  private Hashtable<Integer, Node> cache = new Hashtable<Integer, Node>();
  private int count;
  private int capacity;
  private Node head, tail;

  // Add the new node right after head
  private void addNode(Node node) {
    node.pre = head;
    node.post = head.post;

    head.post.pre = node;
    head.post = node;
  }

  // Remove an existing node from the linked list
  private void removeNode(Node node) {
    Node pre = node.pre;
    Node post = node.post;

    pre.post = post;
    post.pre = pre;
  }

  // Move node in between to the head
  private void moveToHead(Node node) {
    this.removeNode(node);
    this.addNode(node);
  }

  // Pop the current tail
  private Node popTail() {
    Node res = tail.pre;
    this.removeNode(res);
    return res;
  }

  public LRUCache(int capacity) {
    this.count = 0;
    this.capacity = capacity;

    head = new Node();
    head.pre = null;

    tail = new Node();
    tail.post = null;

    head.post = tail
    tail.pre = head;
  }

  public int get(int key) {
    Node node = cache.get(key);

    if (node == null) {
        return -1;
    }

    this.moveToHead(node);
    return node.value;
  }

  public void put(int key, int value) {
    Node node = cache.get(key);

    if (node == null) {
      Node newNode = new Node();
      newNode.key = key;
      newNode.value = value;

      this.cache.put(key, newNode);
      this.addNode(newNode);

      ++count;

      if (count > capacity) {
        Node tail = this.popTail();
        this.cache.remove(tail.key);
        --count;
      }
    } else {
      // Update the value;
      node.value = value;
      this.moveToHead(node);
    }
  }
}
```

### LInkedHashMap

We can also use Java's LinkedHashMap to achieve it with very simple code.

```java
import java.util.LinkedHashMap;
import java.util.Map;

public LRUCache<K, V> extends LinkedHashMap<K, V> {
  private int cacheSize;

  public LRUCache(int cacheSize) {
    super(16, 0.75, true);
    this.cacheSize = cacheSize;
  }

  protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
    return size() >= cacheSize;
  }
}
```

### Advantages

* Fast access: The cache stores items in the order of most recently used to least recently used, allowing us to access both the least recently used element and the most recently used element in O(1) time.
* Fast updates: We can find any element in the cache in O(1) time, so updating the cache also takes O(1) time.

### Disadvantages

* Space complexity: To implement the LRU cache, we need to use both a linked list and a hash map, each of which takes O(n) space.

## LFU

Least Frequently Used is a cache algorithm used to manage memory within a computer. In this method, system keeps track of number of times a block is referenced in memory. The system removes the item with the lowest reference frequency when the cache is full.

Our goal is to design a data structure that follows the constraints of a Least Frequently Used(LFU) cache. Our LFU cache should support the following operations:

* `LFUCache(int capacity)`: Initialises the object with the capacity of the data structure.
* `int get(int key)`: Returns the value of the key if the key exists in the cache; otherwise, returns -1.
* `void put(int key, int value)`: Update the value of the key if present or insert the key if not already present. When the cache reaches its capacity, it should invalidate and remove the least frequently used key before inserting a new item. If there is a tie, i.e. two or more keys with the same frequency, the least recently used key would be invalidated.

The frequency for a key in the cache is incremented when either a get or put operation is called on it. The operations get and put must each run in O(1) average time complexity.

### Map

First, we will implement the insert and access operations in O(1) time. We need two maps to achieve this, one to store the key-value pairs and the second one to store counts/frequency of access.

![LFU Cache Map1](https://user-images.githubusercontent.com/29953421/232546210-c6ff97ee-c66a-4cd0-87b4-778ecdc4b60c.png)

```java
public class LFUCache {
  private Map<Integer, Integer> valueMap = new HashMap<>();
  private Map<Integer, Integer> frequencyMap = new HashMap<>();
  private final int size;
  public LFUCache(int capacity) {
    size = capacity
  }

  public int get(int key) {
    if (valueMap.containsKey(key) == false)
      return -1;
    frequencyMap.put(key, frequencyMap.get(key) + 1);
    return valueMap.get(key);
  }

  public void put(int key, int value) {
    if (valueMap.containsKey(key) == false) {
      valueMap.put(key, value);
      frequencyMap.put(key, 1);
    } else {
      valueMap.put(key, value);
      frequencyMap.put(key, frequencyMap.get(key) + 1);
    }
  }
}
```

Now in the above code, we need to implement the code for the eviction strategy. When the map size reaches the max capacity, we need to find the item with the lowest frequency count. In our current implementation, we have to iterate through all the values of the frequencyMap and find the lowest count and remove the corresponding key from both the maps. This takes O(n) time.

Also, if multiple keys have the same frequency count, we cannot find the least recently used key with our current implementation as HashMap does not store the insertion order. To handle this, we add one more data structure, a sorted map with the key as the frequency and value as a list of elements with the same frequency.

![LFU Cache Map2](https://user-images.githubusercontent.com/29953421/232551909-22ee34d2-52da-4ac1-ad64-d9e20f197c1c.png)

Now, new items can be added to the end of the list with frequency 1. Since the map stores the frequencies in sorted order, we can find the list with the lowest frequency in O(1) time. Also, we can delete the list’s first item (of lowest frequency) since that will be the least recently used in O(1) time.

### Singly Linked List

```java
public class LFUCache {
  private Map<Integer, Integer> valueMap = new HashMap<>();
  private Map<Integer, Integer> countMap = new HashMap<>();
  private TreeMap<Integer, List<Integer>> frequencyMap = new TreeMap<>();
  private final int size;

  public LFUCache(int capacity) {
    size = capacity
  }

  public int get(int key) {
    if (valueMap.containsKey(key) == false || size == 0)
      return -1;

    // Remove element from current frquency list and move it to the next containsKey.
    // Not O(1).
    int frequency = countMap.get(key);
    frequencyMap.get(frequency).remove(new Integer(key));

    // Remove frequency from map if list is empty.
    if (frequencyMap.get(frequency).size() == 0)
      frequencyMap.remove(frequency);

    frequencyMap.computeIfAbsent(frequency + 1, k -> new LinkedList<>()).add(key);
    countMap.put(key, frequency + 1);
    return valueMap.get(key);
  }

  public void put(int key, int value) {
    if (valueMap.containsKey(key) == false && size > 0) {
      if (valueMap.size() == size) {
        // Remove the first element from the list.
        // Element with minimum frequency.
        lowestCount = frequencyMap.firstKey();
        int keyToDelete = frequencyMap.get(lowestCount).remove(0);

        // Remove frequency from map if list is empty.
        if (frequencyMap.get(lowestCount).size() == 0)
          frequencyMap.remove(lowestCount);

        valueMap.remove(keyToDelete);
        countMap.remove(keyToDelete);
      }

      valueMap.put(key, value);
      countMap.put(key, 1);
      frequencyMap.computeIfAbsent(1, k -> new LinkedList<>()).add(key);
    } else if (size > 0) {
      // Update value;
      valueMap.put(key, value);
      // Update count and frequency map;
      int frequency = countMap.get(key);
      frequencyMap.get(frequency).remove(new Integer(key));

      // Remove frequency from map if list is empty.
      if (frequencyMap.get(frequency).size() == 0)
        frequencyMap.remove(frequency);

      frequencyMap.computeIfAbsent(frequency + 1, k -> new LinkedList<>()).add(key);
      countMap.put(key, frequency + 1);
    }
  }
} 
```

Thus, both insert and delete operations are O(1), i.e. constant-time operations.

While solving the eviction problem, we have increased the access operation time to O(n). All of the item-keys sharing the same frequency are in a list. Now, if one of these items is accessed, we need to move it to the list of the following frequency. We will have to iterate through the list first to find the item, which in worst-case will take O(n) operations.

We somehow need to access that item directly in the list without iteration to solve this problem. If we can do this, we can delete this item in O(1) time from the current frequency list and move it at the end of the list of the following frequency list in O(1) time.

For this, we need a doubly linked list. We will create a node that stores an item’s key, value, and position in the list. We will convert the list to a doubly-linked list.

![LFUCache Using Doubly Linked List](https://user-images.githubusercontent.com/29953421/232691660-2dee5121-a5e7-4c79-900a-d461463a917a.png)

### Doubly Linked List

```java
public class LFUCache {
  private Map<Integer, Node> valueMap = new HashMap<>();
  private Map<Integer, Integer> countMap = new HashMap<>();
  private TreeMap<Integer, DoubleLinkedList> frequencyMap = new TreeMap<>();
  private final int size;

  public LFUCache(int n) {
    size = n
  }

  public int get(int key) {
    if (!valueMap.containsKey(key) || size == 0)
      return -1;

    // Remove element from current frequency list and move it to the next one in O(1) time.
    Node nodeToDelete = valueMap.get(key);
    Node node = new Node(key, nodeToDelete.value());
    int frequency = countMap.get(key);
    frequencyMap.get(frequency).remove(nodeToDelete);
    removeIfListEmpty(frequency);
    valueMap.remove(key);
    countMap.remove(key);
    valueMap.put(key, node);
    countMap.put(key, frequency + 1);
    frequencyMap.computeIfAbsent(frequency + 1, k -> new DoubleLinkedList()).add(node);
    return valueMap.get(key).value;
  }

  public void put(int key, int value) {
    if (!valueMap.containsKey(key) && size > 0) {
      Node node = new Node(key, value);

      if (valueMap.size() == size) {
        // Remove the first node(LRU) from the list the of smallest frequency(LFU).
        int lowestCount = frequencyMap.firstKey();
        Node nodeToDelete = frequencyMap.get(lowestCount).head();
        frequencyMap.get(lowestCount).remove(nodeToDelete);
        removeIfListEmpty(lowestCount);

        int keyToDelete = nodeToDelete.key();
        valueMap.remove(keyToDelete);
        countMap.remove(keyToDelete);
      }
      frequencyMap.computeIfAbsent(1, k -> new DoubleLinkedList()).add(node);
      valueMap.put(key, node);
      countMap.put(key, 1);
    } else if (size > 0) {
      Node node = new Node(key, value);
      Node nodeToDelete = valueMap.get(key);
      int frequency = countMap.get(key);
      frequencyMap.get(frequency).remove(nodeToDelete);
      removeIfListEmpty(frequency);
      valueMap.remove(key);
      countMap.remove(key);
      valueMap.put(key, node);
      countMap.put(key, frequency + 1);
      frequencyMap.computeIfAbsent(frequency + 1, k -> new DoubleLinkedList()).add(node);
    }
  }

  private void removeIfListEmpty(int frequency) {
    if (frequencyMap.get(frequency).len() == 0)
      frequencyMap.remove(frequency)
  }

  private class Node {
    private int key;
    private int value;
    Node next;
    Node prev;

    public Node(int key, int value) {
      this.key = key;
      this.value = value;
    }

    public int key() {
      return key;
    }

    public int value() {
      return value;
    }
  }

  private class DoubleLinkedList {
    private int n;
    private Node head;
    private Node tail;

    public void add(Node node) {
      if (node.next == null) tail = node.prev;
      else node.next.prev = node.prev;

      if (node.prev == null) head = node.next;
      else node.prev.next = node.next;

      n--;
    }

    public Node head() {
      return head;
    }

    public int len() {
      return n;
    }
  }
}
```

### Real-World Application

Consider a caching network proxy application for the HTTP protocol. This proxy typically sits between the internet and the user or a set of users. It ensures that all the users can access the internet and enables sharing of all the shareable resources for optimum network utilisation and improved responsiveness. Such a caching proxy should maximize the amount of data it can cache in the limited amount of storage or memory at its disposal. Typically, many static resources such as images, CSS style sheets, and javascript code can quickly be cached for a reasonably long time before newer versions replace them. These static resources are included in pretty much every page, so it is most beneficial to cache them since pretty much every request will require them. Furthermore, since a network proxy must serve thousands of requests per second, the overhead needed to do so should be kept to a minimum.

It should evict only those resources that are not used very frequently to that effect. Hence, the frequently used resources should be kept at the expense of the not so frequently used ones since the former has proved helpful over a while. Thus, these caching proxies can employ the LFU cache replacement strategy to evict the least frequently used items in its cache when there is a lack of memory. LRU cache might also be an appropriate strategy here, but it would fail when the request pattern is such that all requested items do not fit into the cache and the items are requested in a round-robin fashion. In the case of LRU, items will constantly enter and leave the cache, with no user request ever hitting the cache. Under the same conditions, however, the LFU algorithm will perform much better, with most cached items resulting in a cache hit.