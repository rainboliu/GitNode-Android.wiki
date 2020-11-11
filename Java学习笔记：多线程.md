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

![JMM抽象示意图](https://github.com/rainboliu/GitNode-Android/blob/master/Images/java/JMM抽象示意图.jpg)