## 第三章(共享对象) ##
参考URL：
http://www.iteye.com/topic/366591

参考URL：
http://blog.csdn.net/ns_code/article/details/17014135

参考URL：
http://blog.csdn.net/dm_vincent/article/details/41407995

参考URL：
http://blog.sina.com.cn/s/blog_895485970101410t.html 

![第三章](https://github.com/dengdaiyemanren/java/blob/master/resource/picture/javathread/%E5%A4%9A%E7%BA%BF%E7%A8%8B%E6%8A%80%E6%9C%AF%E7%AC%AC%E4%B8%89%E7%AB%A0_%E5%85%B1%E4%BA%AB%E5%AF%B9%E8%B1%A1.png
)

## 第五章(构件块) ##
### ConcurrentHashMap与HashMap的区别 ###

### 锁的种类 ###
 
### 生产者和消费者模式 ###
   
#### 阻塞队列的特点 ####
1. 提供了阻塞的take和put方法，阻塞的方法，也提供了offer方法，如果不能放则会返回一个失败状态。 
2. 队列可以设置长度，也可以不设置，一般还是要设置。 
3. 很适合生生产者和消费者模式。 

包含如下队列： 

1. LinkedBlockingQueue  
2. ArrayBlockingQueue 
3. PriorityBlockingQueue 
4. SynchronousQueue  
 
####  Deque和BlockingDeque  ####

特点：   
1. Queue和BlockingQueue的扩展，是个双端队列,允许高效的移除和插入到尾和头。    
2. 实现类有ArrayDeque 和 LinkedBlockingDeque。     
3.  可以实现窃取对方的末队列元素，速度更快。     
 
### 恢复中断的方法 ###

````java 
Thread.currentThread().interrupt(); 
````  

### Synchronizer ###
结构特性：
1. 他们封闭状态，而这些状态决定着线程执行到在某一点时通过还是被迫等待 。
2. 他们还提供操控状态的方法，以及高效的等待Synchronizer进入到期待状态的方法。   

#### 封锁 ####
CountDownLatch的用法 
>await() 使当前线程在锁存器倒计数至零之前一直等待，除非线程被中断。 
>countDown() 递减锁存器的计数，如果计数到达零，则释放所有等待的线程。 

####  FutureTask ####
 Preloader.java

####  信号量 ####
 BoundedHashSet.java 
#### 关卡 ####
闭锁等待的是某类事件，关卡是等待的线程。并行计算用得比较多。
类似描述为：我们每个人6点在肯德基见，到了以后不见不散，之后再决定下一步怎么走。

````java
    private final Board mainBoard;
    private final CyclicBarrier barrier;
    private final Worker[] workers;
    
    public CellularAutomata(Board board)
    {
        this.mainBoard = board;
        int count = Runtime.getRuntime().availableProcessors();
        this.barrier = new CyclicBarrier(count, new Runnable()
        {
            public void run()
            {
                mainBoard.commitNewValues();
            }
        });
        this.workers = new Worker[count];
        for (int i = 0; i < count; i++)
            workers[i] = new Worker(mainBoard.getSubBoard(count, i));
    }
    
    private class Worker implements Runnable
    {
        private final Board board;
        
        public Worker(Board board)
        {
            this.board = board;
        }
        
        public void run()
        {
            while (!board.hasConverged())
            {
                for (int x = 0; x < board.getMaxX(); x++)
                    for (int y = 0; y < board.getMaxY(); y++)
                        board.setNewValue(x, y, computeValue(x, y));
                try
                {
                    barrier.await();
                }
                catch (InterruptedException ex)
                {
                    return;
                }
                catch (BrokenBarrierException ex)
                {
                    return;
                }
            }
        }
        
        private int computeValue(int x, int y)
        {
            // Compute the new value that goes in (x,y)
            return 0;
        }
    }
    
    public void start()
    {
        for (int i = 0; i < workers.length; i++)
            new Thread(workers[i]).start();
        mainBoard.waitForConvergence();
    }
    
    interface Board
    {
        int getMaxX();
        
        int getMaxY();
        
        int getValue(int x, int y);
        
        int setNewValue(int x, int y, int value);
        
        void commitNewValues();
        
        boolean hasConverged();
        
        void waitForConvergence();
        
        Board getSubBoard(int numPartitions, int index);
    }
    
````
## task ##

## 取消与关闭 ##
### 取消 ###
任务中断：
Thread的interrupt处理的几个方法：
public void interrupt() :  执行线程interrupt事件
public boolean isInterrupted() : 检查当前线程是否处于interrupt
public static boolean interrupted() ： check当前线程是否处于interrupt，并重置interrupt信息。类似于resetAndGet()

理解为：
1. 每个线程都有一个interrupt status标志位，用于表明当前线程是否处于中断状态
2. 一般调用Thread.interrupt()会有两种处理方式
遇到一个低优先级的block状态时，比如object.wait(),object.sleep(),object.join()。它会立马触发一个unblock解除阻塞，并throw一个InterruptedException。
其他情况，Thread.interrupt()仅仅只是更新了status标志位。然后你的工作线程通过Thread.isInterrrupted()进行检查，可以做相应的处理，比如也throw InterruptedException或者是清理状态，取消task等。
