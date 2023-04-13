# Introduction

Bloom filter is a probabilistic data structure, similar to a set. It is often used to quickly verify whether a member "may exist" or "absolutely does not exist" in the container, that is, there may be false positives, but there will never be false negatives.

Its advantages are:

* Similar to sets, the existence of members can be verified in O(1) time complexity while requiring relatively little storage space.
* On top of that, storing one million elements with a 0.1% error rate requires only 1.71 MiB.
* A probabilistic data structure that is very easy to implement, requiring only multiple hashes.

It has the following disadvantages:

* The classic Bloom filter container has a fixed size (fixed-size), and cannot dynamically adjust the storage space.
* It can give false positive answers: returns are present when they don't, and the error rises with larger numbers.
* It does not store member data itself, and requires an additional data storage solution.
* It can only add members, but not remove members (resolved by transforming).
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


