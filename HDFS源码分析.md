# HDFS源码分析
## 什么是文件系统？
  数据(文件)的管理者。
  一部电影是一个文件，一个应用它也是放在多个文件中... 就像Linux中倡导的一样，一切皆是文件。那么，文件是放在哪了?硬盘，可是硬盘能够告诉操作系统这个文件放在什么地方吗?明显不能，硬盘就是一个仓库，它没有这么智能！这些都是文件系统的功能！是它在帮操作系统管理数据。当我们创建，删除，修改，查找...都是文件系统在帮我们进行操作!

## 什么是HDFS？它与Linux, windows的文件系统的差别?
* HDFS是分布式的文件系统。将固定于某个地点的某个文件系统，扩展到任意多个地点/多个文件系统，众多的节点组成一个文件系统网络。每个节点可以分布在不同的地点，通过网络进行节点间的通信和数据传输。人们在使用分布式文件系统时，无需关心数据是存储在哪个节点上、或者是从哪个节点从获取的，只需要像使用本地文件系统一样管理和存储文件系统中的数据。
* 通俗的说，这个文件系统管理的资源它不是只存在于一台机子上，而是在一个集群的环境中，机子之间通过网络进行通信。在一个集群的环境中，我们要找到文件位置或者为文件分配位置，这个不就像在操作系统中我们要知道文件在磁盘中位置是一个道理吗?但是，HDFS不同的就是，它关注的不仅数据如何在磁盘中存储，它还要分配机子给文件存储！比如说，上传一部电影到后台，后台就要决定这部电影放在那台或那些机子上，而这部电影电影具体在这台机子上的硬盘怎么存储则是通过调用相应的操作系统的文件系统API！
* 所以，Linux  和 windows的文件系统关心的数据在硬盘上的存储，是建立在硬盘之上的抽象，而HDFS关心的是数据在各个机子上的存储，是建立在linux或windows文件系统上的抽象！

## HDFS系统架构?
![](http://img.blog.csdn.net/20131103173735062?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvbW94aWFvbW9tbw==/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)
### [架构要点](http://blog.csdn.net/xhh198781/article/details/6882455)
* master/salve架构
  - 一个HDFS集群由一个namenode节点和多个datanode节点组成。

* 元数据与数据分离
  - namenode节点就像信息库或者中心服务器，存储了几乎所有文件的metadata:文件的命名空间，块位置，块大小等等。任何对文件系统名字空间或属性的修改都将被NameNode记录下来。NameNode会负责执行与文件系统命名空间的操作，包括打开、关闭、重命名文件或目录。它同时还要负责决定数据块到DataNode的映射。当客户端要读文件的时候，就得首先与namenode通信获得这个文件的存储位置，然后才能到相应的节点读数据。
   - datanode节点则是实际存储数据的地方，文件以块的方式存储。当客户端知道文件所处的位置后，就会与相应的datanode通信，从它这里读取数据，这样的话，数据就不会经过namenode节点，减少了它的负载。还有一点，datanode会周期性的发送心跳给namenode，证明与namenode间的连接仍然有效。

* 移动计算比移动数据更划算
  - HDFS中数据是分布在多台机子中的，如果对客户端的请求进行计算的时候，要首先将数据汇总到一台机子上来再计算，那么可想而知，这中间的代价有多高，而且效率低下，尤其还是大数据！而移动计算，则是在分布计算再汇总即可！就像求10000000000数据中的最大值，而这些数据分布在100机子，那么就可以先求出没太机子的最大值，最后在汇总100个数据就可以！所以，传100个数据与传100000000个数据，那个更划算了.

* 通信
  - 客户端，namenode , datanode这三个进程间通信(IPC) : RPC(clinet/server)。
    * （Client）Datanode / Namenode（Server）--- DataNodeProtocol
    * （Client）DFS Client / Namenode（Server）--- ClientProtocol
    * （Client）DFS Client / Datanode（Server）
    * （Client）Datanode A / Datanode B（Server） 

 _我觉得这个过程就像外校同学(client)来食堂吃饭,他首先去买票，买票的那个阿姨就是namenode , 它哪里有所有窗口的菜单，价格 ，以及具体位置(metadata) , 外校同学告诉阿姨要吃啥(文件的名字) , 然后付钱，阿姨则把票给他，并告诉他在按个窗口，然后就是同学自己去窗口(datanode)打饭了 ^^_

## RPC 原理与代码剖析？
什么是RPC通信?
  - 客户端与服务端基于自定义的协议进行通信，这个协议就可以理解成要代理接口及其方法，而通信就是客户端的代理对象调用接口中的方法，而实际上是通过网络把方法信息传递给服务端，服务端调用再把结果返回，但是这一切对用户都是透明，它并不知道远程调用这一回事，这就是我理解的RPC通信。
可以说，RPC是HDFS最核心的地方，因为你客户端要读数据，就得通过基于ClientProtocol协议的RPC与NameNode通信，生成JDK动态代理对象，然后调用
相应的方法，不过这里我要一个疑问，客户端是吧方法信息基于网络传递给了服务端，然后服务端通过反射调用相应的方法，将结果返回，传递给客户端?
现在最疑问的地方就是这个是怎么服务端的实现方法是怎么被调用的?

### RPC交互图
![RPC交互图](http://pic002.cnblogs.com/images/2012/378302/2012022421324074.jpg)
### RPCserver端架构图
![RPC架构](http://dl.iteye.com/upload/attachment/562552/e23d9744-85f4-3c22-aafb-33d09a36ab34.jpg)

### 架构分析
1. 客户端代理对象的生成在获取FileSystem的过程中：
* 对象间的关系：
 DistributedFileSystem ---> DFSClient (RPC Client) ---> ClientProtocol(proxy , namenode)
* 具体代码分析: -- > 见iteye博客
* ipc.ProtocolProxy -- 这个才是代理类吗?
 `a class wraps around a server's proxy, containing a list of its supported methods. A list of methods with a value of null indicates that the client and server have the same protocol.`

* ipc 包中RPC , Client ， ProtoBufRpcEngine 
   - Client就是实际工作的类,客户端生成的代理对象通过调用这个类的方法,来与服务端交互 , 它里面由两个很重要的内部类，一个是Call,就请求封装成Call对象！为什么要这么做了?这就Vo，这个对象规定了请求，响应，异常，重试次数..
还有一个就是Connection,要知道这个对象继承自Thread,也就是说他的每个一个对象都是一个线程，这也就说明，每一次的连接都是通过一个单独的线程来完成的，它除了建立与服务端的连接外，还将RPC Call传递给服务端！
   - 
    
2. 连接的建立：
3. 服务端接收请求，返回结果：

1. 通过HDFS的java api操作是，首先获得FileSystem , 初始话这些对象。其中，proxy对象的生成默认是通过JDK提供的动态代理机制实现的，所以可以重点关注它InvocatinHandler实现类!
2. translator类 ： 转换类，方法调用转换成RPC call 

## HDFS读写操作过程及源码剖析? 
一次读请求后 nameNode返回给服务端的信息:
 `locations {
  fileLength: 4704
  blocks {
    b {
      poolId: "BP-322167713-127.0.1.1-1432377675256"
      blockId: 1073741882
      generationStamp: 1058
      numBytes: 4704
    }
    offset: 0
    locs {
      id {
        ipAddr: "192.168.80.100"
        hostName: "master"
        datanodeUuid: "a23dd13c-ae99-4b90-9296-6e1942d7cb2c"
        xferPort: 50010
        infoPort: 50075
        ipcPort: 50020
        infoSecurePort: 0
      }
      capacity: 20210962432
      dfsUsed: 684032
      remaining: 14954414080
      blockPoolUsed: 684032
      lastUpdate: 1433558724275
      xceiverCount: 1
      location: "/default-rack"
      adminState: NORMAL
      cacheCapacity: 0
      cacheUsed: 0
    }
    corrupt: false
    blockToken {
      identifier: ""
      password: ""
      kind: ""
      service: ""
    }
    isCached: false
    storageTypes: DISK
    storageIDs: "DS-30fbd681-acd1-486a-b2b5-097f50ca996e"
  }
  underConstruction: false
  lastBlock {
    b {
      poolId: "BP-322167713-127.0.1.1-1432377675256"
      blockId: 1073741882
      generationStamp: 1058
      numBytes: 4704
    }
    offset: 0
    locs {
      id {
        ipAddr: "192.168.80.100"
        hostName: "master"
        datanodeUuid: "a23dd13c-ae99-4b90-9296-6e1942d7cb2c"
        xferPort: 50010
        infoPort: 50075
        ipcPort: 50020
        infoSecurePort: 0
      }
      capacity: 20210962432
      dfsUsed: 684032
      remaining: 14954414080
      blockPoolUsed: 684032
      lastUpdate: 1433558724275
      xceiverCount: 1
      location: "/default-rack"
      adminState: NORMAL
      cacheCapacity: 0
      cacheUsed: 0
    }
    corrupt: false
    blockToken {
      identifier: ""
      password: ""
      kind: ""
      service: ""
    }
    isCached: false
    storageTypes: DISK
    storageIDs: "DS-30fbd681-acd1-486a-b2b5-097f50ca996e"
  }
  isLastBlockComplete: true
}
`
* 读请求过程:

 ![Read](http://www.flyne.org/wp-content/uploads/2015/04/04.-Hadoop-RPC%E6%9C%BA%E5%88%B6%E5%8F%8AHDFS%E6%BA%90%E7%A0%81%E5%88%86%E6%9E%9010505.png)

* 写请求的过程

![write](http://www.flyne.org/wp-content/uploads/2015/04/04.-Hadoop-RPC%E6%9C%BA%E5%88%B6%E5%8F%8AHDFS%E6%BA%90%E7%A0%81%E5%88%86%E6%9E%9012595.png)
### 参考文献
1. [HDFS架构](http://blog.jobbole.com/34244/)
2. [HDFS架构要点](http://blog.csdn.net/xhh198781/article/details/6882455)
3. [Hadoop RPC机制分析](http://weixiaolu.iteye.com/blog/1504898) (这个好像是之前版本的)