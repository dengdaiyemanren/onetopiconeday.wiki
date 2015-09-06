== 介绍 == 
性能问题产生的原因各种各样，表现症状有内存占用过大，CPU占用过高，CPU占用过低，IO占用过高。这里从工具的角度来看分析这些问题。

== 内存问题 ==
=== 内存介绍 ===
内存分为几个块：
看看虚拟机配置参数：
—————
Weblogic容器/home/ccweb01/crm/ccwls/bin/setDomainEnv.sh 文件中，（jboss容器，和其他容器请自己类推）
if [  "x${SERVER_NAME}" != "xAdminServer" ];then
MEM_ARGS="-Xms4096m -Xmx4096m -Xmn2048m -XX:MaxPermSize=1024m"
export MEM_ARGS
fi
____

根据目前的配置可以看到:
.xms(初始堆) 和xmx(最大堆) 的区域大小相等，（放对象的地方）。
.xmn（年轻代）为此处的大小是（eden+ 2 survivor space)，和-XX:NewSize=2048m意思是一样的。
.-XX:MaxPermSize=1024m 持久代最大值（静态编译代码的地方）。

=== outOfMemory产生 ===

按照理论上描述outOfMemory有3类

. java.lang.OutOfMemoryError：heap space或者空 (堆内存不足) 最常见的一类：产生原因有
a、堆空间确实不能满足系统的数据加载要求，设置过小，会产生溢出情况，（crm本身的配置是够了的。）
b、程序加载了大对象是堆空间溢出。（最常见）。

. java.lang.OutOfMemoryError: PermGen space (PermGen内存足) （和MaxPermSize 有关，假如出现这种日志，那就可以考虑直接扩展这个值的大小）。
解释： 
这个错误有时也会有，可以观察PermGen 区域的位置，是不是过大，假如过高的话适当调大MaxPermSize 参数，还不行的话需要考虑是不是应该加载了过多的包。

. java.lang.OutOfMemoryError: unable to create new native thread 线程栈不够用了，不能创建新的线程
遇见的概率相对较低，-Xss参数控制，查看是否存在线程死锁的情况。

=== 工具分析 ===
==== 参数设置 ====
-XX:+HeapDumpOnOutOfMemoryError 
系统在outOfMemory的时候会产生heapdump文件在/home/CRM96/crm/tomcat目录，可以用 find  . –name  “*.hprof“命令搜索。
文件格式如：
默认文件格式为：java_<pid>_<date>_<time>_heapDump.hprof
==== 工具介绍  MemoryAnalyzer ====

. 一般生成的dump文件相对而言比较的大，在本机分析会比较占用资源，所以一般在服务器环境上进行分析比较好，注意，不要在生产环境直接操作，可以下载dump文件到一台空闲机器上进行分析。
. 在终端运行需要安装xmanager 工具
. xstart启动
. 上传MemoryAnalyzer 到服务器上去，修改mat启动占用的内存大小，可以
MemoryAnalyzer.ini 文件中 -Xmx1024m 修改为-Xmx10240m，
添加执行权限 chmod a+x  *
启动 ./MemoryAnalyzer
. 打开heapdump文件：

找到最有可能导致内存泄露的元凶，通常也就是消耗内存最多的对象。
接下来，进一步去查看这个内存消耗大户的具体情况，看看是否有什么异常的行为。
 
看图可以知道占用了99%的内存，那就要重点去分析这个地方。
点击detail按钮可以看到
最短路径，从根元素到内存消耗聚集点的最短路径
内存消耗聚集对象信息
此外，直接查看大对象占用的比例也很容易看出是否是由大对象引用造成的问题：
点击 ，查看内存分配树
看占用比例，我们可以看到有个占用89.98%的线程，一层层展开，相信会找到你熟悉的代码调用路径。

=== 其他介绍 ===
有时内存足够大，还足以达到oom的程度，我们想中间去产生个heapdump文件来分析下，怎么办呢？ 用jmap命令
____
jmap -dump:file=test.hprof   pid
____

可以看看jmap的帮助

== CPU问题 ==
=== 产生的原因 ===

引用下luqi写的文档：
造成CPU使用率过高的主要原因包括：

. 代码中存在死循环；
. 效率低下导致CPU使用率高；
. 频繁FULL GC；
. JAVA代码中调用的本地方法JNI导致CPU使用率过高；
. 业务量太大，瓶颈在于硬件的处理能力上，反映就是CPU使用率很高；
. JDK的BUG导致死循环；

在遇到CPU使用率过高的情况下，可以进行人工日志采集分析，也可以调用aixperf.sh脚本获取相关信息，
分析步骤如下：

. top +H或者观察AIXPERF.SH脚本生成的sleep.prof查看每个线程消耗的CPU，获取最消耗CPU的本地线程ID。而这个线程号使用的是十进制来表示，而JAVA线程堆栈中的线程NID（本地线程ID）都是用16进制来表示，需要进行转换。
. KILL -3获取JAVA线程堆栈信息或者通过AIXPERF脚本获取一个时段（如1分钟内，每隔20秒生成一个）的JAVACORE文件。
. 在JAVA线程堆栈中查找第一步获取的线程ID，如果找到该线程，并且正在执行纯JAVA代码，说明是该JAVA代码导致cpu过高；如果该线程正在执行本地代码，说明CPU过高的问题代码在JNI调用中；如果找不到，则有可能是JNI调用中重新创建的新线程或者是由JAVA虚拟机自身造成的CPU过高，如频繁的FULL GC或者虚拟机BUG。

读懂堆栈信息：
主要来谈谈如何快速的定位这些CPU过高的问题。

如何看懂这些线程信息
假如获取了一段线程信息，如何知道瓶颈在哪里？线程有如下几种状态：
____
NEW:
A thread that has not yet started is in this state
RUNNABLE:
A thread executing in the Java virtual machine is in this state.
当start()方法被调用时，线程就进入RUNNABLE状态。此时的线程可能正在运行，也可能没有运行。
BLOCKED:
A thread that is blocked waiting for a monitor lock 
        is in this state. 
____

受阻塞并且正在等待监视器锁的某一线程的线程状态。

下列情况会进入阻塞状态：
. 等待某个操作的返回，例如IO操作，该操作返回之前，线程不会继续下面的代码。
. 等待某个“锁”，在其他线程或程序释放这个“锁”之前，线程不会继续执行。
. 等待一定的触发条件。
. 线程执行了sleep方法。
. 线程被suspend()方法挂起。

一个被阻塞的线程在下列情况下会被重新激活：
. 执行了sleep()方法，睡眠时间已到。
. 等待的其他线程或程序持有的“锁”已被释放。
. 正在等待触发条件的线程，条件得到满足。
. 执行了suspend()方法，被调用了resume()方法。
. 等待的操作返回的线程，操作正确返回。
____
WAITING:
   A thread that is waiting indefinitely for another thread to   perform a particular action is in this state
某一等待线程的线程状态。线程因为调用了Object.wait()或Thread.join()而未运行，就会进入WAITING状态。

TIMED_WAITING:
   A thread that is waiting for another thread to perform an action  for up to a specified waiting time is in this state
具有指定等待时间的某一等待线程的线程状态
线程因为调用了Thread.sleep()，或者加上超时值来调用Object.wait()或Thread.join()而未运行，则会进入TIMED_WAITING状态。
TERMINATED:
   A thread that has exited is in this state.
____

***典型案例分析***

如下的堆栈信息：附件
 
结合前面的介绍，再看CPU过高的问题，主要关注runable 和blocked，time-waiting，waiting 及几个状态的线程。也要关注所持有的对象是否存在死锁问题。
看堆栈可以看到正在执行的堆栈持有一个对象，而这个对象被多个线程期望拥有，并且这些线程blocked。
 	
由此大胆猜测这个执行方法存在问题：
____
"pool-7-thread-12" - Thread t@304
   java.lang.Thread.State: RUNNABLE
	at java.util.WeakHashMap.get(WeakHashMap.java:355)
	at org.aspectj.weaver.World$TypeMap.get(World.java:967)
	at org.aspectj.weaver.World.resolve(World.java:250)
____

直接定位到最低层的方法，这个问题有时是业务代码写得不恰当而起，有时就是底层代码的问题，像这个问题最后定位为org.aspectj.weaver 这个包使用了weakHashMap所致，而hashMap之类的map在多线程的条件下是线程不安全的，引发了死锁，这个原因可以自己去上网看看。

=== 如何获取堆栈信息 ===

获取堆栈信息的方法有：

. kill -3 pid 获取（现场环境使用）
. 工具获取（现场环境使用）（aixperf和linperf脚本）
. 实时查看（visualVM，推荐内部压力测试使用）：

下面具体说说这几个工具的使用：
____
A、kill -3 pid
首先找到pid 
Ps –ef | grep CRM96
CRM96     16432      1  0 Jun05 pts/3    00:14:20 /usr/jdk/jre/bin/java -Dnop -DCATALINA_STARTUP_CHECKER_FLAG=/home/CRM96/crm/tomcat/temp1a0b/HwEoLrLlOd.tcatpid -Djava.util.logging.manager=org.apache.juli.ClassLoaderLogManager -Djboss.server.log.dir=/home/CRM96/crm/crmlog -Dcrm_log_path=/home/CRM96/crm/crmlog -Dcrm.

再 kill -3 16432   
Tomcat 下面输出在/home/CRM96/crm/crmlog/console.log 下面
Weblogic 下面输出在/home/ccweb01/crm/crmlog/console_app.log 下面
Jboss 下面输出在(待验证)下面
假如用了nohup 启动的话，应该会输出到nohup.out下面
获取了堆栈信息，知道当前运行的堆栈是什么，单不一定是你需要的，需要判断你是否获取到了你想要的那个时刻的堆栈。
____
____
B、脚本使用，这里介绍linperf.sh ，其他aix下面的也类似。
linperf.sh 其实也是kill -3 命令，只是这个工具可以把你想要的堆栈信息打包，便于下载分析，也是可以定时循环获取堆栈信息，默认设置为120s ,可以修改linperh文件自己定义，JAVACORE_INTERVAL=120。如下：
最后解压出来有如下几个文件：
____

Javacore 文件还是和kill -3 的命令输出的地方一致，根据linperf.sh 文件中的描述

____
SCRIPT_SPAN=240          # How long the whole script should take. Default=240 s
总共运行240s
JAVACORE_INTERVAL=120    # How often javacores should be taken. Default=120s
120 生成一个javacore文件
实际输出的是3个core文件 240/120 +1 = 3 ,输出总体描述查看screen.out文件。
____

着重看这几个文件：
topdasH.16432.out ，和javacore文件。（javacore文件附件，topdasH.16432.out）

topdasH.16432.out 文件会描述整个java 应用程序中最费CPU的线程id，通过这个线程ID可以在javacore文件中找到对应的线程。
换算关系为：topdasH.16432.out 的pid为10进制，console.log里面打印的是16进制数字。 
（windows自带计算器可以帮你）。
 
查看整体来观察CPU居高不下的线程id，来观察是否是你需要的堆栈信息。

C、visualVM （推荐在非生产环境使用这个来监控运行情况）
visualVM是sun自带的一个强大的可视化工具，可以监控整个java的运行情况，包含CPU,内存情况。jprofile
一）安装要求：
1）安装要求开启jmx 远程端口，注意生产环境是安全要求是禁止开启的。(可以直接在linux上直接打开visualVM)
虚拟机的启动参数添加如下参数
-Djava.rmi.server.hostname=10.132.78.61
-Dcom.sun.management.jmxremote.port=9689 -Dcom.sun.management.jmxremote.authenticate=false -Dcom.sun.management.jmxremote.ssl=false 
  Tomcat:文件CRM96:/home/CRM96/crm/tomcat/bin/setvmargs.sh 
 文件中添加：

2）修改visualVM的运行的java程序路径：etc/visualvm.conf 文件中：
visualvm_jdkhome="T:\tools_3rd\jdk\jdk1.6.0_75"
3）内存运行情况
4）线程信息以及堆栈信息 
5）CPU占用信息

== 数据库问题 ==
////
1、产生的原因：
2、工具介绍：
http://3ms.huawei.com/hi/bbs/1107417.html	

http://3ms.huawei.com/hi/blog/17113_303839.html

CRM sql定位工具
http://3ms.huawei.com/hi/group/1502661/wiki_3024697.html
////