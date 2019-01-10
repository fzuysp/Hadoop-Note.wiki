# Oozie

## 1、Oozie简介

- crontab
  - 能够定时地调度任务，但是不能处理有逻辑关系的任务，即任务之间是有互相依赖关系的。
    - 比如业务逻辑较为复杂的MR，需要多个job串行工作，后一个job需要依赖前一个job的结果。
    - crontab只能预估任务的完成时间，但是可能会因为资源调度导致出现偏差，无法准确开启下一个任务
    - 而且无法控制任务失败后该跳转到哪个任务、成功后又该跳转到哪个任务
  - 尽管如此，能使用crontab完成的尽量使用crontab，因为Oozie启动也需要占用资源，crontab完成不了才使用Oozie。如果只是每天单独地跑一个任务，使用crontab即可，linux自带，无需安装部署。
- Oozie[驯象人]
  - 是一个基于工作流引擎的开源框架，**像==流程图==一样执行任务**。
  - 主要用于**定时调度MapReduce任务**，**多个MR任务可以按照执行的==逻辑顺序==调度**
  - Oozie需要部署到Java Servlet容器即tomcat中运行（发布web项目）

## 2、Oozie的功能模块

- ==每个模块对应一个xml配置文件==
- **Workflow**[工作流] --> workflow.xml
  - 定义任务执行的==流程图==（用配置文件写流程图）
  - 常用节点 --> 每个节点对应xml的一个标签
    - Control Flow Nodes[控制流节点] --> 根据任务执行结果控制任务走向
      - 控制流节点一般都是定义在工作流开始或者结束的位置，比如start、end、kill等。
      - 以及提供工作流的执行路径机制，如decision[决定]、fork[分支]、join[合并]等。
    - Action Nodes[动作节点] --> 具体任务
      - 负责执行具体动作的节点，比如：执行某个Shell脚本、MapReduce等等。
- **Coordinator**[协调器] --> corrdinator.xml
  - 就是==定时器==，用来定时触发Workflow
- Bundle Job
  - 绑定多个Coordinator
  - 以往crontab要实现每周3执行或每个月15号执行只需要写：* * 15 * 3，而oozie要实现这种则需要使用Bundle job绑定多个Coordinator，多个Coordinator也是or的关系。这种需求用的较少

## 3、Oozie的部署

- 我们使用cdh版本的Hadoop和Ozzie，因为Ozzie和Hadoop会有版本不兼容的问题，所以使用cdh版本。
  而且以后工作的时候，也不会使用原生的jar包，有些版本还会对原生源码进行修改优化

### 3.1、部署CDH版本的Hadoop

- 为了和以前的Hadoop做区分，把新的Hadoop解压到/opt/module/cdh目录

- 配置hadoop-env.sh mapred-env.sh yarn-env.sh

  ```
  export JAVA_HOME=/opt/module/jdk1.8.0_121/
  ```

- 配置core-site.xml

  ```
  <!-- 指定HDFS中NameNode的地址 -->
  <property>
      <name>fs.defaultFS</name>
      <!-- 端口号改成和原来的不一样, 容易区别-->
      <value>hdfs://hadoop101:8000</value>
  </property>
  <!-- 指定hadoop运行时产生文件的存储目录，不要和以前的混在一起 -->
  <property>
      <name>hadoop.tmp.dir</name>
      <value>/opt/module/cdh/hadoop-2.5.0-cdh5.3.6/data/tmp</value>
  </property>
  <!-- 新增代理用户和组 -->
  <property>
      <name>hadoop.proxyuser.yes.hosts</name>
      <value>*</value>
  </property>
  <property>
      <name>hadoop.proxyuser.yes.groups</name>
      <value>*</value>
  </property>
  ```

  - ==配置代理，允许oozie来调度hadoop集群==

    - 官方说明：

      > Configure the Hadoop cluster with proxyuser for the Oozie process.

    ```
    <property> 
        <!-- 用户名 -->
        <name>hadoop.proxyuser.[OOZIE_SERVER_USER].hosts</name> 
        <!-- oozie安装的主机，可用*来代替 -->
        <value>[OOZIE_SERVER_HOSTNAME]</value>
    </property>
    <!-- 允许被oozie代理的用户组 -->
    <property> 
        <name>hadoop.proxyuser.[OOZIE_SERVER_USER].groups</name> 
        <value>[USER_GROUPS_THAT_ALLOW_IMPERSONATION]</value>
    </property>
    ```

- 配置hdfs-site.xml

  ```
  <configuration>
  <property>
      <name>dfs.replication</name>
      <value>1</value>
  </property>
  <!--设置SecondaryNameNode的地址-->
  <property>
      <name>dfs.namenode.secondary.http-address</name>
      <value>hadoop103:50090</value>
  </property>
  <property>
      <name>dfs.namenode.checkpoint.period</name>
      <value>120</value>
  </property>
  <property>
      <name>dfs.namenode.name.dir</name>
      <value>/opt/module/cdh/hadoop-2.5.0-cdh5.3.6/data/tmp/dfs/name</value>
  </property>
  </configuration>
  ```

- 配置mapred-site.xml

  ```
  <!-- oozie任务调度也是提交给yarn，指定mr运行在yarn上 -->
  <property>
      <name>mapreduce.framework.name</name>
      <value>yarn</value>
  </property>
  <!-- 配置job历史服务 -->
  <property>
      <name>mapreduce.jobhistory.address</name>
      <value>hadoop101:10020</value>
  </property>
  <property>
      <name>mapreduce.jobhistory.webapp.address</name>
      <value>hadoop101:19888</value>
  </property>
  ```

- 配置yarn-site.xml

  ```
  <!-- reducer获取数据的方式 -->
  <property>
      <name>yarn.nodemanager.aux-services</name>
      <value>mapreduce_shuffle</value>
  </property>
  <!-- 指定YARN的ResourceManager的地址 -->
  <property>
      <name>yarn.resourcemanager.hostname</name>
      <value>hadoop102</value>
  </property>
  <!-- 日志聚集功能使能 -->
  <property>
      <name>yarn.log-aggregation-enable</name>
      <value>true</value>
  </property>
  <!-- 日志保留时间设置7天 -->
  <property>
      <name>yarn.log-aggregation.retain-seconds</name>
      <value>604800</value>
  </property>
  <!-- 配置job的日志查看地址，可以通过web的方式查看-->
  <property> 
      <name>yarn.log.server.url</name> 
      <value>http://hadoop101:19888/jobhistory/logs/</value> 
  </property>
  ```

- 配置slaves

  ```
  hadoop101
  hadoop102
  hadoop103
  ```

- 分发到其他节点

- 注意：是在cdh版的Hadoop目录下执行脚本，不要直接使用脚本，否则操作的是原本的Hadoop

- 在hadoop101格式化namenode

  ```
  bin/hdfs namenode -format
  ```

- 启动集群

  ```
  sbin/start-dfs.sh
  sbin/start-yarn.sh
  ```

- 在hadoop101启动historyserver

  ```
  sbin/mr-jobhistory-daemon.sh start historyserver
  ```

- 到web查看hdfs，如果overview看不到任何内容，或者颜色还是绿色，一般是缓存导致

  - 按下F12，选择Network，打钩Disable cache，然后F5刷新即可

### 3.2、部署CDH版本的Oozie

- 解压Oozie到/opt/module/cdh目录

- 在Oozie根目录下解压oozie-hadooplibs-4.0.0-cdh5.3.6.tar.gz

  ```
  cd /opt/module/cdh/oozie-4.0.0-cdh5.3.6
  tar -zxvf oozie-hadooplibs-4.0.0-cdh5.3.6.tar.gz -C ../
  ```

  - 是直接解药到cdh目录下，而不是Oozie的根目录下，或者是Oozie的根目录的上层目录

- 官方说明：

  - > Create a libext/ directory in the directory where Oozie was expanded.

    - 在Oozie目录下创建libext目录，不能随意命名，lib jar包、ext 外部

      ```
      mkdir libext 
      ```

  - > If using a version of Hadoop bundled in Oozie hadooplibs/ , copy the corresponding Hadoop JARs from hadooplibs/ to the libext/ directory. If using a different version of Hadoop, copy the required Hadoop JARs from such version in the libext/ directory.

    - 将hadooplibs/hadooplib-2.5.0-cdh5.3.6.oozie-4.0.0-cdh5.3.6/里面的jar包，拷贝到libext 目录下，另外一个mr1的目录是hadoop1.x版本使用的。注意：拷贝的是jar包，而不是目录

      - cp ./* 拷贝当前目录下所有文件

      ```
      cp -r hadooplibs/hadooplib-2.5.0-cdh5.3.6.oozie-4.0.0-cdh5.3.6/* libext
      ```

  - > If using the ExtJS library copy the ZIP file to the libext/ directory.

    - 将ext-2.2.zip拷贝到libext/目录下

      ```
      cp /opt/software/ext-2.2.zip libext
      ```

    - ext是一个js框架，用于展示Oozie前端页面。注意: 只copy就可以了，不需要解压

- 将Mysql驱动拷贝到libext目录下

  ```
  cp /opt/software/mysql-libs/mysql-connector-java-5.1.27/mysql-connector-java-5.1.27-bin.jar libext
  ```

- 修改Oozie配置文件 oozie-site.xml

  ```
  属性：oozie.service.JPAService.jdbc.driver
  属性值：com.mysql.jdbc.Driver
  解释：JDBC的驱动
  
  属性：oozie.service.JPAService.jdbc.url
  属性值：jdbc:mysql://hadoop102:3306/oozie
  解释：oozie所需的数据库地址
  
  属性：oozie.service.JPAService.jdbc.username
  属性值：root
  解释：数据库用户名
  
  属性：oozie.service.JPAService.jdbc.password
  属性值：666
  解释：数据库密码
  
  属性：oozie.service.HadoopAccessorService.hadoop.configurations
  属性值：*=/opt/module/cdh/hadoop-2.5.0-cdh5.3.6/etc/hadoop
  解释：让Oozie引用Hadoop的配置文件
  ```

  - 注意：*=不要删除，固定格式

- 在Mysql中创建Oozie数据库

  ```
  create database oozie;
  ```

- 初始化Oozie

  - 上传Oozie目录下的oozie-sharelib-4.0.0-cdh5.3.6-yarn.tar.gz文件到HDFS

    ```
    bin/oozie-setup.sh sharelib create -fs hdfs://hadoop101:8000 -locallib oozie-sharelib-4.0.0-cdh5.3.6-yarn.tar.gz
    ```

    - 注意：不要使用Hadoop自带的put命令，而是使用Oozie提供的专有上传命令，因为
      - 会自动解压yarn.tar.gz
      - 上传的目录是/user/yes/share/lib/lib_xxxxxxxxxxxxxx，xxx指代时间，后续打成war包会把该时间也打上去，以后启动的web，找的jar包也是到对应该时间的lib目录找！

      ![1546097479336](.\images\1546097479336.png)

  - 创建oozie.sql文件，用来给oozie库建表

    ```
    bin/ooziedb.sh create -sqlfile oozie.sql -run
    ```

  - 打包项目，生成war包

    ```
    bin/oozie-setup.sh prepare-war
    ```

- 启动和关闭Oozie

  - 启动Oozie

    ```
    // 把Oozie启动为后台进程
    bin/oozied.sh start
    // 把Oozie启动为前台进程
    bin/oozied.sh run
    ```

    - 查看jps，有Bootstrap表示启动成功

  - 关闭Oozie

    ```
    bin/oozied.sh stop
    ```

- 访问Oozie的Web页面：hadoop102:11000/oozie

  ![1546087790914](.\images\1546087790914.png)

  ![1546087521885](.\images\1546087521885.png)

  ![1546087637218](.\images\1546087637218.png)

## 4、Oozie的使用案例

- ==Oozie的jar包和任务都不是在本地找，是在hdfs上找==，所以初始化需要上传jar包，执行任务需要上传任务

- Oozie目录下的==examples/apps/有各种任务模板==，比如cron、shell、map-reduce等模板

  - 使用时直接copy模板，根据业务逻辑修改即可

- ==Oozie是交给yarn调度资源==，由yarn选择nm执行任务

  - 我们可以通过8088-->任务-->History-->Map-->map任务-->Node查看实际执行任务的nm是哪个
  - 如果是shell任务，非要指定某一个nm执行，可以在脚本中使用ssh到你指定的nm

- 如果任务执行失败，如何查看失败原因？
  - 点击Status为ERROR的，可以查看简略错误信息

    - 如果没有显示信息，可能是浏览器兼容性问题

  - 通过8088-->任务的History-->Map-->map任务-->Logs查看运行日志

    ![1546085895338](.\images\1546085895338.png)

  ![1546085838068](.\images\1546085838068.png)

  ![1546085936227](.\images\1546085936227.png)

  ![1546085983798](.\images\1546085983798.png)

  ![1546086310484](.\images\1546086310484.png)

- 解压官方案例模板

  ```
  tar -zxvf oozie-examples.tar.gz
  ```

- 创建工作目录

  ```
  mkdir oozie-apps
  ```

- 在Oozie的根目录下创建，这个目录存储我们的工作任务

### 4.1、Oozie调度Shell脚本

- p1.sh

- 拷贝官方shell模板到oozie-apps目录

  ```
  cp -r examples/apps/shell/ oozie-apps
  ```

- 修改job.properties

  ```shell
  # namenode地址
  nameNode=hdfs://hadoop101:8000
  # jobTracker指的是yarn地址，hadoop1.x的时候rm叫做jobTracker
  jobTracker=hadoop102:8032 
  # 队列名
  queueName=default 
  # 任务目录
  examplesRoot=oozie-apps
  # 前面的几个路径用来组成workflow任务在hdfs上的路径
  # 配的hdfs上的全路径不存在会帮我们创建
  oozie.wf.application.path=${nameNode}/user/${user.name}/${examplesRoot}/shell
  # 定义一个变量指代脚本文件名，在workflow.xml使用
  currentTime=p1.sh
  ```

- 修改workflow.xml

  ```xml
  <workflow-app xmlns="uri:oozie:workflow:0.4" name="shell-wf"> 
      <!-- start开始，to指向哪个节点，整个任务由shell-node开始 -->
      <start to="shell-node"/> 
      <!-- 任务执行情况 -->
      <action name="shell-node">
          <shell xmlns="uri:oozie:shell-action:0.2">
              <job-tracker>${jobTracker}</job-tracker>
              <name-node>${nameNode}</name-node>
              <configuration>
                  <property>
                      <name>mapred.job.queue.name</name>
                      <value>${queueName}</value>
                  </property>
              </configuration> 
  	    <!-- <exec>可以写shell命令，但是通常定义变量指定shell脚本文件 -->
              <exec>${currentTime}</exec> 
  	    <!-- 参数<argument>xxx</argument> -->
  	    <!-- 执行文件在HDFS上的位置，注意：要执行文件必须要再写#${文件名}，这是固定写法 -->
              <file>/user/yes/oozie-apps/shell/${currentTime}#${currentTime}</file>
              <capture-output/>
          </shell> 
  	<!-- 每个shell命令都有一个返回值，返回0表示成功，返回非0表示失败 -->
  	<!-- 执行成功，走向end节点 -->
          <ok to="end"/> 
  	<!-- 执行失败，走向fail节点 -->
          <error to="fail"/>
      </action>
      <kill name="fail">
          <message>Shell action failed, error message[${wf:errorMessage(wf:lastErrorNode())}]</message>
      </kill>
      <end name="end"/>
  </workflow-app> 
  ```

- 编写p1.sh

  ```
  cd oozie-apps/shell
  vim p1.sh
  ```

- 打印当前时间

  ```
  #!/bin/bash
  date > /opt/module/p1.log
  ```

- 上传任务到HDFS

  ```
  /opt/module/cdh/hadoop-2.5.0-cdh5.3.6/bin/hadoop fs -put oozie-apps/ /user/yes
  ```

- 指定任务配置文件job.properties，执行任务

  ```
  # run的就是启动java sevelt （就是tomcat） 才能在浏览器查看ozzie的工作进度
  bin/oozie job -oozie http://hadoop102:11000/oozie -config oozie-apps/shell/job.properties -run
  ```

- 如果某个任务长时间不能结束，也可以手动杀死这个任务

  ```
  bin/oozie job -oozie http://hadoop102:11000/oozie -kill 0000004-170425105153692-oozie-z-W
  ```

  - -kill后跟的是job的id

### 4.2、Oozie逻辑调度执行多个job

- p1.sh -> p2.sh

- 修改job.properties

  ```
  ...
  ip=p2.sh
  ```

- 修改workflow.xml

  ```xml
  <workflow-app xmlns="uri:oozie:workflow:0.4" name="shell-wf">
      <start to="shell-node"/>
      <action name="shell-node">
          <shell xmlns="uri:oozie:shell-action:0.2">
              <job-tracker>${jobTracker}</job-tracker>
              <name-node>${nameNode}</name-node>
              <configuration>
                  <property>
                      <name>mapred.job.queue.name</name>
                      <value>${queueName}</value>
                  </property>
              </configuration>
              <exec>${currentTime}</exec>
              <file>/user/atguigu/oozie-apps/shell2/${currentTime}#${currentTime}</file>
              <capture-output/>
          </shell>
          <!-- <ok to"shell-node2"/> -->
          <ok to="shell-node2"/>
          <error to="fail"/>
      </action>
      <!-- 直接cp一份action标签，模仿上面即可-->
      <action name="shell-node2">
          <shell xmlns="uri:oozie:shell-action:0.2">
              <job-tracker>${jobTracker}</job-tracker>
              <name-node>${nameNode}</name-node>
              <configuration>
                  <property>
                      <name>mapred.job.queue.name</name>
                      <value>${queueName}</value>
                  </property>
              </configuration>
              <exec>${ip}</exec>
              <file>/user/atguigu/oozie-apps/shell2/${ip}#${ip}</file>
              <capture-output/>
          </shell>
          <ok to="end"/>
          <error to="fail"/>
      </action>
      <kill name="fail">
          <message>Shell action failed, error message[${wf:errorMessage(wf:lastErrorNode())}]</message>
      </kill>
      <end name="end"/>
  </workflow-app>
  ```

- 上传任务、执行任务

  ```
  /opt/module/cdh/hadoop-2.5.0-cdh5.3.6/bin/hadoop fs -rmr /user/yes/oozie-apps/shell
  /opt/module/cdh/hadoop-2.5.0-cdh5.3.6/bin/hadoop fs -put oozie-apps/shell /user/yes/oozie-apps
  bin/oozie job -oozie http://hadoop102:11000/oozie -config oozie-apps/shell/job.properties -run
  ```

### 4.3、Oozie调度MapReduce任务

- 执行wordcount

- 拷贝官方MR模板到oozie-apps目录

  ```
  cp -r examples/apps/map-reduce oozie-apps
  ```

  ![1546090465933](.\images\1546090465933.png)

- 修改job.properties

  ```
  nameNode=hdfs://hadoop101:8000
  jobTracker=hadoop102:8032
  queueName=default
  mrRoot=oozie-apps
  oozie.wf.application.path=${nameNode}/user/${user.name}/${mrRoot}/map-reduce/workflow.xml
  # 输出路径
  outputDir=output
  ```

- 修改workflow.xml

  ```xml
  <workflow-app xmlns="uri:oozie:workflow:0.2" name="map-reduce-wf">
      <start to="mr-node"/>
      <action name="mr-node">
          <map-reduce>
              <job-tracker>${jobTracker}</job-tracker>
              <name-node>${nameNode}</name-node>
              <!-- 事先删除MR的输出目录，一般工程当中也不删 -->
              <prepare>
                  <delete path="${nameNode}/${outputDir}"/>
              </prepare>
              <configuration>
                  <property>
                      <name>mapred.job.queue.name</name>
                      <value>${queueName}</value>
                  </property>
                  <!-- oozie默认使用旧API，需要指定Mapper和Reducer都使用新API -->
                  <property>
                      <name>mapred.mapper.new-api</name>
                      <value>true</value>
                  </property>
                  <property>
                      <name>mapred.reducer.new-api</name>
                      <value>true</value>
                  </property>
                  <!-- 指定Mapper类 -->
                  <property>
                      <name>mapreduce.job.map.class</name>
                      <value>org.apache.hadoop.examples.WordCount$TokenizerMapper</value>
                  </property>
                  <!-- 指定Reducer类 -->
                  <property>
                      <name>mapreduce.job.reduce.class</name>
                      <value>org.apache.hadoop.examples.WordCount$IntSumReducer</value>
                  </property>
                  <!-- 指定Job Key输出类型 -->
                  <property>
                      <name>mapreduce.job.output.key.class</name>
                      <value>org.apache.hadoop.io.Text</value>
                  </property>
                  <!-- 指定Job Value输出类型 -->
                  <property>
                      <name>mapreduce.job.output.value.class</name>
                      <value>org.apache.hadoop.io.IntWritable</value>
                  </property>
  			   
                  <property>
                      <name>mapred.map.tasks</name>
                      <value>1</value>
                  </property>
                  <!-- 指定输入路径 -->
                  <property>
                      <name>mapred.input.dir</name>
                      <value>/inputs</value>
                  </property>
                  <!-- 指定输出路径 -->
                  <property>
                      <name>mapred.output.dir</name>
                      <value>/output</value>
                  </property>
              </configuration>
          </map-reduce>
          <ok to="end"/>
          <error to="fail"/>
      </action>
      <kill name="fail">
          <message>Map/Reduce failed, error message[${wf:errorMessage(wf:lastErrorNode())}]</message>
      </kill>
      <end name="end"/>
  </workflow-app>
  ```

  - 我们是要跑hadoop的wordcount，但是我们不知道该mr的mapper类名等是啥，就没法进行配置，那怎么看呢？

    - 首先运行官方案例，然后去查看日志

    - 8088-->任务的History-->Job的Configuration

      ![1546091471906](.\images\1546091471906.png)

      ![1546091755883](.\images\1546091755883.png)

- 删除lib目录下原官方mr案例的jar包，拷贝hadoop的官方案例wordcount到我们的lib目录下

  ```
  rm -rvf oozie-apps/map-reduce/lib/*
  cp /opt/module/cdh/hadoop-2.5.0-cdh5.3.6/share/hadoop/mapreduce/hadoop-mapreduce-examples-2.5.0-cdh5.3.6.jar oozie-apps/map-reduce/lib/
  ```

- 上传任务、执行任务

  ```
  /opt/module/cdh/hadoop-2.5.0-cdh5.3.6/bin/hdfs dfs -put oozie-apps/map-reduce/ /user/yes/oozie-apps/
  bin/oozie job -oozie http://hadoop102:11000/oozie -config oozie-apps/map-reduce/job.properties -run
  ```

### 4.4、Oozie定时任务/循环任务

- 使用Coordinator周期性调度任务，每隔5分钟执行一次p3.sh

- 由于涉及到时间，所以每台设备都要应该统一时区，我们统一都设定为东八区时区。

  - 输入date -R如果显示+0800时区就是正确的，否则需要设置时区为东八区 

  ```
  输入命令：tzselect 然后一步步的选择即可选择到正确的时区
  然后与Internet服务器同步时间：
  sudo ntpdate pool.ntp.org
  开启定时任务，周期的同步时间（使用root用户执行）：每隔1小时从Internet同步一次时间
  crontab -e
  * */1 * * * /usr/sbin/ntpdate pool.ntp.org
  在每台虚拟机上都执行一遍上述操作
  ```

- 配置oozie-site.xml，把时区更改为东八区

  ```
  <property>
     <name>oozie.processing.timezone</name>
     <value>GMT+0800</value>
  </property>
  ```

- 修改js框架中的关于时间设置的代码

  ```
  vim /opt/module/cdh/oozie-4.0.0-cdh5.3.6/oozie-server/webapps/oozie/oozie-console.js
  修改如下：
  function getTimeZone() {
      Ext.state.Manager.setProvider(new Ext.state.CookieProvider());
      return Ext.state.Manager.get("TimezoneId","GMT+0800");
  }
  ```

- 重启Oozie，注意一定要清除浏览器缓存并重启浏览器！

  ```
  bin/oozied.sh stop
  bin/oozied.sh start
  ```

- 拷贝官方定时模板cron到oozie-apps目录

  ```
  cp -r examples/apps/cron oozie-apps/
  ```

- 修改job.properties

  ```shell
  nameNode=hdfs://hadoop101:8000
  jobTracker=hadoop102:8032
  queueName=default
  examplesRoot=examples
  
  oozie.coord.application.path=${nameNode}/user/${user.name}/${examplesRoot}/cron
  # 任务的开始时间和结束时间, 必须是未来的时间，否则任务失败
  # 日期和时分之间有个T隔开
  # 任务开始时间
  start=2018-12-28T9:10+0800
  # 任务结束时间
  end=2018-12-28T9:50+0800
  workflowAppUri=${nameNode}/user/${user.name}/${examplesRoot}/cron
  EXEC3=p3.sh
  ```

- 修改workflow.xml

  ```
  <workflow-app xmlns="uri:oozie:workflow:0.5" name="one-op-wf">
  <start to="p3-shell-node"/>
    <action name="p3-shell-node">
        <shell xmlns="uri:oozie:shell-action:0.2">
            <job-tracker>${jobTracker}</job-tracker>
            <name-node>${nameNode}</name-node>
            <configuration>
                <property>
                    <name>mapred.job.queue.name</name>
                    <value>${queueName}</value>
                </property>
            </configuration>
            <exec>${EXEC3}</exec>
            <file>/user/yes/oozie-apps/cron/${EXEC3}#${EXEC3}</file>
            <capture-output/>
        </shell>
        <ok to="end"/>
        <error to="fail"/>
    </action>
  <kill name="fail">
      <message>Shell action failed, error message[${wf:errorMessage(wf:lastErrorNode())}]</message>
  </kill>
  <end name="end"/>
  </workflow-app>
  ```

- 修改coordinator.xml

  ```xml
  <!-- frequency表示每隔多少时间来执行一次，如下是每隔5分钟执行一次-->
  <coordinator-app name="cron-coord" frequency="${coord:minutes(5)}" start="${start}" end="${end}" timezone="GMT+0800"
                   xmlns="uri:oozie:coordinator:0.2">
      <action>
          <workflow>
              <app-path>${workflowAppUri}</app-path>
              <configuration>
                  <property>
                      <name>jobTracker</name>
                      <value>${jobTracker}</value>
                  </property>
                  <property>
                      <name>nameNode</name>
                      <value>${nameNode}</value>
                  </property>
                  <property>
                      <name>queueName</name>
                      <value>${queueName}</value>
                  </property>
              </configuration>
          </workflow>
      </action>
  </coordinator-app>
  ```

  - Oozie默认认为使用它是要开启较为复杂的任务，所以Oozie允许的最小执行任务的频率是5分钟，如果设置低于5分钟会抛出异常

    - 可以在oozie-site.xml中添加属性来关闭频率检查

      ```
      <property>
          <name>oozie.service.coord.check.maximum.frequency</name>
          <value>false</value>
      </property>
      ```

  - 所有的频率都是以分钟来算的，给的常量值不能超过1天的分钟数。所以，官方提供了日和月

    - 官方支持的频率：

    ![1546096117408](.\images\1546096117408.png)

  - frequency也支持linux系统的crontab定时方式，例如每隔1分钟执行一次

    ```
    frequency="*/1 * * * *"
    ```

- 上传任务、执行任务

  ```
  /opt/module/cdh/hadoop-2.5.0-cdh5.3.6/bin/hdfs dfs -put oozie-apps/cron/ /user/yes/oozie-apps
  bin/oozie job -oozie http://hadoop102:11000/oozie -config oozie-apps/cron/job.properties -run
  ```

- 到Coordinator Jobs查看任务

  ![1546098318970](.\images\1546098318970.png)

- 会根据你指定的任务开始时间和结束时间以及指定的每隔多久执行一次任务，计算好需要执行几次任务

  ![1546098172526](.\images\1546098172526.png)

  - @1、@2表示开始执行的第1次任务、第2次任务

- 注意：并不是你指定任务开始时间为9点10分执行，就是9点10分执行

  - 因为需要yarn调度资源，这也是需要耗费时间的，所以不会非常准时执行任务

## 5、常见问题总结

- Mysql权限配置

  - 授权所有主机可以使用root用户操作所有数据库和数据表 

    ```
    grant all on *.* to root@'%' identified by '666'; 
    flush privileges; 
    exit;
    ```

- workflow.xml配置的时候不要忽略file属性

- jps查看进程时，注意有没有bootstrap

- 关闭oozie 

  - 如果bin/oozied.sh stop无法关闭，则可以使用kill -9 [pid]
  - 之后oozie-server/temp/xxx.pid文件一定要删除

- Oozie重新打包时，一定要注意先关闭进程，删除对应文件夹下面的pid文件（可以参考上一条）

- 配置文件一定要生效

  - 起始标签和结束标签无对应则不生效，配置文件的属性写错了，那么则执行默认的属性

- libext下边的jar存放于某个文件夹中，导致share/lib创建不成功

- 调度任务时，找不到指定的脚本，可能是oozie-site.xml里面的Hadoop配置文件没有关联上

- 修改Hadoop配置文件，需要重启集群。一定要记得scp到其他节点

- JobHistoryServer必须开启，集群要重启的

- Mysql配置如果没有生效的话，默认使用derby数据库。

- 在本地修改完成的job配置，必须重新上传到HDFS。

- 将HDFS中上传的oozie配置文件下载下来查看是否有错误

- Linux用户名和Hadoop的用户名不一致