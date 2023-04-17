# Caching



## FIFO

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

