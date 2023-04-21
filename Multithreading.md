## Process

A program in execution is known as a process. When you start any app or program on your computer, such as the internet browser, the operating system treats it as a process.

A process may consist of several threads of execution that may execute concurrently. In other words, we can say a process facilitates multithreading.

![Process](https://user-images.githubusercontent.com/29953421/233063123-474f111f-1b88-4716-828a-319cb2cf1aac.png)

## Thread

In Computer Science, a thread is synonymous with lightweight processes. So a thread is nothing but an independent flow of execution. It can also be defined as an instance of a process.

Well, you must be wondering, what's a process? It's nothing but a program in execution.

Simply put, a thread is a sequence of instructions that the computer performs. It is executed independently. Depending on the scenario, a thread can also be pre-empted or put to sleep.

Note-Preemption refers to the action of stopping a task temporarily to continue it at a later time. So, in this case, the thread can be temporarily interrupted by the processor.

![Interrupt](https://user-images.githubusercontent.com/29953421/233578395-940a40cb-1045-46a9-abde-de0bccd51e06.png)

### Priority

Each thread has a priority. Priorities are represented by a number between 1 and 10. In most cases, the thread scheduler schedules the threads according to their priority (known as preemptive scheduling). But it is not guaranteed because it depends on JVM specification that which scheduling it chooses. Note that not only JVM a Java programmer can also assign the priorities of a thread explicitly in a Java program.

#### Method

* Getter

```java
public final int getPriority()
```

* Setter

```java
public final void setPriority(int newPriority)
```

#### Types

* MIN_PRIORITY
* NORM_PRIORITY
* MAX_PRIORITY

Default priority of a thread is 5 (NORM_PRIORITY). The value of MIN_PRIORITY is 1 and the value of MAX_PRIORITY is 10.

### States

![State Transition](https://user-images.githubusercontent.com/29953421/233095052-3c02b285-f55e-4274-af46-518cb0c7c001.png)

A Java thread can be in one of the several states during it's life time. We can get the state by using Thread class method:

```java
public Thread.State getState()
```

Thread.State enum has following constants:

* NEW: Thread has not yet started.
* RUNNABLE: Thread is currently running without blocking/waiting in its run method.
* BLOCKED: Thread is blocked from entering a synchronized block/method, waiting for the monitor lock to be released by the other thread.
* WAITING: Thread is waiting due to one of the these calls.

  * Object.wait()
  * Thread.join()
  * LockSupport.park()

* TIMED_WAITING: Thread is waiting due to one of these timeout based method calls.

  * Thread.sleep(long millis)
  * Object.wait(long millis)
  * Thread.join(long millis)
  * LockSupport.parkNanos(Object blocker, long nanos)
  * LockSupport.parkUntil(Object blocker, long nanos)

* TERMINATED: A thread has exited from its run() method.

## Thread Pools

In Java, threads are mapped to system-level threads, which are the operating system's resources. If we create threads uncontrollably, we may run out of these resources quickly.

The operating system does the context switching between threads as well — in order to emulate parallelism. A simplistic view is that the more threads we spawn, the less time each thread spends doing actual work.

The Thread Pool pattern helps to save resources in a multithreaded application and to contain the parallelism in certain predefined limits.

When we use a thread pool, we write our concurrent code in the form of parallel tasks and submit them for execution to an instance of a thread pool. This instance controls several re-used threads for executing these tasks.

![Thread Pools](https://user-images.githubusercontent.com/29953421/233110580-d15d55ff-a001-44f2-aeab-c6b3651d1800.png)

The pattern allows us to `control the number of threads the application creates` and their life cycle. We're also able to schedule tasks' execution and keep incoming tasks in a queue.

### Risks

* [Deadlock](#Deadlock): While deadlock can occur in any multi-threaded program, thread pools introduce another case of deadlock, one in which all the executing threads are waiting for the results from the blocked threads waiting in the queue due to the unavailability of threads for execution.
* Thread Leakage :Thread Leakage occurs if a thread is removed from the pool to execute a task but not returned to it when the task completed. As an example, if the thread throws an exception and pool class does not catch this exception, then the thread will simply exit, reducing the size of the thread pool by one. If this repeats many times, then the pool would eventually become empty and no threads would be available to execute other requests.
* Resource Thrashing :If the thread pool size is very large then time is wasted in context switching between threads. Having more threads than the optimal number may cause starvation problem leading to resource thrashing as explained.

### Tuning

The optimum size of the thread pool depends on the number of processors available and the nature of the tasks. On a N processor system for a queue of only computation type processes, a maximum thread pool size of N or N+1 will achieve the maximum efficiency.But tasks may wait for I/O and in such a case we take into account the ratio of waiting time(W) and service time(S) for a request; resulting in a maximum pool size of N*(1+ W/S) for maximum efficiency.

## Multithreading vs Multiprocessing

![Multithreading vs Multiprocessing](https://user-images.githubusercontent.com/29953421/233062154-943fd377-4cdd-49f2-b5d0-c02e291ec836.png)

### Multithreading

Multithreading is a popular technique that enables multiple tasks to be executed simultaneously. In simple words, the ability of a processor to execute multiple threads simultaneously is known as multithreading.

Multithreading facilitates sharing data space and resources of multiple threads with the main thread. It allows efficient and easy communication between the threads.

#### When to Use It

If you wish to break down your tasks and applications into multiple sub-tasks and then execute them simultaneously, then multithreading in Python is your best bet. All important aspects such as performance, rendering, speed and time consumption will drastically be improved by using proper Python multithreading.

Multithreading should be used only when there is no existing inter-dependency between the threads.

### Multiprocessing

The ability of a processor to execute several unrelated processes simultaneously is known as multiprocessing. These processes do not share any resources.

Multiprocessing breaks down processes into smaller routines that run independently. The more tasks a single processor is burdened with, the more difficult it becomes for the processor to keep track of them. It evidently gives rise to the need for multiprocessing. Multiprocessing tries to ensure that every processor gets its own processor/processor core and that execution is hassle-free.

Note-In the case of multicore processor systems like Intel i3, a processor core is allotted to a process.

## Thread Communication

It is common in multithreaded programming to require one thread to wait for another thread to take some action.

![Life Cycle](https://user-images.githubusercontent.com/29953421/233574330-382660ae-1c79-42a3-b480-62f81f4a36dd.png)

### wait()

* wait(): The wait() method causes the current thread to wait indefinitely until another thread either invokes notify() for this object or notifyAll().
* wait(long timeout): Using this method, we can specify a timeout after which a thread will be woken up automatically. A thread can be woken up before reaching the timeout using notify() or notifyAll().
* wait(long timeout, int nanos): This is yet another signature providing the same functionality. The only difference here is that we can provide higher precision. The total timeout period (in nanoseconds) is calculated as 1_000_000*timeout + nanos.

### notify() and notifyAll()

* notify(): For all threads waiting on this object's monitor (by using any one of the wait() methods), the method notify() notifies any one of them to wake up arbitrarily. The choice of exactly which thread to wake is nondeterministic and depends upon the implementation. Since notify() wakes up a single random thread, we can use it to implement mutually exclusive locking where threads are doing similar tasks. But in most cases, it would be more viable to implement notifyAll().
* notifyAll(): This method simply wakes all threads that are waiting on this object's monitor. The awakened threads will compete in the usual manner, like any other thread that is trying to synchronize on this object.

### Example

Let’s say a user wants to print some pages in the printer. So, we are creating two threads, one thread for printing the pages and another thread for adding the pages to the printer.
If the number of papers in the printer is less than the number of entered inputs, then we will call the wait() method for the thread, meanwhile, another thread will add more pages in the printer and notify the current thread by notify() method.

```java
class Printer { 
    // Initial 100 paper are set in Printer.
    int noOfPaper = 100; 

    // Synchronized the method for inter-thread communication .
    synchronized void printingPages(int pages) { 
        System.out.println("Printing the Pages"); 
        for(int i = 0; i < 100; i++) {
            // Printing Pages
        }
        
        // If balance number of Papers are less than user input, then wait for addPages() synchronized method and printing will resume after that.
        if (this.noOfPaper < pages) { 
            System.out.println("Number of Papers in printer are less"); 
            try { 
                System.out.println("Waiting...");
                wait(); 
            } catch (Exception e) { 
                
            } 
        } 
        
        System.out.println("After called notify() method number of Paper : " + this.noOfPaper); 
        System.out.println("Printing process complete");
         
    } 

    synchronized void addPages(int noOfPages) { 
        // Adding more Papers in Printer.
        this.noOfPaper += noOfPages; 
        // After adding the paper in printer. Notify the Paused thread.
        notify(); 
    } 
} 

public class MainClass {
    public static void main(String args[]) { 
        Printer printer = new Printer(); 
        // Create two new thread and start them simultaneously.
        // First thread for print the pages.
        new Thread() { 
            @Override
            public void run() { 
                // User want to print 120 pages.
                printer.printingPages(120); 
            } 
        }.start(); 
        
        // Second thread for Add pages in printer.
        new Thread() { 
            @Override
            public void run() { 
                // Add 100 more pages in Printer.
                printer.addPages(100); 
            } 
        }.start(); 
    } 
} 
```

![Example](https://user-images.githubusercontent.com/29953421/233586908-8fb1fc93-3d4f-465c-8207-c3f410858434.png)


## Race Condition

When two processes are competing with each other causing data corruption.

![Race Condition](https://user-images.githubusercontent.com/29953421/233053923-38fd29de-be7a-4dc4-8621-201003407828.png)

As shown in the diagram, two persons are trying to deposit 1 dollar online into the same bank account. The initial amount is 17 dollar. Both the persons would be able to see $17 initially. Each of them tries to deposit $1, and the final amount is expected to be $19. But due to race conditions, the final amount in the bank is $18 instead of $19. This is also known as dirty read.

For example, if two processes/threads are trying to execute the following conditions simultaneously, they cause data corruption:

* Thread 1: `total = num1 + num2`
* Thread 2: `total = num1 - num2`

It is very common for the race conditions to go unnoticed during testing even after multiple tests and code reviews. But in production, there would be a lot of processes and threads working parallelly and compete for the same resources, and this problem would occur.

### synchronized

To avoid thread interference, Java provides a very easy solution for us, i.e. using the keyword synchronized in the method signature. Using this keyword requires each thread to get the 'Intrinsic Locks' before executing the method. This basically forces multiple threads to access the method one by one instead of executing it at the same time.

![Synchronized](https://user-images.githubusercontent.com/29953421/233107076-2b078ec2-3b03-45a3-b69b-771222c12253.png)

```java
// Only one thread can execute at a time. 
// sync_object is a reference to an object whose lock associates with the monitor. 
// The code is said to be synchronized on the monitor object.
synchronized(sync_object)
{
   // Access shared variables and other
   // shared resources
}
```

While it provides a certain basic synchronization, the synchronized keyword is quite rigid in its use. For example, a thread can take a lock only once. Synchronized blocks don’t offer any mechanism of a waiting queue and after the exit of one thread, any thread can take the lock. This could lead to starvation of resources for some other thread for a very long period of time. 

### ReentrantLock

```java
Lock lock = new ReentrantLock();

// locked
lock.lock();

try {
  // thread task
} catch (Exception e) {
  e.printStackTrace();
} finally {
  // release lock
  lock.unlock();
}
```

The bottom layer of ReentrantLock and ReentrantReadWriteLock is implemented based on AQS (AbstractQueuedSynchronizer).

AQS (AbstractQueuedSynchronizer), abstract queue synchronizer. ReentrantLock contains AQS objects inside, and AQS is the key core component of ReentrantLock to realize locking and releasing locks.

![ReentrantLock](https://user-images.githubusercontent.com/29953421/233436828-a5b8fd81-6cfb-4e1c-8fd8-1f2bd08d8232.png)

AQS queue synchronizer three elements:

* CAS uses this to compete for lock resources.
* LockSurpport.park/unpark thread blocking and release.
* CLH doubly linked list stores blocked threads.

#### AQS

It is a lock mechanism other than the synchronized keyword that comes with java. This class is in the `java.util.concurrent.locks` package.

If the requested shared resource is idle, set the thread currently requesting the resource as an effective worker thread, and set the shared resource to a locked state. If the requested shared resource is occupied, then a set of thread blocking waiting and being locked The mechanism of lock allocation when waking up, this mechanism AQS is implemented with CLH queue lock, that is, threads that cannot acquire the lock temporarily will be added to the queue.

To put it simply, AQS is based on the CLH queue, and the shared variable state is modified with volatile. The thread changes the state symbol through CAS. If it succeeds, it will acquire the lock successfully. If it fails, it will enter the waiting queue and wait to be woken up.

* The CLH (Craig, Landin, and Hagersten) queue is a virtual two-way queue. In a virtual two-way queue, there is no queue instance, but only the association relationship between nodes.
* AQS encapsulates each thread requesting shared resources into a node of a CLH lock queue to realize lock allocation.

![CLH](https://user-images.githubusercontent.com/29953421/233325723-dfb5316f-1c1f-4de4-bc7c-049ac6d943eb.png)

AQS maintains a volatile int state and a FIFO thread waiting queue. When multiple threads compete for resources and are blocked, they will enter this queue.

State is a shared resource, and its access methods are as follows:

* getState()
* setState()
* compareAndSetState()

AQS nodes are modified by volatile, head and tail, which are the head and tail of the linked list.

```java
// Head of the waiting queue, lazily initialized.
private transient volatile Node head;

// Tail of the waiting queue, lazily initialized.
private transient volatile Node tail;
```

![AQS](https://user-images.githubusercontent.com/29953421/233238002-1951da1b-fb5c-4d04-a97c-372ded75bf75.png)

AQS is a spin lock: when waiting to wake up, it often uses the spin `while(!cas())` method to keep trying to acquire the lock until it is successfully acquired by other threads.

The locks that implement AQS include: spin locks, mutex locks, read locks, write locks, conditional yields, semaphores, and fences are all derivatives of AQS.

![Yield](https://user-images.githubusercontent.com/29953421/233582500-aefa8b68-5140-4a55-8ff6-6b3405a2443c.png)

#### Principle of Lock Mechanism

Inside of AQS:

* State: The type is an integer, initially 0. Represents the locked state.
* Key Variable: record the thread that currently acquires the lock, the initial value is null.

![ReentrantLock1](https://user-images.githubusercontent.com/29953421/233416418-b7e4835e-c43f-4626-9c36-ec62add26a25.png)

Initially, thread A calls the lock method of RentrantLock to try to lock. The process of locking is to use CAS to change the state from 0 to 1. At this time, thread A successfully acquires the lock. After thread A successfully locks, the locking thread is set to itself.

![ReentrantLock2](https://user-images.githubusercontent.com/29953421/233433181-977c9aa7-7df4-40ee-bf54-f2b1f1c55866.png)

##### Reentrant

Thread A acquires the lock again, and judges whether the current locking thread is itself? If yes, the lock is successfully acquired again, and the state is incremented by 1.

##### Mutex

Thread B wants to acquire the lock, first determine whether the state is 0.

* state = 0: Thread B try to acquire the lock.
* state != 0: Thread B see if the thread holding the lock is itself, if not, enter the waiting queue
After thread B waits for thread A to release the lock, it tries to acquire it again.

There is a waiting queue in AQS, which stores threads that fail to acquire locks.

![RentrantLock3](https://user-images.githubusercontent.com/29953421/233430684-89f0fa22-1bcf-4307-9ee2-5360edca54d3.png)

##### Release Lock

The state variable is reduced by one, and when it is 0, the lock is completely released, and the resource is no longer held until the locking thread is nul.

Next, wake up thread B from the peer in the waiting queue and try to lock again.

Thread B repeats the above operations and acquires the lock successfully.

![ReentrantLock4](https://user-images.githubusercontent.com/29953421/233431593-cb4f9c5a-0663-43f9-afe9-93c3ebda6911.png)

##### Resource Sharing Method

* Exclusive: Only one thread can execute.

  * ReentrantLock

* Shared: Multiple threads can execute at the same time.

  * Semaphore
  * CountDownLatch
  * ReadWriteLock
  * CyclicBarrier

Different custom synchronizers contend for shared resources in different ways.

##### Template Method Pattern

The design of the synchronizer is based on the template method pattern. If you need to customize the synchronizer, the general method is as follows:

* Users inherit AbstractQueuedSynchronizer and override specified methods.
* Combine AQS in the implementation of a custom synchronization component and call its template methods, which in turn call methods overridden by the user. This is very different from the way we used to implement interfaces in the past. This is a classic application of the template method pattern.

When the custom synchronizer is implemented, it only needs to implement the acquisition and release methods of the shared resource state. As for the maintenance of the specific thread waiting queue, AQS has already been implemented at the top level. When implementing a custom synchronizer, the following methods are mainly implemented:

|      Method Name      |                                                                                         Description                                                                                        |
|:---------------------:|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| isHeldExclusively()   | Whether the thread is monopolizing resources. It is only necessary to implement it when `Condition` is used.                                                                               |
| tryAcquire(int)       | Exclusive method. Attempts to fetch the resource, returning true on success and false on failure.                                                                                          |
| tryRelease(int)       | Exclusive method. Attempts to release the resource, returning true on success and false on failure.                                                                                        |
| tryAcquireShared(int) | Shared method. Try to fetch resources. A negative number indicates failure; 0 indicates success, but no resources are left; a positive number indicates success, with resources remaining. |
| tryReleaseShared(int) | Shared method. Attempts to release the resource, if it is allowed to wake up the subsequent waiting node after release, it returns true, otherwise it returns false.                       |

###### ReentrantLock as An Example

The state is initialized to 0, which means the unlocked state. When A thread lock(), it will call tryAcquire() to exclusively lock and state+1. After that, other threads will fail when trying to tryAcquire again, until A thread unlock() to state =0, other threads have the opportunity to acquire the lock. Before A releases the lock, he can acquire the lock repeatedly (state accumulation), which is the concept of reentrancy.

```
How many times the lock is acquired must be released to ensure that the state can return to the zero state.
```

###### CountDownLatch as An Example

CountDownLatch is used to make sure that a task waits for other threads before it starts.

The task is divided into N sub-threads to execute, the state is initialized to N, and N threads are executed in parallel. After each thread is executed, `countDown()` once, and the state will be decremented by CAS. When all the N sub-threads are executed, state=0, the main calling thread will be `unpark()`, and the main calling thread will return from the `await()` function to continue the subsequent actions.

Generally speaking, custom synchronizers are either exclusive methods or shared methods, and they only need to implement one of `tryAcquire-tryRelease` and `tryAcquireShared-tryReleaseShared`. But AQS also supports custom synchronizers to implement both exclusive and shared methods, such as ReentrantReadWriteLock.

### RxJava

#### Serialize

Depending on the scheduler used and the scheduler's configuration regarding thread-pool size, the operators (map, filter and similar) may be executed concurrently.

To explicitly avoid parallel execution one may use the `serialize` operator above the thread-unsafe observer code.

```java
Observable.fromArray(1, 2, 3)
  .subscribeOn(Schedulers.computation())
  .serialize()
  .map(i -> i * 2)
  .subscribe(i -> System.err.println(i));
```

![Serialize](https://user-images.githubusercontent.com/29953421/233669143-cd9936fa-ba42-4d2d-8bdf-470175632d69.png)

#### Merge

The merge operator merges up to nine source streams into the final output, preserving order. There is no need to worry about race conditions, all events are “flattened” onto a single thread, including any exception and completion events.

```java
Observable<Integer> odds = Observable.just(1, 3, 5).subscribeOn(someScheduler);
Observable<Integer> evens = Observable.just(2, 4, 6);

Observable.merge(odds, evens)
  .subscribe(new Subscriber<Integer>() {
    @Override
    public void onNext(Integer item) {
      System.out.println("Next: " + item);
    }

    @Override
    public void onError(Throwable error) {
      System.err.println("Error: " + error.getMessage());
    }

    @Override
    public void onCompleted() {
      System.out.println("Sequence complete.");
    }
});
```

![Merge](https://user-images.githubusercontent.com/29953421/233671327-6ab97160-79ca-4b9c-8d99-93478df2728a.png)

## Deadlock

When two processes are waiting for each other directly or indirectly, it is called deadlock.

This usually occurs when two processes are waiting for shared resources acquired by others. For example, If thread T1 acquired resource R1 and it also needs resource R2 for it to accomplish its task. But the resource R2 is acquired by thread T2 which is waiting for resource R1(which is acquired by T1).. Neither of them will be able to accomplish its task, as they keep waiting for the other resources they need.

![Deadlock](https://user-images.githubusercontent.com/29953421/233056731-819cfaf0-9a59-4fd8-9cca-bf479904f6b4.png)

As you can see in the second diagram, process 1 is waiting for process 2 and process 2 is waiting for process 3 to finish and process 3 is waiting for process 1 to finish. All these three processes would keep waiting and will never end. This is called deadlock.

### Example

```java
// Java program to illustrate Deadlock in multithreading.
class Util {
    // Util class to sleep a thread
    static void sleep(long millis) {
        try {
            Thread.sleep(millis);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }
}

// This class is shared by both threads
class Shared {
    // first synchronized method
    synchronized void test1(Shared s2) {
        System.out.println("test1-begin");
        Util.sleep(1000);
 
        // taking object lock of s2 enters
        // into test2 method
        s2.test2();
        System.out.println("test1-end");
    }
 
    // second synchronized method
    synchronized void test2() {
        System.out.println("test2-begin");
        Util.sleep(1000);
        // taking object lock of s1 enters
        // into test1 method
        System.out.println("test2-end");
    }
}

class Thread1 extends Thread {
    private Shared s1;
    private Shared s2;
 
    // constructor to initialize fields
    public Thread1(Shared s1, Shared s2) {
        this.s1 = s1;
        this.s2 = s2;
    }
 
    // run method to start a thread
    @Override
    public void run() {
        // taking object lock of s1 enters
        // into test1 method
        s1.test1(s2);
    }
}

class Thread2 extends Thread {
    private Shared s1;
    private Shared s2;
 
    // constructor to initialize fields
    public Thread2(Shared s1, Shared s2) {
        this.s1 = s1;
        this.s2 = s2;
    }
 
    // run method to start a thread
    @Override
    public void run() {
        // taking object lock of s2
        // enters into test2 method
        s2.test1(s1);
    }
}
 
public class Deadlock {
    public static void main(String[] args) {
        // creating one object
        Shared s1 = new Shared();
 
        // creating second object
        Shared s2 = new Shared();
 
        // creating first thread and starting it
        Thread1 t1 = new Thread1(s1, s2);
        t1.start();
 
        // creating second thread and starting it
        Thread2 t2 = new Thread2(s1, s2);
        t2.start();
 
        // sleeping main thread
        Util.sleep(2000);
    }
}
```

1. Thread t1 starts and calls test1 method by taking the object lock of s1.
2. Thread t2 starts and calls test1 method by taking the object lock of s2.
3. t1 prints test1-begin and t2 prints test-2 begin and both waits for 1 second, so that both threads can be started if any of them is not.
4. t1 tries to take object lock of s2 and call method test2 but as it is already acquired by t2 so it waits till it become free. It will not release lock of s1 until it gets lock of s2.
5. Same happens with t2. It tries to take object lock of s1 and call method test1 but it is already acquired by t1, so it has to wait till t1 release the lock. t2 will also not release lock of s2 until it gets lock of s1.
6. Now, both threads are in wait state, waiting for each other to release locks. Now there is a race around condition that who will release the lock first.
7. As none of them is ready to release lock, so this is the Dead Lock condition.
8. When you will run this program, it will be look like execution is paused.

### How to Detect It

We can also detect deadlock by running this program on cmd. We have to collect Thread Dump. Command to collect depends on OS type. If we are using Windows and Java 8, command is jcmd $PID Thread.print. We can get PID by running jps command.

```bash
jcmd 18692 Thread.print
```

### How to Avoid It

We can avoid dead lock condition by knowing its possibilities. It’s a very complex process and not easy to catch. But still if we try, we can avoid this. There are some methods by which we can avoid this condition. We can’t completely remove its possibility but we can reduce.

* Avoid Nested Locks: This is the main reason for dead lock. Dead Lock mainly happens when we give locks to multiple threads. Avoid giving lock to multiple threads if we already have given to one.
* Avoid Unnecessary Locks: We should have lock only those members which are required. Having lock on unnecessarily can lead to dead lock.
* Using thread join: Dead lock condition appears when one thread is waiting other to finish. If this condition occurs we can use Thread.join with maximum time you think the execution will take.

![Join](https://user-images.githubusercontent.com/29953421/233576758-f4af9c7c-4186-43d0-8ddd-de611079ab80.png)

## Starvation

When high priority processes keep executing and low priority processes get blocked for indefinite time. In heavily loaded computer system, a steady stream of higher-priority processes can prevent a low-priority process from ever getting the CPU. In starvation resources are continuously utilized by high priority processes. Problem of starvation can be resolved using Aging. In Aging priority of long waiting processes is gradually increased.

```java
public class StarvationExample implements Runnable {
  private final Object resource;
  private final String message;
  private final boolean fair;

  public static void main(String[] args) {
    boolean fair = false;
    if (args != null && args.length >= 1 && args[0].equals("fair")) {
      fair = true;
    }

    // Get the number of available CPUs, do twice as much threads.
    final int cpus = Runtime.getRuntime().availableProcessors();
    System.out.println("" + cpus + " available CPUs found");
    final int runners = cpus * 2;
    System.out.println("starting " + runners + " runners");

    final Object resource = new Object();
 
    // Create sample runners and start them.
    for (int i = 1; i <= runners; i++) {
      (new Thread(new StarvationExample(resource, String.valueOf(i), fair))).start();
    }

    // Suspend main thread.
    synchronized (StarvationExample.class) {
        try {
          StarvationExample.class.wait();
        } catch (InterruptedException ignored) {
      }
    }
  }

  public StarvationExample(Object resource, String message, boolean fair) {
    this.resource = resource;
    this.message = message;
    this.fair = fair;
  }

  public void run() {
    synchronized (this) {
      for (;;) {
        synchronized (resource) {
          print(message);
          try {
            (fair ? resource : this).wait(100);
          } catch (InterruptedException ignored) {
          }
        }
      }
    }
  }

  private static void print(String str) {
    synchronized (System.out) {
      System.out.print(str);
      System.out.flush();
    }
  }
}
```

### Aging

It is a technique of gradually increasing the priority of processes that wait in the system for a long time. For example, if priority range from 127(low) to 0(high), we could increase the priority of a waiting process by 1 Every 15 minutes. Eventually, even a process with an initial priority of 127 would take no more than 32 hours for the priority 127 process to age to a priority-0 process.

![Aging](https://user-images.githubusercontent.com/29953421/233558493-81c56647-3f08-4990-8ca5-513457a7d69e.png)

Limitations of the aging technique are listed below:

* Increased complexity: Aging requires additional overhead to periodically adjust the priorities of waiting processes, which can increase the overall complexity of the scheduling algorithm.
* Overhead: Frequent priority adjustments may introduce additional overhead, which can reduce the overall efficiency of the scheduling algorithm.
* Unpredictable behavior: Aging can lead to unpredictable behavior if the aging rate is not set appropriately. If the aging rate is too slow, it may take a long time for low-priority processes to receive the required resources. On the other hand, if the aging rate is too fast, it can cause high-priority processes to starve.
* Unfairness: Aging can also be unfair to newly arrived processes as it prioritizes long waiting processes over new ones. This can lead to a situation where new processes are starved of resources while long waiting processes continue to receive them.

### Difference between Deadlock and Starvation:

|    |                                      Deadlock                                      |                                   Starvation                                  |
|:--:|:----------------------------------------------------------------------------------:|:-----------------------------------------------------------------------------:|
| 1. |     All processes keep waiting for each other to complete and none get executed    | High priority processes keep executing and low priority processes are blocked |
| 2. |                       Resources are blocked by the processes                       |         Resources are continuously utilized by high priority processes        |
| 3. | Necessary conditions Mutual Exclusion, Hold and Wait, No preemption, Circular Wait |                    Priorities are assigned to the processes                   |
| 4. |                             Also known as Circular wait                            |                            Also known as lived lock                           |
| 5. |        It can be prevented by avoiding the necessary conditions for deadlock       |                          It can be prevented by Aging                         |

## Livelock

When two or more processes continually repeat the same interaction in response to changes in the other processes without doing any useful work. These processes are not in the waiting state, and they are running concurrently. This is different from a deadlock because in a deadlock all processes are in the waiting state.

![Livelock](https://user-images.githubusercontent.com/29953421/233556031-8fda7381-f013-422d-851e-036094ba448d.png)

```java
public class LivelockExample {

    private Lock lock1 = new ReentrantLock(true);
    private Lock lock2 = new ReentrantLock(true);

    public static void main(String[] args) {
        LivelockExample livelock = new LivelockExample();
        new Thread(livelock::operation1, "T1").start();
        new Thread(livelock::operation2, "T2").start();
    }

    public void operation1() {
        while (true) {
            tryLock(lock1, 50);
            print("lock1 acquired, trying to acquire lock2.");
            sleep(50);

            if (tryLock(lock2)) {
                print("lock2 acquired.");
            } else {
                print("cannot acquire lock2, releasing lock1.");
                lock1.unlock();
                continue;
            }

            print("executing first operation.");
            break;
        }
        lock2.unlock();
        lock1.unlock();
    }

    public void operation2() {
        while (true) {
            tryLock(lock2, 50);
            print("lock2 acquired, trying to acquire lock1.");
            sleep(50);

            if (tryLock(lock1)) {
                print("lock1 acquired.");
            } else {
                print("cannot acquire lock1, releasing lock2.");
                lock2.unlock();
                continue;
            }

            print("executing second operation.");
            break;
        }
        lock1.unlock();
        lock2.unlock();
    }
}
```

### What Leads to it

When the total permitted process in a given system must be defined by the number of entries in the process table. As a result, process table slots should be known as Finite Resources. If a fork fails because of a full table, the fork program should wait a random time before attempting again.

### How to Avoid it

* If we have two threads that are repeatedly acquiring and releasing locks, resulting in livelock, we can design the code so that the threads retry acquiring the locks at random intervals. This will give the threads a fair chance to acquire the locks they need.

* Another way to take care of the liveness problem in the messaging system example we've discussed earlier is to put failed messages in a separate queue (Dead Letter Queue) for further processing instead of putting them back in the same queue again.

### Difference Between Deadlock, Starvation and Livelock

* A deadlock is a situation that occurs in OS when any process enters in a waiting state because the demanded resource is being held by another waiting process.
* A livelock, on the other hand, is almost similar to a deadlock, except that the states of the processes which are involved in a livelock always keep on changing to one another, none progressing.
* So, Livelock is a unique case of resource starvation.

## Monitors in Process Synchronization

Monitors are a higher-level synchronization construct that simplifies process synchronization by providing a high-level abstraction for data access and synchronization.

Only one process can access the shared resource at any given time, and that processes waiting for the resource are suspended until it becomes available.

![Monitor](https://user-images.githubusercontent.com/29953421/233449271-4f0a4f0f-4ec6-4689-adfd-59f7f8e6966a.png)