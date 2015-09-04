## 四个要素
1. (Bdec)一条法令（decree)
2. (Bqrm)一个牧师的非空集合(法定人数quorum)
3. (Bvot)一个牧师的集合(所有对法令投赞成票的牧师）
4. (Bbal)表决编号

## 一个有效的表决
**满足3个条件:**

1. B1(β):每轮都有一个唯一编号
2. B2(β):β中任意两轮表决的法定人数集中，至少有一个公共的牧师成员
3. B3(β)：β中的每一轮表决B，如果B的法定人数集合中的任何一个牧师在β中一个更小的表决中投过(赞成)票，那么β的法令与所有这些更小轮表决中的最大的那次表决的法令相同

**正式表述**
![正式表述](https://github.com/dengdaiyemanren/java/blob/master/resource/picture/zookeeper/Paxos%E6%AD%A3%E5%BC%8F%E8%A1%A8%E8%BF%B0.png)

**初级协议投票过程**

![投票过程1](https://github.com/dengdaiyemanren/java/blob/master/resource/picture/zookeeper/%E6%8A%95%E7%A5%A8%E8%BF%87%E7%A8%8B1.png)

![投票过程2](https://github.com/dengdaiyemanren/java/blob/master/resource/picture/zookeeper/%E6%8A%95%E7%A5%A8%E8%BF%87%E7%A8%8B2.png)

**基本协议投票过程**

![投票过程1](https://github.com/dengdaiyemanren/java/blob/master/resource/picture/zookeeper/%E5%9F%BA%E6%9C%AC%E5%8D%8F%E8%AE%AE%E6%8A%95%E7%A5%A8%E8%BF%87%E7%A8%8B1.png)

![投票过程2](https://github.com/dengdaiyemanren/java/blob/master/resource/picture/zookeeper/%E5%9F%BA%E6%9C%AC%E5%8D%8F%E8%AE%AE%E6%8A%95%E7%A5%A8%E8%BF%87%E7%A8%8B2.png)

![投票过程3](https://github.com/dengdaiyemanren/java/blob/master/resource/picture/zookeeper/%E5%9F%BA%E6%9C%AC%E5%8D%8F%E8%AE%AE%E6%8A%95%E7%A5%A8%E8%BF%87%E7%A8%8B3.png)