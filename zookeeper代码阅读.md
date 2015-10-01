## 数据结构 ##
Request.java
```java
    public final long sessionId;

    public final int cxid; //客户端事务ID

    public final int type;

    public final ByteBuffer request;

    public final ServerCnxn cnxn; //Server和Client端的连接对象

    public TxnHeader hdr;

    public Record txn;

    public long zxid = -1;//ZooKeeper事务ID

    public final List<Id> authInfo;

    public final long createTime = System.currentTimeMillis();
    
    private Object owner;
    
    private KeeperException e;
```

QuorumPacket类型对象：用于ZooKeeper服务器之间传递的数据包。
```
  private int type;
  private long zxid;
  private byte[] data;

数据包的数据: 
在Leader.REQUEST中，数据依次如下： 
Request.sessionId 
Request.cxid 
Request.type 
Request.request 
在Leader.PROPOSAL中，数据依次如下： 
Request.hdr 
Request.txn 
在Leader.ACK中，为null 
在Leader.COMMIT中，为null
```