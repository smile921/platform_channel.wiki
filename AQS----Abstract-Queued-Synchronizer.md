# AQS -- Abstract Queued Synchronizer 抽象队列式同步器

* ReentrantLock
* Semaphore
* CountDownLatch

## AQS 内部维护了 一个 state 和一个 FIFO 队列
 private volatile int state;
 
* ReentrantLock
```java
public  class ReentrantLock implements Lock, java.io.Serializable {
    private static final long serialVersionUID = 7373984872572414699L;
    /** Synchronizer providing all implementation mechanics */
    private final Sync sync;

    /**
     * Base of synchronization control for this lock. Subclassed
     * into fair and nonfair versions below. Uses AQS state to
     * represent the number of holds on the lock.
     */
    abstract static class Sync extends AbstractQueuedSynchronizer
```

     1.  ReentrantLock 首先会初始化 state 为 0 
     2.  A 线程 lock（） 时，会调用 tryAcquire() 独占该锁 此时 state + 1
     3.  其它线程再 tryAcquire() 会失败，直到 A线程unlock 到 state = 0 为止
     4.  A线程多次获取此锁 state 会累加，当然释放需要多次才行

* CountDownLatch 

 