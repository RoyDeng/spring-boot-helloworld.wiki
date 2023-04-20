## Process

A program in execution is known as a process. When you start any app or program on your computer, such as the internet browser, the operating system treats it as a process.

A process may consist of several threads of execution that may execute concurrently. In other words, we can say a process facilitates multithreading.

![Process](https://user-images.githubusercontent.com/29953421/233063123-474f111f-1b88-4716-828a-319cb2cf1aac.png)

## Thread

In Computer Science, a thread is synonymous with lightweight processes. So a thread is nothing but an independent flow of execution. It can also be defined as an instance of a process.

Well, you must be wondering, what's a process? It's nothing but a program in execution.

Simply put, a thread is a sequence of instructions that the computer performs. It is executed independently. Depending on the scenario, a thread can also be pre-empted or put to sleep.

Note-Preemption refers to the action of stopping a task temporarily to continue it at a later time. So, in this case, the thread can be temporarily interrupted by the processor.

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

## Race Condition

When two processes are competing with each other causing data corruption.

![Race Condition](https://user-images.githubusercontent.com/29953421/233053923-38fd29de-be7a-4dc4-8621-201003407828.png)

As shown in the diagram, two persons are trying to deposit 1 dollar online into the same bank account. The initial amount is 17 dollar. Both the persons would be able to see $17 initially. Each of them tries to deposit $1, and the final amount is expected to be $19. But due to race conditions, the final amount in the bank is $18 instead of $19. This is also known as dirty read.

For example, if two processes/threads are trying to execute the following conditions simultaneously, they cause data corruption:

* Thread 1: `total = num1 + num2`
* Thread 2: `total = num1 - num2`

It is very common for the race conditions to go unnoticed during testing even after multiple tests and code reviews. But in production, there would be a lot of processes and threads working parallelly and compete for the same resources, and this problem would occur.

### synchronized

![Synchronized](https://user-images.githubusercontent.com/29953421/233107076-2b078ec2-3b03-45a3-b69b-771222c12253.png)

### ReentrantLock

#### AQS

![AQS](https://user-images.githubusercontent.com/29953421/233238002-1951da1b-fb5c-4d04-a97c-372ded75bf75.png)

####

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