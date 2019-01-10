# Sqoop

## 1、Sqoop简介

- Sqoop[sql to hadoop]
  - 用于**关系型数据库与HDFS之间的==数据传递==**
    - MySQL --> HDFS --> Hive、HBase
    - HDFS、（HBase -->）Hive --> MySQL
    - 其实我们不使用Sqoop也可以完成MySQL和HDFS的数据传递，采用Flume监控MySQL，能读到数据，那么也就能把数据写到HDFS上
  - 目前Sqoop有两个版本，Sqoop1（1.4.x）和Sqoop2（1.99.x）
    - Sqoop1最新版本是1.4.7，Sqoop2最新版本是1.99.7
    - 注意：1.99.7和1.4.7不兼容，且功能不完整，也并不打算用于生产部署
    - Sqoop1.4.7和CentOS6.8配合有问题，要改很多地方，所以使用1.4.6
- Sqoop的原理
  - 就是==把导入导出命令翻译成MapReduce程序==来实现
  - 而该MapReduce程序主要是对InputFormat和OutputFormat进行定制
  - 和Flume一样，没有什么bin/start.sh，不用启动任何进程，一个任务就对应一个MapReduce

## 2、Sqoop的安装和配置

- 解压、重命名

  ```
  tar -zxvf sqoop-1.4.6.bin__hadoop-2.0.4-alpha.tar.gz -C /opt/module/
  cd /opt/module/
  cp -r sqoop-1.4.6.bin__hadoop-2.0.4-alpha/ sqoop-1.4.6
  ```

  - Sqoop只是一个工具，所以不需要分发到其他设备上

- 配置

  ```
  cp conf/sqoop-env-template.sh conf/sqoop-env.sh
  vim conf/sqoop-env.sh
  ```

  ```
  #Set path to where bin/hadoop is available
  export HADOOP_COMMON_HOME=/opt/module/hadoop-2.7.2
  
  #Set path to where hadoop-*-core.jar is available
  export HADOOP_MAPRED_HOME=/opt/module/hadoop-2.7.2
  
  #set the path to where bin/hbase is available
  export HBASE_HOME=/opt/module/hbase-1.3.2.1
  
  #Set the path to where bin/hive is available
  export HIVE_HOME=/opt/module/hive-1.2.2
  
  #Set the path for where zookeper config dir is
  export ZOOCFGDIR=/opt/module/zookeeper-3.4.10
  ```

- 因为Sqoop要从Mysql导入数据，又会把数据导出到Mysql，都需要Mysql Java驱动jar，所以需要把MySQL的驱动jar包copy到Sqoop的./lib目录下

  ```
  cp /opt/soft/mysql-libs/mysql-connector-java-5.1.27/mysql-connector-java-5.1.27-bin.jar ./lib/
  ```

- 验证Sqoop是否配置正确

  ```
  bin/sqoop help
  ```

  ![1546153450218](.\images\1546153450218.png)
  - Warning说的是Sqoop还内置了其他框架，而我们没有配置它们的环境。
  - 其实我们用到什么就配置什么环境，无需全部配置。

- 我们之前并没有在sqoop.env.sh中配置MySQL的相关内容，是因为我们在执行命令的时候，要主动地在命令当中去连接我们的MySQL

- 测试Sqoop能否成功连接数据库

  ```
  bin/sqoop list-databases --connect jdbc:mysql://hadoop102:3306/ --username root --password 666
  ```

  - MySQL连接就四个条件：jdbc驱动、地址、用户名、密码

![1546155493325](.\images\1546155493325.png)



## 3、Sqoop简单使用案例

- 在Sqoop中，==数据的导入或者导出都是站在大数据集群的角度来看的==
  - 如果把数据从非大数据集群（MySQL）到大数据集群（HDFS、Hive、HBase）叫做导入，反之就是导出

#### 3.1、导入数据

##### 3.1.1、MySQL --> HDFS

- 确认MySQL服务正常启动

  ```
  sudo service mysql status
  ```

- 在Mysql中新建一张表并插入一些数据

  ```
  create database company;
  create table company.staff(id int(4) primary key not null auto_increment, name varchar(255), sex varchar(255));
  
  insert into company.staff(name, sex) values('zangsan', 'Male');
  insert into company.staff(name, sex) values('lisi', 'Male');
  insert into company.staff(name, sex) values('wangwu', 'Male');
  insert into company.staff(name, sex) values('zhiling', 'Male');
  insert into company.staff(name, sex) values('fengjie', 'Male');
  ```

- 导入数据

  - 全表导入

    ```shell
    bin/sqoop import \
    # ====== MySQL的配置 ======
    --connect jdbc:mysql://hadoop102:3306/company \
    --username root \
    --password 666 \
    # 要导入的表名是staff，表示staff表全表导入！
    --table staff \
    # ====== HDFS的配置 ======
    # 要导入到HDFS的哪个目录
    --target-dir /user/company \
    # 因为Sqoop原理就是跑MR，MR不允许输出目录存在，这个参数的意思就是target-dir目录存在则删除
    # 但是现在仅是为了学习使用这个参数，实际到公司中慎用，避免删除数据！
    --delete-target-dir \
    # maptask并不像以前MR读文件会切片，得根据实际表的数据量大小自己估计下maptask
    --num-mappers 1 \
    # 字段分割符是\t
    --fields-terminated-by "\t"
    ```

    - 一般来说，==命令中如果有--参数名 参数值，表示这些参数的顺序是可以互换==，根据参数名找参数值，所以位置可调。但是如果没有参数名，那么参数值的顺序得看官方说明！

  - **查询导入**（Free-form Query Imports）

    ```shell
    bin/sqoop import \
    # ====== MySQL的配置 ======
    --connect jdbc:mysql://hadoop102:3306/company \
    --username root \
    --password 666 \
    # 必须在where字句中加上$CONDITIONS保证导入的数据顺序
    --query 'select name,sex from staff where id <=2 and $CONDITIONS'
    # ====== HDFS的配置 ======
    --target-dir /user/company \
    --delete-target-dir \
    --num-mappers 1 \
    --fields-terminated-by "\t" \
    ```

    - Sqoop把数据库的数据导入到HDFS上，应该保证数据的顺序和查询的结果集一致才行！

      - 但是实际开发中，数据量很大，我们不可能只分配一个mapper工作，所以我们得加上$CONDITIONS保证多个maptask写入到HDFS上的文件数据的顺序和原表查询的结果一致！

      - 官方说明：

        > If you want to import the results of a query in parallel, then each map task will need to execute a copy of the query, with results partitioned by bounding conditions inferred by Sqoop. Your query must include the token `$CONDITIONS` which each Sqoop process will replace with a unique condition expression. You must also select a splitting column with `--split-by`.

    - 注意：

      - 如果--query后使用的是双引号""，则$CONDITIONS前必须加转移符\，防止shell识别为自己的变量。
      - 如果where没有条件，则直接where $CONDITIONS
      - --query和--table不能放在一起！否则会报错：Cannot specify --query and --table together.

  - 导入指定列

    ```shell
    bin/sqoop import \
    # ====== MySQL的配置 ======
    --connect jdbc:mysql://hadoop102:3306/company \
    --username root \
    --password 666\
    --table staff \
    # 指定列，如果是多个列用,分隔，分隔时不要加空格，否则会抛异常
    --columns id,sex \
    # ====== HDFS的配置 ======
    --target-dir /user/company \
    --delete-target-dir \
    --num-mappers 1 \
    --fields-terminated-by "\t"
    ```

  - 查询条件导入

    ```shell
    bin/sqoop import \
    # ====== MySQL的配置 ======
    --connect jdbc:mysql://hadoop102:3306/company \
    --username root \
    --password aaa \
    --table staff
    # 指定查询条件
    --where 'id=1' \
    # ====== HDFS的配置 ======
    --target-dir /user/company \
    --delete-target-dir \
    --num-mappers 1 \
    --fields-terminated-by "\t" \
    ```

##### 3.1.2、MySQL --> Hive

- Sqoop从MySQL导入到Hive中，分为两步

  - MySQL --> HDFS

    - 创建一个临时目录存放从MySQL上导入的数据，默认目录为：/user/${username}/${mysqlTableName}/

  - HDFS --> Hive

    - 将临时目录的数据迁移到Hive表目录中，迁移完毕删除临时目录

      ![1546163302946](.\images\1546163302946.png)

      ![1546163408851](.\images\1546163408851.png)

```shell
bin/sqoop import \
# ====== MySQL的配置 ======
--connect jdbc:mysql://hadoop102:3306/company \
--username root \
--password 666 \
--table staff \
# ====== HDFS的配置 ======
--delete-target-dir \
--num-mappers 1 \
--fields-terminated-by "\t" \
# ====== Hive的配置 ======
# --hive-import：把从MySQL导入到临时目录的数据迁移到Hive表目录
--hive-import \
--hive-overwrite \
--hive-table staff_hive
```

- 必须指定--table参数，因为Sqoop需要在HDFS上创建一个临时目录，用到表名作为目录

  - 而又因为指定了--table，所以不能使用--query
  - 但是可以继续使用--columns、--where

- 如果抛出异常:Could not load org.apache.hadoop.hive.conf.HiveConf. Make sure HIVE_CONF_DIR is set correctly，则需要$HIVE_HOME/lib/*加入到环境变量HADOOP_CLASSPATH中

  - 在sqopp-env.sh下添加如下代码:

    ```
    export HADOOP_CLASSPATH=$HADOOP_CLASSPATH:$HIVE_HOME/lib/*
    ```

- Sqoop1.4.6会自动创建Hive表，Sqoop1.4.7可能与Hive1.2.2版本不兼容，不会自动创建Hive表，虽然已经把数据导入到指定创建的Hive表目录下，但是没有添加元数据，在Hive中查询不到该表

  - 解决方法：把Hive的hive-site.xml拷贝到Sqoop的conf目录

##### 3.1.3、MySQL --> HBase

- Sqoop可以直接从MySQL把数据导入到HBase中，不像Hive有个--hive-import需要分为两步执行

- Sqoop1.4.6只支持HBase1.0.1之前的版本的自动创建HBase表的功能，所以我们得手动创建HBase表

- Sqoop1.4.7支持自动创建HBase表

- 像Sqoop、Oozie要和很多框架进行交互，所以它们和其他框架的版本兼容性就非常重要，所以公司中一般使用cdh版本，cdh版本把版本兼容性全部搞定，不需要我们再操心这些事情！

  ```shell
  bin/sqoop import \
  # ====== MySQL的配置 ======
  --connect jdbc:mysql://hadoop102:3306/company \
  --username root \
  --password 666 \
  --table staff \
  --columns id,name,sex \
  # ====== HBase的配置 ======
  --hbase-table hbase_company \
  --hbase-row-key id \
  --column-family info \
  # Column of the table userd to split work units 测试后发现不加也不影响导入
  --split-by id \
  --hbase-create-table \
  --num-mappers 1 \
  ```

### 3.2、导出数据

- 从HDFS或Hive导出数据到MySQL语法都是一样的，因为Hive的数据本来就放在HDFS上

  ```shell
  bin/sqoop export \
  # ====== MySQL的配置 ======
  --connect jdbc:mysql://hadoop102:3306/company \
  --username root \
  --password 666 \
  --table staff \
  # ====== HDFS的配置 ======
  --num-mappers 1 \
  # 导出目录，这样看是不是HDFS和Hive没区别？
  --export-dir /user/hive/warehouse/staff_hive \
  # --update-key：表示所有操作变成update ... 操作
  # 但是，如果原来表中不存在的id则不会插入进去，只会更新
  --update-key id \
  # --update-mode allowinsert：表示存在的就更新，不存在的就插入
  --update-mode allowinsert \
  # 必须指定分隔符、否则默认不分隔，导出到MySQL会解析错误（可能把一整行字符串当做主键插入）
  --input-fields-terminated-by "\t"
  ```

  - 注意:
    - MySQL中的staff表必须提前存在，否则会抛出异常
      - 由于MySQL的数据类型很多，导出的时候Sqoop不知道该怎么给MySQL的列定义类型，必须我们自己提前创建表，指定MySQL列的类型，所以导出之前MySQL的表必须存在。
    - 默认情况下是在表中增加新行，这样会引起主键冲突，只要有一行插入失败，剩下的都会插入失败

- 到目前为止，Sqoop还不支持直接从HBase导出数据到Mysql。只能先Hive表和HBase表关联，然后再从Hive表导出到Mysql

  - HBase --> Hive外部（关联创建的）--> Hive内部表（通过查询的方式插入数据）--> Sqoop --> Mysql
  - 为啥需要两张Hive作为中间表：因为和HBase整合的时候创建的Hive表中没有存储数据，数据是存储在 HBase中，第二张Hive表中才有数据

### 3.3、脚本打包

- 之前Hive有个hive -e（执行hql语句）或-f（执行hql脚本）的命令，直接执行不用进入hive窗口，通常这些命令都是写到脚本中给crontab或Oozie调用，Sqoop也提供了这样的脚本方便给定时任务调用。

- 创建脚本文件

  ```
  mkdir opt
  touch job_HDFS2RDBMS.opt
  ```

  - Sqoop脚本一般用.opt这样的文件

- 编写Sqoop脚本

  ```shell
  # 导出
  export
  # ====== MySQL配置 ======
  --connect 
  jdbc:mysql://hadoop102:3306/company
  --username 
  root
  --password 
  aaa
  --table 
  staff
  # ====== HDFS配置 ======
  --num-mappers 
  1
  --export-dir 
  /user/hive/warehouse/staff_hive
  --input-fields-terminated-by 
  "\t"
  ```

  - 注意：Sqoop要求参数和参数值必须不能在一行
  - 可以有空行、可以添加注释

- 执行该脚本

  ```
  bin/sqoop --options-file job_HDFS2RDBMS.opt
  ```

## 4、Sqoop常用命令手册

http://bigdataatguigu.applinzi.com/bigdata_sqoop_atguigu/di-4-zhang-sqoop-de-yi-xie-chang-yong-he-can-shu.html

注意：公用参数必须写前面！