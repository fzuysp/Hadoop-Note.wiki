# Flume

## 1、Flume概述

### 1.1、Flume定义

- Flume：高可用，高可靠的，**分布式的海量==日志采集==、聚合和传输的系统**。
  - 高可用（failover）、高可靠（事务）、Flume没有集群
- Flume 基于流式架构，灵活简单
  - 流式架构：可以根据需要，动态组成拓扑结构（配置文件）
- ![1546432537728.png](file:///E:/Yes/Hadoop/file:///E:/Yes/Hadoop/images/1546432537728.png)
  - Flume最主要的作用：实时读取服务器本地磁盘的数据，将数据写入到HDFS!
  - 爬虫数据需要进行数据清洗（过滤脏数据），多少脏数据算正常的呢？阿里的指标：万分之一

### 1.2、Flume组成架构*

- ![1546432645699](file:///E:/Yes/Hadoop/images/1546432645699.png)

- ==Event==：==数据传输的基本单位==（将数据封装到Event中），由Header和Byte Payload组成
  - Header：一系列可选的string属性（键值对Map）

  - Byte Payload：装载数据的字节数组（网络传输都是传输字节）

  - ```java
           SimpleEvent event = new SimpleEvent();
           // 设置头
           event.setHeaders(new HashMap<>());
           // 设置装载数据的字节数组
           event.setBody(msg.getBytes());
       ```
- ==Agent==：Flume最小的独立运行单位。
  - 一个Flume就是一个Agent，一个Agent就是一个jvm进程，一个Agent就对应一个配置文件。
  - Agent通过以下组件将Event从一个外部的数据源流入到下一个的目的地：
- ==Source==：对接输入源

  - ==监控（不断轮询）外部数据源的数据，传输给Channel==

    - 外部数据源以Source能够识别的Event类型传输Event给Source

  - Source类型（其实就是能够==识别什么Event类型==）：
    - Avro：支持Avro（RPC）协议
      - Avro是由Hadoop创始人Doug Cutting创建的一种语言无关的数据序列化和RPC框架。
      - RPC(Remote Procedure Call)远程过程调用，它是一种通过网络从远程计算机程序上请求服务，而不需要了解底层网络技术的协议。Hadoop底层都是通过RPC来通讯的，就是一种通讯协议
      - 其实就是==用于Flume多级传输==：

        - Avro Sink传输Avro Event给下一级Agent的Avro Source！

        - 官方说明：

    ![1546481128527](file:///E:/Yes/Hadoop/images/1546481128527.png)

    >In order to flow the data across multiple agents or hops, the sink of the previous agent and source of the current hop need to be avro type with the sink pointing to the hostname (or IP address) and port of the source.

    - Exec：执行linux命令在标准输出上生产数据，往往是tail -F
      - tail -F/f都是监控文件，-F如果出现异常，有重试的机制、-f如果出现异常，直接挂掉
    - Spooling Directory：监控指定目录内数据变更（上传文件）
    - NetCat：监控某个端口，将流经端口的每一个文本行数据作为Event输入
    - 企业中用的最多的Source类型就是exec、spooldir
- ==Channel==：缓存数据 --> ==Event队列==（先进先出）
  - Channel线程安全，可以同时处理几个Source的写入操作和几个Sink的读取操作
  - Channel类型：
    - Memory Channel：内存中队列，适用于不需要关心数据丢失的情景
    - File Channel：将所有Event写到磁盘，在程序关闭或机器宕机的情况下不会丢失数据
- ==Sink==：对接目的地
  - ==Sink不断地轮询Channel中的Event且批量地移除它们==，并将这些Event批量==写入到存储系统==或者==发送到另一个Agent==。
  - Sink类型： 
    - HDFS：数据写入到HDFS
    - Logger：数据写入到日志文件（往往是写到控制台）
      - 可设置为console，启动Flume需另加参数-Dflume.root.logger=INFO,console
    - Avro：数据被转换成Avro event，然后发送到配置的RPC端口上（Avro Source）
    - File Roll：存储数据到本地文件系统
    - HBase：数据写入HBase数据库

### 1.3、Flume事务流程*

![1546433704582](file:///E:/Yes/Hadoop/images/1546433704582.png)

- Channel使用==被动存储机制==，依靠Source完成数据写入（推送）、依靠Sink完成数据读取（拉取）
- Channel是Event队列，先进先出：Source -> EventN,...,Event2,Event1 -> Sink
- Sink是完全事务性的。
  - 在从Channel批量删除数据之前，每个Sink用Channel启动一个事务。
  - 批量Event一旦成功写出到存储系统或下一个Agent，Sink就利用Channel提交事务。
  - 事务一旦被提交，该Channel从自己的内部缓冲区删除Event
- ==Put（推送）事务==流程
  - doPut：将批数据先写入临时缓冲区==putList==
    - 不是来一条Event就处理，是来一批Event才处理 --> ==批数据处理==
  - doCommit：检查Channel内存队列空间是否充足
    - 充足则直接写入Channel内存队列
    - 不足则doRollback回滚数据到putList，等待重新传递
    - 回滚数据指的是putList的Event索引回退到之前
- ==Take（拉取）事务==流程
  - doTake：先将数据取到临时缓冲区==takeList==
  - doCommit：如果数据全部发送成功，则清除临时缓冲区takeList
  - doRollback：数据发送过程中如果出现异常，将临时缓冲区takeList中的数据doRollback归还给Channel内存队列，等待重新传递

### 1.4、Flume Agent内部原理*

![1546434676575](file:///E:/Yes/Hadoop/images/1546434676575.png)

- Interceptor[拦截器]
  - 当我们需要对数据进行过滤时，我们除了在Source、 Channel和Sink进行代码修改之外，Flume为我们提供了拦截器，拦截器也是chain形式的。
  - 拦截器的位置在Source和Channel之间，当我们为Source指定拦截器后，我们在拦截器中会得到Event，根据需求我们可以对Event进行保留还是抛弃，抛弃的数据不会进入Channel中。
  - 往往用于拦截head头、用来日志分类、压缩和非压缩的转换，编码转换等
- **Channel Selectors**[Channel选择器] 类型：【面试题】
  - ==replicating==（默认）：会将Source过来的Events发往所有Channel

    - 其实就是广播，应用场景Channel组，故障转移，一台挂了还有其他的，提高可靠性

  - ==multiplexing==：配置（指定）发往哪些Channel

  - 官方文档：

    >Fan out flow
    >
    >As discussed in previous section, Flume supports fanning out the flow from one source to multiple channels. There are two modes of fan out, replicating and multiplexing. In the replicating flow, the event is sent to all the configured channels. In case of multiplexing, the event is sent to only a subset of qualifying channels. To fan out the flow, one needs to specify a list of channels for a source and the policy for the fanning it out. This is done by adding a channel “selector” that can be replicating or multiplexing. Then further specify the selection rules if it’s a multiplexer. If you don’t specify a selector, then by default it’s replicating:
    >
    >```
    ># List the sources, sinks and channels for the agent
    ><Agent>.sources = <Source1>
    ><Agent>.sinks = <Sink1> <Sink2>
    ><Agent>.channels = <Channel1> <Channel2>
    >
    ># set list of channels for source (separated by space)
    ><Agent>.sources.<Source1>.channels = <Channel1> <Channel2>
    >
    ># set channel for sinks
    ><Agent>.sinks.<Sink1>.channel = <Channel1>
    ><Agent>.sinks.<Sink2>.channel = <Channel2>
    >
    ><Agent>.sources.<Source1>.selector.type = replicating
    >```
    >
    >The multiplexing select has a further set of properties to bifurcate the flow. This requires specifying a mapping of an event attribute to a set for channel. The selector checks for each configured attribute in the event header. If it matches the specified value, then that event is sent to all the channels mapped to that value. If there’s no match, then the event is sent to set of channels configured as default:
    >
    >```
    ># Mapping for multiplexing selector
    ><Agent>.sources.<Source1>.selector.type = multiplexing
    ><Agent>.sources.<Source1>.selector.header = <someHeader>
    ><Agent>.sources.<Source1>.selector.mapping.<Value1> = <Channel1>
    ><Agent>.sources.<Source1>.selector.mapping.<Value2> = <Channel1> <Channel2>
    ><Agent>.sources.<Source1>.selector.mapping.<Value3> = <Channel2>
    >#...
    >
    ><Agent>.sources.<Source1>.selector.default = <Channel2>
    >```
    >
    >The mapping allows overlapping the channels for each value.
    >
    >The following example has a single flow that multiplexed to two paths. The agent named agent_foo has a single avro source and two channels linked to two sinks:
    >
    >```
    ># list the sources, sinks and channels in the agent
    >agent_foo.sources = avro-AppSrv-source1
    >agent_foo.sinks = hdfs-Cluster1-sink1 avro-forward-sink2
    >agent_foo.channels = mem-channel-1 file-channel-2
    >
    ># set channels for source
    >agent_foo.sources.avro-AppSrv-source1.channels = mem-channel-1 file-channel-2
    >
    ># set channel for sinks
    >agent_foo.sinks.hdfs-Cluster1-sink1.channel = mem-channel-1
    >agent_foo.sinks.avro-forward-sink2.channel = file-channel-2
    >
    ># channel selector configuration
    >agent_foo.sources.avro-AppSrv-source1.selector.type = multiplexing
    >agent_foo.sources.avro-AppSrv-source1.selector.header = State
    >agent_foo.sources.avro-AppSrv-source1.selector.mapping.CA = mem-channel-1
    >agent_foo.sources.avro-AppSrv-source1.selector.mapping.AZ = file-channel-2
    >agent_foo.sources.avro-AppSrv-source1.selector.mapping.NY = mem-channel-1 file-channel-2
    >agent_foo.sources.avro-AppSrv-source1.selector.default = mem-channel-1
    >```
    >
    >The selector checks for a header called “State”. If the value is “CA” then its sent to mem-channel-1, if its “AZ” then it goes to file-channel-2 or if its “NY” then both. If the “State” header is not set or doesn’t match any of the three, then it goes to mem-channel-1 which is designated as ‘default’.
    >
    >...

- **Sink Processors**[Sink处理器] 类型：

  - ==failover --> 高可用==（测试后发现：只让其中一个工作，如果这个挂了，另一个立马顶替 --> 热备）
  - ==load_balance --> 负载均衡==

### 1.5、Flume参数调优

- 【面试题】
- Source 
  - 增加Source个数（使用Tair Dir Source时可增加FileGroups个数）可以增大Source读取数据的能力
    - 例如：当某一个目录产生的文件过多时需要将这个文件目录拆分成多个文件目录，同时配置好多个 Source以保证Source有足够的能力获取到新产生的数据。 
  - batchSize参数决定Source一次批量运输到Channel的Event条数，适当调大这个参数可以提高Source搬运Event到Channel时的性能。
- Channel 
  - type选择memory时Channel的性能最好，但是如果Flume进程意外挂掉可能会丢失数据。
  - type选择file时Channel的容错性更好，但是性能上会比memory Channel差。 使用file Channel时 dataDirs配置多个不同盘下的目录可以提高性能。 
  - capacity参数决定Channel可容纳最大的Event条数。
  - transactionCapacity参数决定每次Source往Channel里面写的最大Event条数和每次Sink从Channel 里面读的最大Event条数。transactionCapacity需要大于Source和Sink的batchSize参数。
    - 我认为transactionCapacity应该就是临时缓冲区的容量大小
- Sink 
  - 增加Sink的个数可以增加Sink消费Event的能力。Sink也不是越多越好够用就行，过多的Sink会占用系统资源，造成系统资源不必要的浪费。 
  - batchSize参数决定Sink一次批量从Channel读取的Event条数，适当调大这个参数可以提高Sink从Channel搬出Event的性能。

## 2、安装

- 上传、解压flume安装包、并修改目录名为flume

  ```
  tar -zxvf apache-flume-1.7.0-bin.tar.gz -C /opt/module/
  cp -r apache-flume-1.7.0-bin flume
  ```

- 配置flume-env.sh

  - 将flume/conf下的flume-env.sh.template文件修改为flume-env.sh

    ```
    cp flume-env.sh.template flume-env.sh
    ```

  - 在flume-env.sh文件中配置JAVA_HOME

    ```
    export JAVA_HOME/opt/module/jdk1.8.0_121/
    ```


## 3、企业开发案例

### 3.0、Flume开发套路

- 根据业务需求，分析Flume的拓扑结构

- 创建Agent配置文件，参考http://flume.apache.org/FlumeUserGuide.html
  - 查阅官方文档，根据Agent组件类型来配置属性

  - 注意：

    > Required properties are in **bold**

    - 即==官方文档中加粗的属性为必配属性==（即没有默认值，需手动指定），其余属性根据业务需求选配！
    - 小技巧：到官方文档，可直接ctrl + f查找组件类型，例如直接查找exec source、hdfs sink等
    - ==属性值尤其是type可以直接参考官方文档的Desciption==
    - 常用组件类型的配置属性可参考以下企业开发案例

- **Agent配置文件格式**

  ```shell
  # 首先为agent组件命名
  # agent本身的命名在配置文件中无需声明，直接使用一个an即可
  # 在开启Flume的命令中，通过-n或--name声明agent的命名，注意必须得和指定的配置文件中an一致
  # 否则虽然不显示报错，但实则已经无法正常运行Flume
  # 且如果有多个agent配置文件一起运行，各个配置文件中的an必须不一样，但每个配置文件中的组件名不做要求
  # 注意组件末尾都是s，所以如果有多个，以空格隔开，批量命名
  a1.sources=r1 ... rn
  a1.channels=c1 ... cn
  a1.sinks=k1 ... kn
  
  # 然后参考官方文档，分别为agent组件配置属性
  a1.sources.r1.属性=xxx
  ...
  a1.sinks.k1.属性=xxx
  ...
  a1.channels.c1.属性=xxx
  ...
  
  # 最后将source、sink和channel连接起来 --> 拓扑结构
  a1.sources.r1.channels=c1
  ...
  a1.sinks.k1.channel=c1
  ...
  ```

- 注意：
  - ==一个Agent对应一个配置文件==
  - source组件的必选属性中有channels，有s代表==一个Source可以连接多个Channel==
  - sink组件的必选属性中有channel，没有s代表==一个Sink只能连接一个Channel==
  - 不需要死记硬背这些属性配置，学会使用官方文档即可，各个版本的配置不一样。

- 开启Flume

  ```shell
  # 通常在Flume根目录下开启Flume
  bin/flume-ng agent --conf conf/ --conf-file job/flume-source_type-sink_type.conf --name an
  # --conf --> -c：Flume配置文件目录
  # --conf-file --> -f：Flume本次启动读取的agent配置文件的地址，Flume根据这个配置文件开启监控
  #	--跟长参数，长参数后面跟的-就类似Java的驼峰命名：confFile
  # --name --> -n：给agent命名
  ```

### 3.1、监控端口数据

- 官方案例，仅做测试使用，开发不用

- 案例需求：

  - ![1546430677891](file:///E:/Yes/Hadoop/images/1546430677891.png)

- 操作步骤

  - 安装telnet工具

    ```
    sudo rpm -ivh xinetd-2.3.14-40.el6.x86_64.rpm
    sudo rpm -ivh telnet-0.17-48.el6.x86_64.rpm
    sudo rpm -ivh telnet-server-0.17-48.el6.x86_64.rpm
    ```

  - 判断44444端口是否被占用

    ```
    sudo netstat -tunlp | grep 44444
    ```

  - netstat命令是一个监控TCP/IP网络的非常有用的工具，它可以显示路由表、实际的网络连接以及每一个网络接口设备的状态信息。基本语法：netstat [选项] 

    - 选项参数：

      ```
      -t或--tcp：显示TCP传输协议的连线状况； 
      -u或--udp：显示UDP传输协议的连线状况；
      -n或--numeric：直接使用ip地址，而不通过域名服务器； 
      -l或--listening：显示监控中的服务器的Socket； 
      -p或--programs：显示正在使用Socket的程序识别码和程序名称；
      ```

  - 创建Agent配置文件flume-telnet-logger.conf

    - 配置文件名，和配置文件所在的路径都是随意没有强制要求的。
      但是最好名字应该体现业务需求，放置配置文件的目录可以放在Flume的根目录下

    ```
    cd /opt/module/flume
    mkdir job
    cd job
    touch flume-telnet-logger.conf
    ```

    ```shell
    # example.conf: A single-node Flume configuration
    
    # Name the components on this agent 
    a1.sources = r1    
    a1.sinks = k1  
    a1.channels = c1
    
    # Describe/configure the source
    # -----------------
    # | NetCat Source |
    # -----------------
    a1.sources.r1.type = netcat
    # netcat Source监听只能监听本机！且得先开启Flume，telnet才能向44444端口发送数据，telnet可以是其他主机！
    a1.sources.r1.bind = localhost
    a1.sources.r1.port = 44444
    
    # Describe the sink
    # ---------------
    # | Logger Sink |
    # ---------------
    a1.sinks.k1.type = logger
    
    # Use a channel which buffers events in memory
    # ------------------
    # | Memory Channel |
    # ------------------
    a1.channels.c1.type = memory
    # capacity参数决定Channel可容纳最大的Event条数
    a1.channels.c1.capacity = 1000
    # transactionCapacity参数决定每次Source往Channel里面写的最大Event条数 和 每次Sink从Channel里面读的最大Event条数。transactionCapacity需要大于Source和Sink的batchSize参数。
    a1.channels.c1.transactionCapacity = 100
    
    # Bind the source and sink to the channel
    a1.sources.r1.channels = c1
    a1.sinks.k1.channel = c1
    ```

  - 开启Flume监听端口

    ```shell
      bin/flume-ng agent -c conf/ -f job/flume-telnet-logger.conf -n a1
      -Dflume.root.logger=INFO,console
      # -D表示Flume运行时动态修改flume.root.logger参数属性值
      # 并将控制台日志打印级别设置为INFO级别。日志级别包括：LOG、INFO、WARN、ERROR
    ```

  - 使用telnet工具向本机的44444端口发送内容

    ```
    telnet localhost 44444
    # 注意：telnet后跟的主机名或ip地址要和agent配置文件的一致。
    # 常犯错误：如果agent配置文件配置的是localhost，则解析的127.0.0.1，就无法解析hadoop102，就会显示Connection refused！
    ```
### 3.2、实时读取本地文件到HDFS

- 案例需求：

  - ![](file:///E:/Yes/Hadoop/images/1546430751484.png)

- 操作步骤：

  - 配置HADOOP_HOME环境变量：如果要sink到HDFS，Flume需要HADOOP的相关jar包，所以务必配置HADOOP_HOME环境变量，然后Flume可以通过HADOOP_HOME找到需要的jar包

  - 创建flume-file-hdfs.conf文件

    ```shell
      # Name the components on this agent
      a2.sources = r2
      a2.sinks = k2
      a2.channels = c2
      
      # Describe/configure the source
      # ----------------
      # | Exec Source |
      # ----------------
      a2.sources.r2.type = exec
      a2.sources.r2.command = tail -F /opt/module/hive-2.3.3/logs/hive.log
      a2.sources.r2.shell = /bin/bash -c
      
      # Describe the sink
      # -------------
      # | HDFS Sink |
      # -------------
      a2.sinks.k2.type = hdfs
      # 文件上传到hdfs的目录，目录不存在会自动创建
      a2.sinks.k2.hdfs.path = hdfs://hadoop101:9000/flume/%Y%m%d/%H
      # 上传到hdfs的文件的前缀
      a2.sinks.k2.hdfs.filePrefix = logs-
      # 是否按照时间滚动文件夹
      a2.sinks.k2.hdfs.round = true
      # 多少时间单位创建一个新的文件夹，这里指1个小时创建一个新文件夹
      a2.sinks.k2.hdfs.roundValue = 1
      # 重新定义时间单位
      a2.sinks.k2.hdfs.roundUnit = hour
      # 是否使用本地时间戳
      a2.sinks.k2.hdfs.useLocalTimeStamp = true
      # 积攒多少个Event才flush到HDFS一次 --> 批处理大小设置
      a2.sinks.k2.hdfs.batchSize = 1000
      # 设置文件类型，可支持压缩，DataStream代表非压缩，CompressedStream代表压缩
      a2.sinks.k2.hdfs.fileType = DataStream
      # 多久生成一个新的文件，默认是s，600s生成一个新文件
      a2.sinks.k2.hdfs.rollInterval = 600
      # 设置每个文件的滚动大小，128m
      a2.sinks.k2.hdfs.rollSize = 134217700
      # 多少event生成新文件，此处文件的滚动与Event数量无关，由上述两个设置决定
      a2.sinks.k2.hdfs.rollCount = 0
      # 最小副本数
      a2.sinks.k2.hdfs.minBlockReplicas = 1
      
      # Use a channel which buffers events in memory
      a2.channels.c2.type = memory
      a2.channels.c2.capacity = 1000
      a2.channels.c2.transactionCapacity = 100
      
      # Bind the source and sink to the channel
      a2.sources.r2.channels = c2
      a2.sinks.k2.channel = c2
    ```

  - 执行监控配置

    ```
      flume-ng agent --conf conf --conf-file job/flume-file-hdfs.conf --name a2
    ```

  - HDFS上查看日志文件

### 3.3、实时读取目录文件到HDFS

- 案例需求：

![1546430795184](file:///E:/Yes/Hadoop/images/1546430795184.png)

- 操作步骤：

  - 创建flume-dir-hdfs.conf

    ```shell
    a3.sources = r3
    a3.sinks = k3
    a3.channels = c3
    
    # Describe/configure the source
    # ----------------------------
    # |Spooling Directory Source |
    # ----------------------------
    a3.sources.r3.type = spooldir
    # 定义监控目录
    a3.sources.r3.spoolDir = /opt/module/flume/upload
    # 定义文件上传完的后缀
    a3.sources.r3.fileSuffix = .COMPLETED
    # 是否有文件头 --> 往往使用于拦截器！
    a3.sources.r3.fileHeader = true
    # 忽略所有以.tmp结尾的文件，不上传
    # flume的正则尽可能写简单点，官方文档也没说哪些支持，哪些不支持，目前已知道不支持\w\d
    a3.sources.r3.ignorePattern = ([^ ]*\.tmp$)
    
    # Describe the sink
    a3.sinks.k3.type = hdfs
    a3.sinks.k3.hdfs.path = hdfs://hadoop101:9000/flume/upload/%Y%m%d/%H
    a3.sinks.k3.hdfs.filePrefix = upload-
    a3.sinks.k3.hdfs.round = true
    a3.sinks.k3.hdfs.roundValue = 1
    a3.sinks.k3.hdfs.roundUnit = hour
    a3.sinks.k3.hdfs.useLocalTimeStamp = true
    a3.sinks.k3.hdfs.batchSize = 100
    a3.sinks.k3.hdfs.fileType = DataStream
    a3.sinks.k3.hdfs.rollInterval = 600
    a3.sinks.k3.hdfs.rollSize = 134217700
    a3.sinks.k3.hdfs.rollCount = 0
    a3.sinks.k3.hdfs.minBlockReplicas = 1
    
    # Use a channel which buffers events in memory
    a3.channels.c3.type = memory
    a3.channels.c3.capacity = 1000
    a3.channels.c3.transactionCapacity = 100
    
    # Bind the source and sink to the channel
    a3.sources.r3.channels = c3
    a3.sinks.k3.channel = c3
    ```

  - 创建upload目录，并向该目录中添加文件
  - 查看upload目录，发现除了.tmp结尾的文件，其他文件已经被重命名为xxx.COMPLETED
  - hdfs上查看是否已经上传文件
  - 注意：已经上传了，例如a.txt.complete 再创建a.txt 虽然不报错，但是上传不了，而且后续再创建的文件也上传不了。

### 3.4、单数据源多出口案例（选择器）

- 单Source多Channel、Sink。应用场景：多部门业务线

- 拓扑结构：

  - ![	1546430856417](file:///E:/Yes/Hadoop/images/1546430856417.png)

- 案例需求：

  - ![1546430904656](file:///E:/Yes/Hadoop/images/1546430904656.png)

- 操作步骤：

  - 创建Agent1的配置文件：flume-file-flume.conf

    ```shell
    # Name the components on this agent
    a1.sources = r1
    a1.sinks = k1 k2
    a1.channels = c1 c2
    # 将数据流复制给所有channel（默认就是replicating）
    a1.sources.r1.selector.type = replicating
    
    # Describe/configure the source
    a1.sources.r1.type = exec
    a1.sources.r1.command = tail -F /opt/module/hive-2.3.3/logs/hive.log
    a1.sources.r1.shell = /bin/bash -c
    
    # Describe the sink
    # -------------
    # | Avro Sink |
    # -------------
    a1.sinks.k1.type = avro
    a1.sinks.k1.hostname = hadoop102 
    a1.sinks.k1.port = 4141
    
    a1.sinks.k2.type = avro
    a1.sinks.k2.hostname = hadoop102
    a1.sinks.k2.port = 4142
    
    # Describe the channel
    a1.channels.c1.type = memory
    a1.channels.c1.capacity = 1000
    a1.channels.c1.transactionCapacity = 100
    
    a1.channels.c2.type = memory
    a1.channels.c2.capacity = 1000
    a1.channels.c2.transactionCapacity = 100
    
    # Bind the source and sink to the channel
    a1.sources.r1.channels = c1 c2
    a1.sinks.k1.channel = c1
    a1.sinks.k2.channel = c2
    ```

  - 创建Agent2的配置文件：flume-flume-hdfs.conf

    ```shell
    # Name the components on this agent
    a2.sources = r1
    a2.sinks = k1
    a2.channels = c1
    
    # Describe/configure the source
    # ---------------
    # | Avro Source |
    # ---------------
    a2.sources.r1.type = avro
    a2.sources.r1.bind = hadoop102
    a2.sources.r1.port = 4141
    
    # Describe the sink
    a2.sinks.k1.type = hdfs
    a2.sinks.k1.hdfs.path = hdfs://hadoop201:9000/flume2/%Y%m%d/%H
    a2.sinks.k1.hdfs.filePrefix = flume2-
    a2.sinks.k1.hdfs.round = true
    a2.sinks.k1.hdfs.roundValue = 1
    a2.sinks.k1.hdfs.roundUnit = hour
    a2.sinks.k1.hdfs.useLocalTimeStamp = true
    a2.sinks.k1.hdfs.batchSize = 100
    a2.sinks.k1.hdfs.fileType = DataStream
    a2.sinks.k1.hdfs.rollInterval = 600
    a2.sinks.k1.hdfs.rollSize = 134217700
    a2.sinks.k1.hdfs.rollCount = 0
    a2.sinks.k1.hdfs.minBlockReplicas = 1
    
    # Describe the channel
    a2.channels.c1.type = memory
    a2.channels.c1.capacity = 1000
    a2.channels.c1.transactionCapacity = 100
    
    # Bind the source and sink to the channel
    a2.sources.r1.channels = c1
    a2.sinks.k1.channel = c1
    ```

  - 注意：以下一致才能连接两个agent

    | Agent1的Sink   | type | hostname | port |
    | -------------- | ---- | -------- | ---- |
    | Agent2的Source | type | bind     | port |

  - 创建Agent3的配置文件：flume-flume-dir.conf

    ```shell
    # Name the components on this agent
    a3.sources = r1
    a3.sinks = k1
    a3.channels = c2
    
    # Describe/configure the source
    a3.sources.r1.type = avro
    a3.sources.r1.bind = hadoop102
    a3.sources.r1.port = 4142
    
    # Describe the sink
    # ------------------
    # | File Roll Sink |
    # ------------------
    # 时时生成滚动文件，默认30s一个文件
    a3.sinks.k1.type = file_roll
    # 输出的本地目录必须提前创建，如果该目录不存在，并不会自动创建。
    a3.sinks.k1.sink.directory = /opt/module/datas/flume3
    
    # Describe the channel
    a3.channels.c2.type = memory
    a3.channels.c2.capacity = 1000
    a3.channels.c2.transactionCapacity = 100
    
    # Bind the source and sink to the channel
    a3.sources.r1.channels = c2
    a3.sinks.k1.channel = c2
    ```

  - 启动集群和Hive，再分别启动3个Flume
  - 检测HDFS和本地目录上的数据

### 3.5、单数据源多出口案例（Sink组）

- 单Source、Channel，多Sink，应用场景：高可用、负载均衡、或搭配拦截器用来分类

  - 配置Sink Processors类型来决定是高可用还是负载均衡
  - 拓扑结构：
    - ![1546430986341](file:///E:/Yes/Hadoop/images/1546430986341.png)

- 案例需求：

  - ![1546431027319](file:///E:/Yes/Hadoop/images/1546431027319.png)

- 操作步骤：

  - 创建agent1的配置文件：flume-netcat-flume.conf

    ```shell
    # Name the components on this agent
    a1.sources = r1
    a1.channels = c1
    # 配置sink组
    a1.sinkgroups = g1
    a1.sinks = k1 k2
    
    # Describe/configure the source
    a1.sources.r1.type = netcat
    a1.sources.r1.bind = hadoop102
    a1.sources.r1.port = 44444
    
    # ---------------------------------
    # | Load balancing Sink Processor |
    # ---------------------------------
    # 配置sink组处理器类型为负载均衡
    a1.sinkgroups.g1.processor.type = load_balance
    # 失败回滚
    a1.sinkgroups.g1.processor.backoff = true
    # 轮询（sink组选择器还可以配置为random，随机）
    a1.sinkgroups.g1.processor.selector = round_robin
    # 最大超时时间，超过最大超时时间立马让另一个工作
    a1.sinkgroups.g1.processor.selector.maxTimeOut=10000
    
    # Describe the sink
    a1.sinks.k1.type = avro
    a1.sinks.k1.hostname = hadoop102
    a1.sinks.k1.port = 4141
    
    a1.sinks.k2.type = avro
    a1.sinks.k2.hostname = hadoop102
    a1.sinks.k2.port = 4142
    
    # Describe the channel
    a1.channels.c1.type = memory
    a1.channels.c1.capacity = 1000
    a1.channels.c1.transactionCapacity = 100
    
    # Bind the source and sink to the channel
    a1.sources.r1.channels = c1
    a1.sinkgroups.g1.sinks = k1 k2
    a1.sinks.k1.channel = c1
    a1.sinks.k2.channel = c1
    ```

  - 创建agent2的配置文件：flume-flume-console1.conf

    ```
    # Name the components on this agent
    a2.sources = r1
    a2.sinks = k1
    a2.channels = c1
    
    # Describe/configure the source
    a2.sources.r1.type = avro
    a2.sources.r1.bind = hadoop102
    a2.sources.r1.port = 4141
    
    # Describe the sink
    a2.sinks.k1.type = logger
    
    # Describe the channel
    a2.channels.c1.type = memory
    a2.channels.c1.capacity = 1000
    a2.channels.c1.transactionCapacity = 100
    
    # Bind the source and sink to the channel
    a2.sources.r1.channels = c1
    a2.sinks.k1.channel = c1
    ```

  - 创建agent3的配置文件：flume-flume-console2.conf

    ```
    # Name the components on this agent
    a3.sources = r1
    a3.sinks = k1
    a3.channels = c2
    
    # Describe/configure the source
    a3.sources.r1.type = avro
    a3.sources.r1.bind = hadoop102
    a3.sources.r1.port = 4142
    
    # Describe the sink
    a3.sinks.k1.type = logger
    
    # Describe the channel
    a3.channels.c2.type = memory
    a3.channels.c2.capacity = 1000
    a3.channels.c2.transactionCapacity = 100
    
    # Bind the source and sink to the channel
    a3.sources.r1.channels = c2
    a3.sinks.k1.channel = c2
    ```

  - 使用3个配置文件开启3个Flume
  - 使用telnet工具向本机的44444端口发送内容
  - 查看Flume2及Flume3的控制台打印日志
    - 因为我们配置Sink组处理器为load_balance、选择器为round_robin，所以当我们发送消息的时候，Sink组的k1、k2会轮询Channel，注意是轮询，所以k1、k2获得的消息都不一样！
      - 即一个Channel多个Sink，每个Sink轮询Channel，每个Sink获得Event不同！
    - 如果有一个获取消息时超过最大超时时间，另一个会立马去获取消息。

### 3.6、多数据源汇总案例

- 多Source聚合数据到单Flume

  - 日志项目的原型：最后聚集的Flume传给Kafka（Kafka起到消峰的作用！）
  - 拓扑结构：
    - ![1546431087601](./file:///E:/Yes/Hadoop/images/1546431087601.png)
    - 企业中每天2个T的数据，则聚集的主机Channel内存需要10g

- 案例需求：

  - ![1546431166590](file:///E:/Yes/Hadoop/images/1546431166590.png)

- ==Source只能监控本机==，而Sink可以传输给其他主机

  - 即Avro source只能监控本机端口，让其他（主机或本机）Agent的Avro Sink传输给本机Avro Source！

- 操作步骤：

  - 创建hadoop101的agent配置文件：flume1-logger-flume.conf

    ```
    # Name the components on this agent
    a1.sources = r1
    a1.sinks = k1
    a1.channels = c1
    
    # Describe/configure the source
    a1.sources.r1.type = exec
    a1.sources.r1.command = tail -F /opt/module/group.log
    a1.sources.r1.shell = /bin/bash -c
    
    # Describe the sink
    a1.sinks.k1.type = avro
    a1.sinks.k1.hostname = hadoop103
    a1.sinks.k1.port = 4141
    
    # Describe the channel
    a1.channels.c1.type = memory
    a1.channels.c1.capacity = 1000
    a1.channels.c1.transactionCapacity = 100
    
    # Bind the source and sink to the channel
    a1.sources.r1.channels = c1
    a1.sinks.k1.channel = c1
    ```

  - 创建hadoop102的agent配置文件：flume2-netcat-flume.conf

    ```
    # Name the components on this agent
    a2.sources = r1
    a2.sinks = k1
    a2.channels = c1
    
    # Describe/configure the source
    a2.sources.r1.type = netcat
    a2.sources.r1.bind = hadoop102
    a2.sources.r1.port = 44444
    
    # Describe the sink
    a2.sinks.k1.type = avro
    a2.sinks.k1.hostname = hadoop103
    a2.sinks.k1.port = 4141
    
    # Use a channel which buffers events in memory
    a2.channels.c1.type = memory
    a2.channels.c1.capacity = 1000
    a2.channels.c1.transactionCapacity = 100
    
    # Bind the source and sink to the channel
    a2.sources.r1.channels = c1
    a2.sinks.k1.channel = c1
    ```

  - 创建hadoop103的agent配置文件：flume3-flume-logger.conf

    ```
    # Name the components on this agent
    a3.sources = r1
    a3.sinks = k1
    a3.channels = c1
    
    # Describe/configure the source
    a3.sources.r1.type = avro
    a3.sources.r1.bind = hadoop103
    a3.sources.r1.port = 4141
    
    # Describe the sink
    a3.sinks.k1.type = logger
    
    # Describe the channel
    a3.channels.c1.type = memory
    a3.channels.c1.capacity = 1000
    a3.channels.c1.transactionCapacity = 100
    
    # Bind the source and sink to the channel
    a3.sources.r1.channels = c1
    a3.sinks.k1.channel = c1
    ```

  - 分别在3台设备启动3个agent

  - 在hadoop101上向/opt/module目录下的group.log追加内容

  - 在hadoop102上向44444端口发送数据

  - 查看hadoop103上控制台的显示

## 4、Flume监控之Ganglia

## 5、自定义Source

### 5.1、MySource

- 导入依赖

  ```
  <dependencies>
      <dependency>
          <groupId>org.apache.flume</groupId>
          <artifactId>flume-ng-core</artifactId>
          <version>1.7.0</version>
      </dependency>
  </dependencies>
  ```

- 编写Java代码

  ```java
  // 自定义Source必须继承AbstractSource，实现Configurable, PollableSource（可轮询的Source）
  public class MySource extends AbstractSource implements Configurable, PollableSource {
  
      private String preText;
      private Long sleepTime;
      
      // ---------------- PollableSource --------------
  
      // 从数据源中，循环去读数据，然后把数据发送到channel中
      // 接收数据，将数据封装为一个个的Event，写入Channel。
      @Override
      public Status process() throws EventDeliveryException {
          try {
              if (preText == null)
                  throw new EventDeliveryException("You must config preText property!");
              for (int i = 0; i < 5; i++) {
                  // 封装数据给event
                  Event event = getEvent(preText + ">>>" + i);
                  // Channel处理器，发送数据到channel
                  getChannelProcessor().processEvent(event);
                  Thread.sleep(sleepTime);
              }
          } catch (Exception e) {
              e.printStackTrace();
              return Status.BACKOFF;
          }
          /*
              Status是一个枚举类，Source会根据Status不断轮询数据源
              返回ready，表示process()没有异常，Source会立即再次调用process()
              返回backoff，表示process()有异常，Source默认隔5秒后再调用process()
           */
          return Status.READY;
      }
   
      // 把数据封装为Event
      private Event getEvent(String msg) {
          SimpleEvent event = new SimpleEvent();
          // Event由两部分组成：Header、Byte Payload
          // 设置头
          event.setHeaders(new HashMap<>());
          // 设置装载数据的字节数组
          event.setBody(msg.getBytes());
          return event;
      }
  
      // 以下两个方法暂时用不到
      @Override
      public long getBackOffSleepIncrement() {
          return 0;
      }
  
      @Override
      public long getMaxBackOffSleepInterval() {
          return 0;
      }
  
      // ---------------- Configurable --------------
  
      // 读取配置文件（xx.conf）中的配置信息
      @Override
      public void configure(Context context) {
          // 读取自定义配置信息
          
          // 没有默认值，所以这个必须配置，否则后续使用没有值会抛异常！
          preText = context.getString("preText");
          // 有默认值，所以这个可以选配，没有配置就直接使用默认值！
          sleepTime = context.getLong("sleepTime", 500L);
      }
      
      // ---------------- AbstractSource --------------
      
      /**
       * Initialize the connection to the external client
       * 初始化外部客户端的连接
       */
      @Override
      public synchronized void start() {
          super.start();
      }
      
      /**
       * Disconnect from external client and do any additional cleanup
       * (e.g. releasing resources or nulling-out field values) ..
       * 关闭资源
       */
      @Override
      public synchronized void stop() {
          super.stop();
      }
  }
  ```
  - Source调用process()不断轮询数据源（根据Status枚举类）
  - 读取配置文件的信息，context有两种读取的api
    - getXxx(xxx) 没有默认值，对应官方文档的加粗属性，所以为必配属性
    - getXxx(xxx,defauleValue) 有默认值，对应官方文档额选配属性

- 将写好的代码打包，并放到Flume的lib目录下。

- 编写配置文件

  ```shell
  a1.sources = r1
  a1.sinks = k1
  a1.channels = c1
  
  # Source类型为MySource的全类名 
  a1.sources.r1.type =com.atguigu.flume.MySource
  # 自定义属性
  a1.sources.r1.preText = shenzhen
  a1.sources.r1.sleepTime = 1000
  
  a1.sinks.k1.type = logger
  
  a1.channels.c1.type = memory
  a1.channels.c1.capacity = 1000
  a1.channels.c1.transactionCapacity = 100
  
  a1.sources.r1.channels = c1
  a1.sinks.k1.channel = c1
  ```

### 5.2、MySQL Source






