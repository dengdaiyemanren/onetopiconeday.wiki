----
* [按值引用](#按值引用的意思)  
* [final](#final 的意思)  
* [transient](#transient)
  
---
## 按值引用的意思  ##

参考：
http://blog.csdn.net/zzp_403184692/article/details/8184751

“在Java里面参数传递都是按值传递”这句话的意思是：按值传递是传递的值的拷贝，按引用传递其实传递的是引用的地址值，所以统称按值传递。

在Java里面只有基本类型和按照下面这种定义方式的String是按值传递，其它的都是按引用传递。就是直接使用双引号定义字符串方式：String str = Java

## final 的意思 ##

http://www.cnblogs.com/dolphin0520/p/3736238.html

## transient ##
http://blog.csdn.net/zxl315/article/details/5359151 
```java
private transient Object monitor = new Object(); 
```