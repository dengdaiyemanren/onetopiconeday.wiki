* [springcore_task](#task)
  * [概述](#概述)
  * [类图](#类图)
* [springcore_type](#type)
* [springcore_io](#io) 

----
## task ##
### 概述 ###
根据task的任务分为同步和异步task,实际是线程的包裹，继承于Executor接口，同步task是直接对线程的执行，异步task引入了Future<?> submit(Runnable task) 方法，可通过Future 参考task的执行情况，可以操作线程。
### 类图 ###
[springcore-task](https://github.com/dengdaiyemanren/java/blob/master/resource/picture/spring/springcore_task.png)
## type ##

## io ##
