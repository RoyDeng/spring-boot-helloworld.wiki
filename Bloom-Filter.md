# Introduction

Bloom filter is a probabilistic data structure, similar to a set. It is often used to quickly verify whether a member "may exist" or "absolutely does not exist" in the container, that is, there may be false positives, but there will never be false negatives.

![Bloom Filter](https://user-images.githubusercontent.com/29953421/232785522-670e809a-4e2f-4162-a696-e8a7f7399e01.png)

Its advantages are:

* Similar to sets, the existence of members can be verified in O(1) time complexity while requiring relatively little storage space.
* On top of that, [storing one million elements with a 0.1% error rate requires only 1.71 MiB](https://hur.st/bloomfilter/?n=1M&p=0.001&m=&k=).
* A probabilistic data structure that is very easy to implement, requiring only multiple hashes.

It has the following disadvantages:

* The classic Bloom filter container has a fixed size (fixed-size), and cannot dynamically adjust the storage space.
* It can give false positive answers: returns are present when they don't, and the error rises with larger numbers.
* It does not store member data itself, and requires an additional data storage solution.
* It can only add members, but not remove members (resolved by [deformation](#Deformation)).
* If the input data set itself is discrete and close to random access, CPU cache cannot be fully utilized.
* On top of that, it is not conducive to external storage devices that extend beyond memory because of random access.

Its common application scenarios are:

* The database uses the it to reduce the IO overhead of actually accessing the disk.
* The Chromium browser verifies a large number of malicious links.
* Medium avoids recommending articles that have already been recommended.

# Concept

It consists of the following two parts:

* A bit array of m bits.
* k different hash functions.

The classic model acts as a container that approximates a collection, providing the following two operations:

* Added: When adding a new value, k hash functions are used to generate k hash values, which represent the index positions in the bit array, and then the bits in k positions are flipped to 1.
* Query: K hash values ​​are also generated through k hash functions as the index position of the bit array. If all bits are 1, it means that the value exists.

![Bloom Filter](https://user-images.githubusercontent.com/29953421/231816075-ac2e9c1f-f5fa-43f7-a57d-26790966f813.png)

```
The figure above shows that w is not in the {x,y,z} set, because the hash result of w has a bit of 0.
```

You might start thinking:

How many bits are needed to store one million elements?
What is the chance of a false positive? Can it be adjusted?
How many hash functions are needed?
Can the same hash function be reused?
Answering these questions requires two known conditions:

How much n is expected to be stored
 elements into the container.
Tolerable false positive probability ϵ
, that is, the container does not contain the element, but the test returns its presence (all hash bits are 1).
Then the optimal length of the bit array can be obtained as m bit, m for:

![Formula 1](https://user-images.githubusercontent.com/29953421/232207512-cdf26da1-c5ac-48d6-a664-23cf44310bb0.png)

However, under known conditions, the required number of hash functions k for:

![Formula 2](https://user-images.githubusercontent.com/29953421/232207567-84b716c9-05bf-42ca-9b2b-682073865060.png)

Of course, these formulas did not appear out of thin air. If you are interested, you can read the mathematics on [Wikipedia](https://en.wikipedia.org/wiki/Bloom_filter#Optimal_number_of_hash_functions) and this [detailed derivation](https://sagi.io/bloom-filters-for-the-perplexed/#false-positive-probability-and-formulae). However, it should also be noted that the assumption of Bloom filter is that "each hash function is independent", but whether the bits are independent That's up for [discussion](https://gopiandcode.uk/logs/log-bloomfilters-debunked.html#org7b3d391), which opens up other questions by the way, can the same hash function be reused?

The answer is yes. This "[Less Hashing, Same Performance: Building a Better Bloom Filter](https://www.eecs.harvard.edu/~michaelm/postscripts/rsa2008.pdf)" mentions that, without sacrificing the asymptotic false positive probability, two different hash functions h1(x) and h2(x), with the following formula, multiple hash functions can be simulated:

```
gi(x)=h1(x)+ih2(x)
```

## Insert an Item

![Empty Bloom Filter](https://user-images.githubusercontent.com/29953421/232826394-1983b89f-da7e-420d-a1f1-c86feb265406.png)

In order to add an element, we need to pass it through k hash functions. Bits are set at the index of the hashes in array. For example, we want to add the word "coding". After passing it through three hash functions, we get the following results.

* h1("coding") = 125
* h2("coding") = 67
* h3("coding") = 19

![Inserting an item to the bloom filter](https://user-images.githubusercontent.com/29953421/232817104-ee349a7c-2e4c-466e-9dc7-603ca487b624.png)

## Testing Membership of an Item

If we want to test the membership of an element, we need to pass it through same hash functions. If bits are already set for all these indexes, then this element might exist in the set. However, even if one index is not set, we are sure that this element is not present in the set.

![Testing membership of an item in Bloom filter1](https://user-images.githubusercontent.com/29953421/232820357-d89beced-4322-4e2b-916f-599ac9c3e195.png)

Let’s say we want to check the membership of "cat" in our set. Furthermore, we have already added two elements, "coding" and "music", to our set.

* Coding has the hash output {125, 67, 19} from the three hash functions, and as discussed above, the indexes {5, 7, 9} are set to 1.
* Music has the hash output {290, 145, 2} and the indexes {0, 2, 5} are set to 1.

![Testing membership of an item in Bloom filter2](https://user-images.githubusercontent.com/29953421/232821585-1b9330f0-151a-499e-9a75-9ac3063c7b00.png)

We pass "cat" through the same hash functions and get the following results.

* h1("cat") = 233
* h2("cat") = 155
* h3("cat") = 9

So we check if the indexes {3, 5, 9} are all set to 1. As we can see, even though indexes 5 and 9 are set to 1, 3 is not. Thus we can conclude with 100% certainty that “cat” is not present in the set.

Now let’s say we want to check existence of “gaming” in our set. We pass it through same hash functions and get the following results.

* h1("gaming") = 235
* h2("gaming") = 60
* h3("gaming") = 22

We check if the indexes {0, 2, 5} are all set to 1. We can see that all of these indexes are set to 1. However, we know that “gaming” is not present in the set. So this is a false positive. Can we predict the probability of these false positives? Yes, and it is explained below.

Let n = number of elements, m = length of the bloom filter, k = number of hash functions.

Assume that the hash function selects each index with equal probability. The probability that a particular bit is not set to 1 by a specific hash function during the insertion of an element is 1-(1/m). If we pass this element through k hash functions, the probability that the bit is not set to 1 by any of the hash functions is (1 -(1/m))^k. After inserting inserted n elements, the probability that a particular bit is still 0 is (1 -(1/m))^(kn). Therefore the probability that it is one is 1 - (1 -(1/m))^(kn).

Here we want to test the membership of an element in the set. So each of the k array positions computed by the hash functions is 1 with a probability 1 -(1- (1/m))^(kn). The probability of all of them being 1, which would result in a false positive, is (1 -(1 -(1/m))^(kn))^k. This is also known as the error rate.

As we can see, if m tends to infinity, the error rate tends to zero. Another way to avoid a high false-positive rate is to use multiple hash functions.

# Implementation

Create a BitSet of m bits, first initialize all bits to 0, and then choose k different hash functions. The hash result of the i-th hash function on the string str is recorded as h(i, str), and the range of h(i, str) is 0 to m-1.

* Add the string: First of all, the process of recording the string str into the BitSet: For the string str, calculate h(1, str), h(2, str)... h(k , str). Then set bit h(1, str), h(2, str)... h(k, str) of the BitSet to 1.

![BitSet](https://user-images.githubusercontent.com/29953421/232231014-b25e47b5-dc17-4397-abba-2647ac693ac4.png)

In this way, the string str is mapped to k binary bits in the BitSet.

* Check if the string exists: For the string str, calculate h(1, str), h(2, str) ... h(k, str) respectively. Then check whether the bits h(1, str), h(2, str) ... h(k, str) of the BitSet are 1, if any of them is not 1, it can be determined that str must not have been recorded. If all bits are 1, the string str is considered to exist. If the Bits corresponding to a string are not all 1, it is certain that the string has not been recorded by Bloom Filter. This is obvious, because the string has been recorded, and its corresponding binary bits must all be set to 1.

## Code

```java
import java.util.BitSet;

public class BloomFilter {
    private static final int DEFAULT_SIZE = 1 << 25;
    private static final int[] seeds = new int[]{ 5, 7, 11, 13, 31, 37, 61 };
    private BitSet bits = new BitSet(DEFAULT_SIZE);
    private SimpleHash[] func = new SimpleHash[seeds.length];
 
    public BloomFilter() {
        for (int i = 0; i < seeds.length; i++) {
            func[i] = new SimpleHash(DEFAULT_SIZE, seeds[i]);
        }
    }

    public void add(String value) {
        for (SimpleHash f : func) {
            bits.set(f.hash(value), true);
        }
    }

    public boolean contains(String value) {
        if (value == null) {
            return false;
        }
        boolean ret = true;
        for (SimpleHash f : func) {
            ret = ret && bits.get(f.hash(value));
        }
        return ret;
    }

    public static class SimpleHash {
        private int cap;
        private int seed;
 
        public SimpleHash(int cap, int seed) {
            this.cap = cap;
            this.seed = seed;
        }

        public int hash(String value) {
            int result = 0;
            int len = value.length();
            for (int i = 0; i < len; i++) {
                result = seed * result + value.charAt(i);
            }
            return (cap - 1) & result;
        }
    }
}
```

# Visualization

![Visualization](https://user-images.githubusercontent.com/29953421/232826690-35d59596-2808-41e5-905e-8e61bb6c5f9b.png)

# Efficacy

| Notation | Description                                               |
|----------|-----------------------------------------------------------|
| n        | Expected to store n elements into the container.          |
| m        | Use a bit array of m bits to store.                       |
| k        | There is k hash function to calculate the index position. |
| ϵ        | Probability of false positive error ϵ.                    |

Unlike the common container data structure, the complexity is decoupled from the number of n elements, but related to k and m:

|  Operation  | Time complexity |
|:-----------:|:---------------:|
| insert(v)   | O(k)            |
| contains(v) | O(k)            |

The storage space complexity is O(m).

Adding and searching for an element requires hashing k times, so it is obvious that the time complexity is O(k). However, k is usually a very small number relative to m and n, such as [storing one million under a 0.1% error rate The element requires only 1.71 MiB and 7 hash functions](https://hur.st/bloomfilter/?n=1M&p=0.001&m=&k=), which is not wrong in practice as O(1).

As for the space complexity, since the bit array of m bits must be configured in advance, even if the new element n>m, no new bits will be added, so the space usage is O(m) bits. In practice, when n grows to be close to m, the probability of false positives will increase greatly, making it unusable, so a Bloom filter deformation that can dynamically adjust the storage space is required.

# Deformation

The classic is easy to implement and lasts for a long time, but there is still a lot of room for improvement:

* Data locality is not good enough: the underlying storage of Bloom filter is [random access](https://en.wikipedia.org/wiki/Random_access) of bit array, which is not in line with the cache line usage posture of modern CPU architecture. The Cloudflare tech blog post [When Bloom filters don’t bloom](https://blog.cloudflare.com/when-bloom-filters-dont-bloom/) brings up this issue in a humorous way and is worth a read.
* Too many times of hashing: each new query operation of Bloom filter requires hashing k times, even if double hashing is used, it still needs to be hashed twice, which is more than other similar data structures.
* The size of the bit array is fixed: the size of the Bloom filter container is fixed. After giving you the expected number of elements, the storage space cannot be dynamically adjusted.
* Higher bits per entry: In terms of data structures with similar functions, in order to maintain a certain false positive probability in terms of space utilization, the Bloom filter requires a relatively high number of bits per element, requiring 1.44log21ϵ bits.

Here are several filters that try to solve the above problems, and you can also go to [Wikipedia](https://en.wikipedia.org/wiki/Bloom_filter#Extensions_and_applications) to see other introductions of more variants.

## [Counting Bloom Filter](https://en.wikipedia.org/wiki/Counting_Bloom_filter)

The reason why the classic model cannot delete elements is because there is no record of which elements are added/deleted, and the counting bloom filter, as the name implies, originally uses one bit to store 0/1 information, and it is extended to multi-bit for convenient storage of counting. With the addition and deletion information of individual elements, Bloom filter can implement "delete elements". Search whether a counting bloom filter has more than n times of x, the answer is similar to the bloom filter is "there may be more than n times of x" or "x is definitely not more than n times". In fact, the counting bloom filter can be regarded as a generalized form of the bloom filter, and the classic version can be regarded as a specialization that only counts once.

However, the disadvantage of counting bloom filter is that it requires a lot of space. It depends on how many bits are used for counting. For example, 4 bits are commonly used for counting, which is four times the space consumption of the classic model.

## [Scalable Bloom Filter](https://gsd.di.uminho.pt/members/cbm/ps/dbloom.pdf)

The characteristic of Scalable Bloom Filter is that it dynamically adapts to the size of the space, and does not need to know the number of elements expected to be stored in advance.

Its characteristics are: dynamically adapt to the size of the space, without knowing the number of elements expected to be stored in advance.

The implementation of the Scalable bloom filter is quite violent. It is composed of one or more classic models. If a filter is full (more than the fill ratio), a new filter will be added. All new additions will be made on this new filter. Until it is also full, it can be regarded as a recursive data structure.

As for the query, this is where the scalable bloom filter is relatively weak. The query will start from the first filter, and if it can’t find it, go to the next filter, and if it finds it, there will be no next filter. If the number of filters is l, the time complexity of the query changes from O(k) to O(k⋅l).

In addition to the initialization size and false positive probability rate, scalable bloom Filter provides setting growth rate and false positive error compaction rate:

* Growth factor s: The growth rate of each newly added filter space size. The rule of thumb in the paper shows that the expected small growth trend is selected as s=2, and the effect of s=4 is good if there is a large growth trend.
* Error compression rate r: Each new filter will obtain a more compact upper limit of the false positive probability in a proportional series. Since it is a proportional series, it will be smaller than the original probability when approaching the limit, which keeps the overall false positive probability. The paper demonstrates that 0.8 to 0.9 has the best average space utilization at expected large growth rates for elements.

## [Quotient Filter](http://vldb.org/pvldb/vol5/p1627_michaelabender_vldb2012.pdf)

It uses the hash table as the underlying storage container to do AMQ for set member detection. In order to save space usage, the hash table of the quotient filter only stores partial-key, commonly known as fingerprint. The short space usage of the fingerprint key is low, and the side effect is that it is easier to collide , which means that hash collision needs to be handled more effectively.

Generally speaking, there are two types of methods for dealing with hash collisions: separate chaining and open addressping, and the quotient filter chooses another tricky method: using the linear probing method in open addressing to store additional information for each slot, so that we can identify collisions The elements of are in the same bucket under the same fingerprint. In other words, the extra information is "simulating separate chaining through linear probing".

Back to the fingerprint, the Quotient filter does not actually store the fingerprint directly, but further splits the fingerprint f into a quotient f_q and a remainder f_r, the quotient is used as the index position, and the remainder is the actual stored value. Through the quotient and the remainder, the original fingerprint can be reconstructed and pushed back. There is no need to store complete fingerprints, which again reduces space usage.

A brief summary of the characteristics of the quotient filter:

* Use linear probing to solve hash collisions, good data locality, and cache friendly.
* With additional storage information, it can support delete, merge, and adjust space without rebuilding or rehash filter.
* Combining the above two points, it is very suitable for LSM-tree and other scenarios that need to access SSDs, greatly reducing I/O.
* Throughput is greatly affected by the hash table load factor.
* Space usage is still 10% to 25% more than classic Bloom filters.

![Quotient Filter](https://user-images.githubusercontent.com/29953421/232226526-c302c062-76f8-4f7b-aef5-43ecca6fadd6.png)

```
Quotient filter and its equivalent open addressing hash map.
```

## [Cuckoo Filter](https://www.cs.cmu.edu/~dga/papers/cuckoo-conext2014.pdf)

It is a method to solve the hash collision. By calculating two hash functions at a time, two index positions are generated. If there is a vacancy in one of the positions, the vacancy will be inserted. If there is no vacancy, one will be kicked out at random, and the kicked out will be found again. A scapegoat, until all have positions, or the number of kicks is greater than a certain value, then stop. This behavior is very similar to the biological habit of the cuckoo dove occupying the magpie's nest, hence the name.

Cuckoo filter uses the hash table as the underlying storage container to perform AMQ (Approximate Membership Query) for set member detection. It is related to cuckoo because it uses Cuckoo hashing to solve hash collisions to increase space usage (up to 95% occupancy). The hash table of the Cuckoo filter is the same as the Quotient filter, in order to reduce the space usage, only the partial-key is stored.

Storing fingerprints makes the keys shorter and easier to collide, which also means that in case of collisions, there is no way to find the Cuckoo hashing corresponding to another position through the original key hashing again, but Cuckoo filter cleverly uses XOR's identity x⊕x=0 to solve the problem, double Here is the hashing formula:

```
h1(x)=hash(x)
h2(x)=h1(x)⊕hash(fingerprint(x))
```

In this way, h1(x) can be obtained through XOR of h2(x) and fingerprint, and the formula can be generalized as:

```
j=i⊕hash(fingerprint(x))
```

Among them, j and i are the values ​​of the same element after passing through any of the two hash functions. It’s amazing!

The characteristics of Cuckoo filter are:

* Support dynamic addition and deletion of arity.
* It is easier to implement than other filter variants (such as Quotient filter), if you know Cuckoo hashing.
* The query performance is better than the classic model, and the bits per item is also relatively low ((log21ϵ+2)/α, α is the load factor of the hash table, usually 95.5%).
* The disadvantage is that "an element must be added first before the element can be deleted from the filter", but this is a common problem of all filters that support deletion, otherwise false positives will occur.

![Cuckoo Filter](https://user-images.githubusercontent.com/29953421/232226946-073110b3-5ed1-461d-bb3c-d125730ca745.png)
