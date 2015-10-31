----
* [eclipse调试技巧](#eclipse调试技巧)
* [按值和按引用传递](#按值和按引用传递)  
* [final关键字](#final)  
* [transient关键字](#transient)
* [volatile关键字] (#volatile变量)
* [如何判断是中文字符](#如何判断是中文字符) 
* [assert关键字](#assert)

---
## eclipse调试技巧 ##
参考：
http://langgufu.iteye.com/blog/1168366

## 按值和按引用传递 ##

参考：
http://blog.csdn.net/zzp_403184692/article/details/8184751

“在Java里面参数传递都是按值传递”这句话的意思是：按值传递是传递的值的拷贝，按引用传递其实传递的是引用的地址值，所以统称按值传递。

在Java里面只有基本类型和按照下面这种定义方式的String是按值传递，其它的都是按引用传递。就是直接使用双引号定义字符串方式：String str = Java

## final ##

http://www.cnblogs.com/dolphin0520/p/3736238.html

## transient ##
http://blog.csdn.net/zxl315/article/details/5359151 
```java
private transient Object monitor = new Object(); 
```
## volatile变量 ##
有如下特征： 
1. 写可见性  
2. 写操作不保证原子性 
2.1. 写入变量时不依赖变量的当前值，或者单一线程操作 
2.2. 不需要与其他的状态变量共同参与不变约束 
2.3. 访问变量时，没有与其他的原因需要加锁 

## 如何判断是中文字符 ##
参考：
http://www.cnblogs.com/jinc/archive/2013/02/26/2933766.html
```java
private static boolean isChinese(char c) {
        Character.UnicodeBlock ub = Character.UnicodeBlock.of(c);
        if (ub == Character.UnicodeBlock.CJK_UNIFIED_IDEOGRAPHS || ub == Character.UnicodeBlock.CJK_COMPATIBILITY_IDEOGRAPHS
                || ub == Character.UnicodeBlock.CJK_UNIFIED_IDEOGRAPHS_EXTENSION_A || ub == Character.UnicodeBlock.CJK_UNIFIED_IDEOGRAPHS_EXTENSION_B
                || ub == Character.UnicodeBlock.CJK_SYMBOLS_AND_PUNCTUATION || ub == Character.UnicodeBlock.HALFWIDTH_AND_FULLWIDTH_FORMS
                || ub == Character.UnicodeBlock.GENERAL_PUNCTUATION) {
            return true;
        }
        return false;
    }

    // 完整的判断中文汉字和符号
    public static boolean isChinese(String strName) {
        char[] ch = strName.toCharArray();
        for (int i = 0; i < ch.length; i++) {
            char c = ch[i];
            if (isChinese(c)) {
                return true;
            }
        }
        return false;
    }

```

## assert ##
参考文章：
http://lavasoft.blog.51cto.com/62575/43735/

```java
//java -ea 遇到会退出
 assert false;
```
