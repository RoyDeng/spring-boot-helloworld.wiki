# Database Transaction

Databases are known for processing millions of concurrent requests per second. In many cases, these requests touch the same item in the database. Imagine, for instance, that you are trying to purchase a limited supply of your favorite game on an online e-commerce site. Suppose everyone in the online store puts the game in their carts at the same time and proceed to checkout. In that case, the remaining inventory needs to be calculated accurately — neither over nor under. Typically, a database transaction is used in such scenarios. `So, what is a database transaction?`

In short, a database transaction is a sequence of multiple operations performed on a database, and all served as a single logical unit of work — taking place wholly or not at all. In other words, there’s never a case that only half of the operations are performed and the results saved. When a database transaction is in flight, the database state may be temporarily inconsistent, but when the transaction is committed or ends, the changes are applied.

To explain the concept of a database transaction, let us use a typical example of transferring money between Account A and Account B. Let’s say you want to move 5 dollars from Account A to Account B. This action can be broken down into the following simple operations:

1. Create a record to transfer 5 dollars from Account A to Account B. This is typically called the begin of a database transaction.
2. Read the balance from Account A.
3. Subtract 5 dollars from the balance of Account A.
4. Read the balance from Account B.
5. Add 5 dollars credit to Account B.

Now, if your database is running this transaction as one whole atomic unit, and the system fails due to a power outage, the transaction can be undone, reverting your database to its original state. Typically, a term like rollback refers to the process that undoes any changes made by the transaction, and the term commit is used to refer to a permanent change made by the transaction.

## How do they work?

Before we learn about how database transactions work, let’s explore why they are needed in the first place.

1. System failures are inevitable, and in these cases, a transaction provides a way to ensure that the outcome is reliable and consistent. This means that the state of the database reflects all transactional changes committed before the point of failure and that transactions that were in-flight at the failure point are cleanly rolled back.
2. When multiple concurrent requests are hitting the database server, changing the same underlying data simultaneously, the transaction must isolate requests from each other to avoid conflicts.

![Lifecycle](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/85f97714-0c6e-41b7-a7bd-b8c6d6f6692e)

During its lifecycle, a database transaction goes through multiple states. These states are called transaction states and are typically one of the following:

1. `Active states`: It is the first state during the execution of a transaction. A transaction is active as long as its instructions (read or write operations) are performed.
2. `Partially committed`: A change has been executed in this state, but the database has not yet committed the change on disk. In this state, data is stored in the memory buffer, and the buffer is not yet written to disk.
3. `Committed`: In this state, all the transaction updates are permanently stored in the database. Therefore, it is not possible to rollback the transaction after this point.
4. `Failed`: If a transaction fails or has been aborted in the active state or partially committed state, it enters into a failed state.
5. `Terminated state`: This is the last and final transaction state after a committed or aborted state. This marks the end of the database transaction life cycle.

![Transaction States](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/f3d1e448-5d5c-44f4-8329-d7303bbdefb4)

## What are ACID properties, and why are they important?

In relational databases, transactions must be atomic, consistent, isolated and durable. These properties are commonly abbreviated as ACID. ACID properties ensure that a database transaction is processed reliably. In this section, let’s learn a bit more about what these properties mean for the application.

![ACID](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/72467bf0-c904-4c7e-a476-8ac755aa78fb)

### Atomicity

Atomicity in terms of a transaction means all or nothing. When a transaction is committed, the database either completes the transaction successfully or rolls it back so that the database returns to its original state. For example, in an online ticketing application, a booking may consist of two separate actions that form a transaction — reserving the seat for the customer and paying for the seat. A transaction guarantees that when a booking is completed, both these actions, although independent, happen within the same transaction. If any of the actions fail, the entire transaction is rolled back, and the booking is freed up for another transaction attempting to take it.

### Consistency

One of the key advantages of using a transaction is maintaining data integrity, regardless of whether it succeeds or fails. Transactions can only alter affected data in a way that is authorized by the database engine, ensuring that a consistent view of the data is maintained at all times. For example, when users deposit money in an online banking app, they want to see the result of this deposit reflected immediately when they view their balance. To ensure their money has not been lost. With strong transactional consistency, there should never appear to be more or less money in aggregate in the bank than there is.

### Isolation

With multiple concurrent transactions running at the same time, each transaction should be kept independent without affecting other transactions executing simultaneously. For most database systems, the order of the transactions is not known in advance. Transactions are instead run in parallel, and some form of database locking is utilized to ensure that the result of one transaction does not impact that of another. Typically, databases offer several [isolation levels](#isolation-levels) to control the degree of transactional integrity.

### Durability

Durability means that a successful transaction commit will survive permanently. To accomplish this, an entry is added to the database transaction log for each successful transaction.

## Race Conditions

### Dirty Read

If a transaction has not been committed yet, but you can read the updated result.

![Dirty Read](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/0d26b19d-07b7-4940-96bb-b5e7ce2081e2)

### Non-Repeatable Reads

If you continuously use the same query to read data multiple times in the same transaction, but the same query returns different results.

![image](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/acbc3e3a-4529-49b0-985b-386f75f559db)

### Phantom Reads

When the same transaction is read twice in a row, the number of pens read is different from the last time.

![Phantom Reads](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/1c8aa57d-ad6a-4c1a-ae7e-a78ff556e19c)

### Lost Update

Two or more concurrent transactions might read the same value from the database, modify it, and write it back, not including the modification made by the other concurrent transactions.

Being a common problem, there are multiple ways to avoid it:

1. Use atomic operations (like [INCR in Redis](https://redis.io/commands/incr)).
2. Do a "compare-and-set" operation (`set id_list = new-value if id_list = old-value`).
3. Take an explicit lock on the value you are trying to modify.

![Lost Update](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/807bd2c5-71dd-4532-8e77-28f003106a05)

### Write Skew

Different transactions perform certain query conditional operation verification, and then add/modify actions, but cause data conflicts.

![Write Skew](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/208e4fb5-688b-4399-9630-b0c44f57898f)

Client1 begins a transactions and checks for the count of any existing bookings for room with room_id equal to 1. Concurrently Client2 does the same. Both the clients get a count of zero as there are no existing bookings for room with room_id equal to 1. Looking at the result they both end up inserting a booking with their client_id for the same room. Note that as soon as Client1 or Client2 inserts a record for booking, the results for initial read query will change. But as part of the transaction neither of the clients look back at the result of read query by rerunning it which results in double booking.

## Isolation Levels

![Isolation Levels](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/b09f5ab4-7e19-4bae-b46d-50771c9cecfd)

### Read Uncommitted

Transaction A updates but does not confirm the data, and transaction B cannot be updated but can only be read (until transaction A is submitted), ensuring that there will be no problem with transaction update data.

### Read Committed

Before transaction A updates and confirms the data, other transactions cannot read the data.

### Repeatable Read

The data being read will be locked to ensure that the read data in the same transaction must be the same.

### Serializable

When A transaction is read, B transaction update needs to be queued; when A transaction is updated, both B transaction read and update need to be queued.

## Pessimistic Locking / Optimistic Locking

### Pessimistic Locking

It assumes that when you access a certain data, other people have a high probability of modifying the same data at the same time, that is, you are pessimistic about the fact that the data will be modified, so you should lock the data when you access it , without giving others the opportunity to modify it. It usually refers to the locking mechanism provided by the database itself, but there is no way to guarantee that the lock at the [application layer]() will not be modified. `SELECT ... FOR UPDATE;` is a pessimistic lock.

![Pessimistic Locking](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/497daf73-0e6f-4bbb-9b15-186aa75a632c)

Both Alice and Bob will acquire a read (shared) lock when account reads a table row.

Because Alice and Bob both hold a read (shared) lock on the record with identifier value 1, neither of them can change it until they release the read lock they acquired. This is because a write operation needs to acquire a write (exclusive) lock, and a read (shared) lock prevents a write (exclusive) lock.

Therefore, Bob's UPDATE blocks until Alice releases the shared lock she previously acquired.

When using SQL Server, since SQL Server uses the 2PL (Two-Phase Locking) algorithm by default, when reading records under the Repeatable Read or Serializable isolation level, the database will automatically acquire a shared lock.

MySQL also uses pessimistic locking by default when using the Serializable isolation level, and optimistic locking for other less strict isolation levels.

### Optimistic Locking

It is optimistic about the fact that the data will be modified. It usually uses the version number to implement it. In InnoDB, it refers to [Multi-Version Concurrency Control](#mvcc) (MVCC).

![Optimistic Locking](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/226e2934-85f9-4b7f-9520-c844b7109b3c)

When reading an account record, both users read its current version. However, when Bob changes the balance of account, he also changes the version from 1 to 2.

Later, when Alice wants to change the account balance, her UPDATE statement will not match any records, because the version column value is no longer 1, but 2.

Therefore, the executeUpdateUPDATE method of PreapredStatement will return a value of 0, which means that no records were changed, and the underlying data access framework will throw an OptimisticLockException which will cause Alice's transaction to be rolled back.

Therefore, prevent lost updates by rolling back subsequent transactions that operate on state data.

Today, many relational database systems use optimistic locking to provide ACID guarantees. Oracle, PostgreSQL, and InnoDB MySQL engines use MVCC (Multi-Version Concurrency Control) based on optimistic locking.

Therefore, in MVCC, readers do not block writers, and writers do not block readers, allowing conflicts to occur. However, at commit time, the transaction engine detects the conflict and rolls back the conflicting transaction.

You can remember which is which by picturing it this way:

* The pessimistic approach is a user thinking "I’m sure someone will try to update this row at the same time as I will, so I better ask the database server to not let anyone touch it until I’m done with it."
* The optimistic approach is a user thinking "I’m sure it’s all good and there will be no conflicts, so I’m just going to remember this row to double-check later, but I’ll let the database server do whatever it wants with the row."

Both pessimistic and optimistic locking are useful techniques. Pessimistic locking is suitable when the cost of retrying transactions is very high or the contention is so high that many transactions would eventually be rolled back if optimistic locking were used.

Optimistic locking, on the other hand, even works across multiple database transactions because it doesn't rely on locking physical records.

#### MVCC

The realization of MVCC is achieved by saving a snapshot of the data at a certain point in time. This means that no matter how long a transaction runs, you can see a consistent view of the data in the same transaction. Depending on the start time of the transaction, it also means that the data in the same table seen by different transactions at the same time may be different.

In fact, MVCC is implemented by saving two hidden columns behind each row of records. One saves the creation time of the row (the version number is actually stored), and the other saves the expiration time or deletion time of the row (the version number is actually stored).

A version exists for each row of data and is updated every time the data is updated. When modifying, copy the current version and modify it at will, without interference between transactions. Compare the version number when saving, if successful (commit), overwrite the original record; fail to give up copy (rollback).

![MVCC](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/ac4514cf-5027-4f44-988b-fb9ecd8bf3d8)

Each transaction creates its own unique ReadView.

| m_ids (Collection) |     Transaction ID currently active in the system when ReadView is generated    |
|:------------------:|:-------------------------------------------------------------------------------:|
| min_trx_id         | The smallest transaction ID that was active when the transaction was generated. |
| max_trx_id         | The largest transaction ID that was active when the transaction was generated.  |
| create_trx_id      | The transaction ID that generated this ReadView.                                |

1. trx_id < min_trx_id (Can be accessed.): The version record has been committed before creating the transaction.
2. trx_id >= max_trx_id (Not accessible.): This version record is generated after the transaction is opened.
3. min_trx_id < trx_id < max_trx_id (Need to check.): Check whether the current version exists in m_ids, if it exists to prove that the current transaction is active, it is inaccessible.
4. trx_id = creator_trx_id (Can be accessed.): The transaction of this record has been modified.

The difference between MVCC and shared locks to prevent dirty reading is that all transactions with locks access the latest version of data, and historical versions of data cannot be read, while multi-version reading can be achieved with MVCC.

#### Application Layer

Relational database systems emerged in the late 70s and early 80s when clients connected to mainframes through terminals. Today, however, this is not the case when using a web browser.

As a result, we no longer perform reads and writes within the context of the same database transaction, and serializability is no longer sufficient to prevent lost updates in long conversations.

![Application Layer](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/9fd8735e-99d4-444c-8e59-828e0df42ea8)

Pessimistic locking won't help us in this case, because Alice's read and write happen in separate HTTP requests and database transactions.

So optimistic locking can also help you prevent lost updates when using application-level transactions that include user think time.

## Locks

### Shared Lock (Read Lock, S-Lock)

It is also called shared lock, read lock. Data that is read-locked can be read by other transactions, or read-locked, but cannot be written because a write-lock cannot be added.

You can explicitly add a shared lock with `SELECT ... LOCK IN SHARE MODE;` MySQL will add a shared lock to each selected row, of course, the premise is that these rows have not been added exclusive lock.

### Exclusive Lock (Write Lock, X-Lock)

It is also called exclusive lock, write lock. The data with a write lock can be read by other transactions, because it is reading snapshot data, but no lock can be added, so it cannot be written, because no write lock can be added, only the transaction with a write lock can write.

You can use `SELECT ... FOR UPDATE;` to explicitly add an exclusive lock, and MySQL will add an exclusive lock to each row that is selected.

### Intention Locks

It is divided into intention shared locks (IS) and intention exclusive locks (IX), it is used to indicate that a certain transaction intends to add a shared lock or exclusive lock to a certain row in a certain table. More specifically, a transaction must first obtain the intention lock of the table before it can add a shared lock or exclusive lock to the row in the table.

Intention locks are automatically added by MySQL, and you don't need to and can't add such locks yourself.

* Intention Shared: It will cause other insert/update to be blocked, but the value will not be blocked.
* Intention Exclusive: It will block other insert/update, but the value will also be blocked, preventing Phantom reads and Write Skew.

## Lock Types

* Record Locks: This is a lock on an index record.
* Gap Locks: This is a lock on a gap between index records, or a lock on the gap before the first or after the last index record
* Next-Key Locks: This is a combination of a record lock on the index record and a gap lock on the gap before the index record.

## More

* [Enabling Transaction Locks in Spring Data JPA](https://www.baeldung.com/java-jpa-transaction-locks)