# HDFS源码分析
## 什么是文件系统？
  一部电影是一个文件，一个应用它也是放在多个文件中... 就像Linux中倡导的一样，一切皆是文件。那么，文件是放在哪了?硬盘，可是硬盘能够告诉操作系统这个文件放在什么地方吗?明显不能，硬盘就是一个仓库，它没有这么智能！这些都是文件系统的功能！是它在帮操作系统管理数据。我们要创建一个文件，文件系统会告诉操作系统，这个文件放在硬盘的什么地方，然后，把文件的一些元信息记录下来 ，以便下次还能可以找到。
## 什么是HDFS？它与Linux, windows的文件系统的差别?
  HDFS是分布式的文件系统。
  这个文件系统它不是只存在于一台机子上，而是在一个集群的环境中。在一个集群的环境中，我们要找到文件位置或者为文件分配位置，这个不就像在操作系统中我们要知道文件在磁盘中位置是一个道理吗?但是，HDFS不同的就是，它关注的不仅数据如何在磁盘中存储，它还要分配机子给文件存储！比如说，上传一部电影到后台，后台就要决定这部电影放在那台或那些机子上，而这部电影电影具体在这台机子上的硬盘怎么存储则是通过调用相应的操作系统的文件系统API！所以，Linux  和 windows的文件系统关心的数据在硬盘上的存储，是建立在硬盘之上的抽象，而HDFS关心的是数据在各个机子上的存储，是建立在linux或windows文件系统上的抽象！
## HDFS系统架构?
![](http://img.blog.csdn.net/20131103173735062?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvbW94aWFvbW9tbw==/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)
### [架构要点](http://blog.csdn.net/xhh198781/article/details/6882455)
1. master/salve架构，一个HDFS集群由一个namenode节点和多个datanode节点组成。
2. namenode节点就是信息库或者中心服务器，存储了几乎所有文件的metadata:文件的命名空间，块位置，块大小。同时，管理客户端对hdfs文件系统的访问!当客户端要读文件的时候，就得首先与namenode通信获得这个文件的存储位置，然后才能到相应的节点读数据。
3. datanode节点则是实际存储数据的地方，文件以块的方式存储。当客户端知道文件所处的位置后，就会与相应的datanode通信，从它这里读取数据。还有一点，就是怎么知道datanode与namenode的连接仍然有效了，比如说，网络故障，datanode与namenode失去联系了？datanode会周期性的发送心跳给namenode。
4. 客户端，namenode , datanode这三个进程间通信(IPC) ： RPC(clinet/server)。
5. _我觉得这个过程就像外校同学(client)来食堂吃饭,他首先去买票，买票的那个阿姨就是namenode , 它哪里有所有窗口的菜单，价格 ，以及具体位置(metadata) , 外校同学告诉阿姨要吃啥(文件的名字) , 然后付钱，阿姨则把票给他，并告诉他在按个窗口，然后就是同学自己去窗口(datanode)打饭了 ^^_

## RPC 原理与代码剖析？
1. DistributedFileSystem ---> DFSClient (dfs) ---> ClientProtocol(proxy , namenode)
   通过HDFS的java api操作是，首先获得FileSystem , 初始话这些对象。其中，proxy对象的生成默认是通过JDK提供的动态代理机制实现的，所以可以重点关注它InvocatinHandler实现类!
2. translator类 ： 转换类，方法调用转换成RPC call 

## HDFS读写操作过程及源码剖析? 