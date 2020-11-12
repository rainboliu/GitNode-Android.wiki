# 线程基础
## 创建一个线程
* 方法一：通过实现Runnable接口
* 方法二：继承Thread类，重写run方法
* 方法三：通过Callable接口以及FutureTask(或者ExecutorService)类实现
## 线程状态
* 新建状态：Thread对象创建时的状态，直到调用start
* 就绪状态：调用Thread.start()后进入该状态，线程被插入到就绪队列中，等待JVM中线程调度器调度
* 运行状态：就绪状态的线程获取CPU资源后，可以执行Thread.run()，此时便是运行状态
* 阻塞状态：线程在运行状态下，调用wait()/sleep()等方法会失去CPU资源的占用，进入阻塞状态，在超时或重新获得设备资源后重新进入就绪状态
* 终止状态：线程执行完毕或被其它条件终止，进入终止状态
## 线程阻塞
* 等待阻塞：通过wait阻塞(object.wait/notify)
* 同步阻塞：同步锁synchronized阻塞
* 其他阻塞：通过sleep/join阻塞
## 线程同步
* synchronized方法：
> Java中每个Object都有一个内置锁，调用synchronized方法时，都需要获取到该内置锁
> 静态方法也可以用synchronized修饰，此时，调用该方法时，会锁住整个类
> 
>     public synchronized void save() {...}
>     public static synchronized void test() {...}
* synchronized代码块：
> 
>     synchronized(object) {...}
* 使用volatile修饰变量
> volatile关键字告诉虚拟机该变量可能会被其他线程刷新，因此每次使用时都会重新计算，而不是使用寄存器中的值
> volatile不用用来修饰final 变量
> 
>     public volatile int count = 0;
* 重入锁(ReentrantLock)
* 使用局部变量：ThreadLocal类管理的变量，线程间是相互独立的，互不影响
* 使用阻塞队列：BlockingQueue
> javaSE5.0版本中新增的java.util.concurrent包提供了一系列并发工具
> * ArrayBlockingQueue/LinkedBlockingQueue
> * DelayQueue
> * PriorityBlockingQueue
> * ...
* 使用原子变量：java.util.concurrent.atomic

## 线程间通信
* 锁与同步: synchronized
* 等待/通知机制: Object.wait()/notify()/notifyAll()
* 信号量: Semaphore
> 可以用volatile变量模拟信号量模型，需要注意的是volatile变量需要进行原子操作
* 管道: PipedWriter/PipedReader, PipedOutputStream/PipedInputStream
* 其他：
> 1. Thread.join()
> 2. Thread.sleep(): 与wait不同的是，sleep不会释放当前锁；wait需要放在同步代码块或同步方法中，sleep随时可以使用；sleep必须指定时间，wait可以不指定
> 3. ThreadLocal与InheritableThreadLocal

# 进阶
## Java运行时内存模型

![Java运行时数据区](https://github.com/rainboliu/GitNode-Android/blob/master/Images/java/Java运行时数据区.png)

* 方法区：所有线程共享
* 堆：所有线程共享
* 虚拟机栈：线程私有
* 本地方法区：线程私有
* 程序计数器：线程私有
> 对于每一个线程来说，所有栈都是私有的，而堆是共享的

### 为什么堆中有内存不可见问题
现代计算机为了高效运算，往往在高速缓存区中缓存共享变量，因为CPU访问缓存区比访问内存快得多
> 线程的共享变量存在主内存中，每个线程都有一个私有的本地内存，存储了该线程可以读写的共享变量副本（本地内存是Java内存模型的一个抽象概念，并不真实存在）
> 内存可见性：是指线程之间的可见性，当一个线程修改了共享变量时，另外的线程能不能读到修改后的值

Java线程间的通讯由JMM(Java内存模型)控制，JMM定义了线程与主内存之间的抽象关系：

![JMM抽象示意图](https://github.com/rainboliu/GitNode-Android/blob/master/Images/java/JMM抽象示意图.jpg)
* 所有共享变量都存储在主内存中
* 每个线程都存有一份该线程能使用到的共享变量的副本
* 线程间通信必须经过主内存：线程A无法直接访问线程B的工作内存
* JMM规定，线程对共享变量的读写操作都必须经过本地内存，不能直接在主内存中进行 
* volatile关键字可以保证多线程操作主内存共享变量的可见性以及禁止指令重排序
> 对volatile变量的读写遵循happens-before规则，即写操作优先于后续的读操作，不受重排序影响
* synchronized关键字即可以保证可见性，也保证了原子性（互斥性）

### 重排序
为了提高运算效率，编译器和处理器会对指令做重排序，重排序包括：
* 编译器优化重排：在不改变**单线程程序语义**的前提下，可以改变语句的执行顺序
* 指令并行重排：现代处理器采用了指令并行技术来将多条指令重叠执行，只要不存在数据依赖性，处理器可以改变语句对应指令的执行顺序
* 内存系统重排：由于缓存和读写缓冲区的存在，使得load操作和store操作看上去可能是在乱序执行，因为缓存的村存在，导致内存和缓存之间的数据同步存在时间差
> 指令重排只保证在单线程下语义一致，但不保证多线程下语义的一致，所以在多线程下，语义重排可能存在一些问题

### happens-before
* 如果操作A happens-before 操作B，那么操作A的结果对操作B是可见的
* 操作A happens-before 操作B，并不意味着Java平台的具体实现必须按照happens-before指定的顺序来执行，只要保证重排序后的执行结果与按照happens-before的顺序执行结果一致，那么JMM就允许这样的重排序