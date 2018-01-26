
## Kylin Env
环境安装：
CDH5.8.2 Kylin安装

```

下载Kylin:
https://archive.apache.org/dist/kylin/
或
http://mirrors.cnnic.cn/apache/kylin/apache-kylin-1.5.4.1/apache-kylin-1.5.4.1-cdh5.7-bin.tar.gz
下载CDH:
本次下载cdh quickstart 5.8 vm 版本（可能会出时钟偏差未启动ntpd的问题，配置ntpd即可）
```
- 1、配置环境变量
vi /etc/profile

```
export JAVA_HOME=/usr/local/jdk1.7.0_67
export KYLIN_HOME=/opt/apache-kylin-1.5.4.1-cdh5.7-bin
export HBASE_HOME=/opt/cloudera/parcels/CDH-5.8.2-1.cdh5.8.2.p0.3/lib/hbase
export HADOOP_HOME=/opt/cloudera/parcels/CDH-5.8.2-1.cdh5.8.2.p0.3
export HIVE_HOME=/opt/cloudera/parcels/CDH-5.8.2-1.cdh5.8.2.p0.3/lib/hive
export HADOOP_CMD=/opt/cloudera/parcels/CDH-5.8.2-1.cdh5.8.2.p0.3/lib/hadoop/bin/hadoop

```
source /etc/profile
echo $KYLIN_HOME

- 2、检查
到安装目录下 kylin/bin下

```
su hdfs
./check-env.sh

```

- 3、启动和停止

启动

```sudo ./kylin.sh start```
- 4、停止
```sudo ./kylin.sh stop```
- 5、查看日志
```tail -f kylin/logs/kylin.log```
- 6、web入口
```
http://xxx.xxx.xxx.xxx:7070/kylin/login
用户名密码必须大写
ADMIN/KYLIN
```
- 生成测试数据

```
$KYLIN_HOME/bin/sample.sh
```
- 重启 kylin服务将caches刷新
```
$KYLIN_HOME/bin/kylin.sh stop
$KYLIN_HOME/bin/kylin.sh start
```
## kylin 修改密码
1、修改kylinSecurity.xml文件

解压kylin.war

jar -xvfkylin.war

解压到当前目录

修改<scr:user name标签，可添加一行用户，也可删除用户，可以修改其密码。
其密码使用sping加密。
加密方法为：
```
org.springframework.security.crypto.password.PasswordEncoder encoder
        = new org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder();
try {
    String ycode = "KylinY";
    String encodedPassword = encoder.encode(ycode);
    System.out.println("原始密码:");
    System.out.println(ycode);
    System.out.println("加密后:");
    System.out.println(encodedPassword);
} catch (Exception e) {
    System.out.println("请输入要加密的内容");
} finally {
}
```
需 要添加Jar包pom依赖：
```
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-core</artifactId>
    <version>4.0.0.RELEASE</version>
</dependency>
```

kylinSecurity.xml文件修改后：
```
<beans profile="testing">
<!-- user auth -->
<bean id="passwordEncoder" class="org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder" />
<scr:authentication-manager alias="testingAuthenticationManager">
<scr:authentication-provider>
<scr:user-service>
<scr:user name="MODELER" password="$2a$10$Le5ernTeGNIARwMJsY0WaOLioNQdb0QD11DwjeyNqqNRp5NaDo2FG" authorities="ROLE_MODELER" />
<scr:user name="ANALYST" password="$2a$10$s4INO3XHjPP5Vm2xH027Ce9QeXWdrfq5pvzuGr9z/lQmHqi0rsbNi" authorities="ROLE_ANALYST" />
<scr:user name="ADMIN" password="$2a$10$SaJwSk4FTZDFD5KqpX7Wbem8vd3/O473ZewW5Fo.Vw/7lHTSBzQwi" authorities="ROLE_MODELER, ROLE_ANALYST, ROLE_ADMIN" />
</scr:user-service>
<scr:password-encoder>
```
2、打包
把当前目录下的所有文件打包成kylin.war
jar -cvf kylin.war ./

-c   创建war包
-v   显示过程信息
-f    
-M
-0   这个是阿拉伯数字，只打包不压缩的意思



## Kylin Basic
### Kylin 部署的方式

```
使用Kylin构建企业大数据分析平台的4种部署方式
本篇博客重点介绍如何使用Kylin来构建大数据分析平台。根据官网介绍，其实部署Kylin非常简单，称为非侵入式安装，也就是不需要去修改已有的

Hadoop大数据平台。你只需要根据的环境下载适合的Kylin安装包，选择一个Hadoop节点部署即可，Kylin使用标准的Hadoop API跟各个组件进行通信，不需要对现有的Hadoop安装额外的Agent。

      Kylin部署的架构是一个分层的结构，最底层是数据来源层，我们可以通过Sqoop等工具将数据迁移到HDFS分布式文件系统。Kylin依赖Hadoop平台，包括组件HBase，Hive，MapReduce等，即Kylin运行在Hadoop构建的大数据层之上，Kylin平台部署好之后，业务系统连接Kylin，Kylin就把压力发布到Hadoop上做并行计算和查询。

 

对于Kylin的部署架构，一般都四种典型部署方式，从简单到复杂。

 

1. 第一种方式：

 

单实例部署方式（Single instance）。在Hadoop集群的一个节点上部署，然后启动即可。建模人员通过Kylin Web登录，进行建模和创建Cube。业务分析系统等发送SQL到Kylin，Kylin查询Cube并返回结果。

 

这种部署最大特点是简单快捷，而是单点，如果并发请求比较多（QPS > 50），单台Kylin节点将成为瓶颈，所以推荐使用集群（Cluster）部署方式。

 

2. 第二种方式：

 

Kylin部署集群方式相对来说也简单，只需要增加Kylin的节点数，因为Kylin的元数据（Metadata）是存储在HBase中，只需要在Kylin中配置，让Kylin的每个节点都能访问同一个Metadata表就形成了Kylin集群（kylin.metadata.url 值相同）。并且Kylin集群中只有一个Kylin实例运行任务引擎（kylin.server.mode＝all)，其它Kylin实例都是查询引擎(kylin.server.mode=query)模式。通常可以使用LDAP来管理用户权限。

 

为了实现负载均衡，即将不同用户的访问请求通过Load Balancer（负载均衡器）（比如lvs，nginx等）分发到每个Kylin节点，保证Kylin集群负载均衡。对于负载均衡器可以启用SSL加密，安装防火墙，对外部用户只用暴露负载均衡器的地址和端口号，这样也保证Kylin系统对外部来说是隔离的。

 

我们的生产环境中使用的LB是nginx，用户通过LB的地址访问Kylin时，LB将请求通过负载均衡调度算法分发到Kylin集群的某一个节点，不会出现单点问题，同时如果某一个Kylin节点挂掉了，也不会影响用户的分析。

 

这种方式也不是完美的，但是一般场景下是可以满足的。

 概要： 可通过配置一台单节点的Kylin,然后，同步kylin的所有的配置到另一台服务器，并在多台不同的服务中，修改kylin.properties，添加所有机器的访问url 到kylin.rest.servers中。（前提，多台机器有hadoop,hive,hbase等的gateway）
3. 第三种方式：

 

Kylin非常适合读写分离，原因是Kylin的工作负载有两种：

 

Cube的计算，调用MapReduce进行批量计算，而且延时很长的计算，需要密集的CPU和IO资源
在线的实时查询计算，就是Cube计算结束后进行查询，而且都是只读的操作，要求响应快，延迟低。
 

通过分析，我们发现第一种Cube的计算会对集群带来很大负载，从而会影响在线的实时查询计算，所有需要做读写分离。如果你的环境，基本都是利用夜间执行Cube计算，白天上班时间进行查询分析，那么可以考虑采用第二种部署方式。

 

其实Kylin也很容易部署这种组网方式。你需要单独部署一套HBase集群，在部署Kylin时，Hadoop配置项指向运算的集群，HBase的配置项指向单独部署的HBase集群。说白了，就是Hadoop和HBase集群的分离。

 

这种部署方式通常有以下步骤：

 

步骤一：分布部署Hadoop（MapReduce计算集群，以下简称计算）集群和HBase（HDFS存储，以下简称存储）集群；两套集群环境的Hadoop核心版本要一致，分别有各自的HDFS、Zookeeper等组件；

 

步骤二：在准备运行Kylin的服务器上，安装和配置Hadoop（计算）集群的客户端；通过 hadoop , hdfs , hive , mapred 等命令，可以访问Hadoop集群上的服务和资源；

 

步骤三：在准备运行Kylin的服务器上，安装和配置HBase（存储）集群的HBase客户端；通过 hbase 命令，可以访问和操作HBase集群；

 

步骤四：确保Hadoop（计算）集群和HBase（存储）集群的网络互通，且无需额外验证；可以从Hadoop（计算）集群的任一节点上，拷贝文件到HBase（存储）集群的任一节点；

 

步骤五：确保在准备运行Kylin的服务器上，通过hdfs命令行加上HBase集群NameNode地址的方式（比如hdfs dfs -ls hdfs://pro-jsz800000:8020/），可以访问和操作存储集群的HDFS。

 

步骤六：为了提升Kylin查询响应效率，准备运行Kylin的服务器，在网络上应靠近HBase集群，以确保密集查询时的网络低延迟；

 

步骤七：编辑conf/kylin.properties，设置 kylin.hbase.cluster.fs 为HBase集群HDFS的url，例如：kylin.hbase.cluster.fs=hdfs://pro-jsz800000:8020

 

步骤八：重启Kylin服务实例



概要： 读写分离的kylin配置是通过把Hbase和hdfs单独出来，然后配置kylin.properties里面的kylin.hbase.cluster.fs为单独hbase集群的hdfs地址，把单独hbase集群的hbase-site.xml文件拷贝至$KYLIN_HOME/conf目录下，启动kylin的用户有单独hbase集群的hdfs读写权限。然后可通过配置一台单节点的Kylin,然后，同步kylin的所有的配置到另几台服务器，并在多台不同的服务中，修改kylin.properties，添加所有机器的访问url 到kylin.rest.servers中。（前提，多台机器有hadoop,hive等的gateway，hbase单独集群要有gateway）
Apache kylin原生的集群的tomcat 的query server主要性能瓶颈在于tomcat ，应该适当 加大tomcat内存和调整gc策略等。



4. 第四种方式：

 

前面三种方式，应该是绝大多数公司或个人研究采用的部署方式，其实还有一种更高级的部署是Staging和production多环境的部署。其实做开发的一般都会经历这样的环境，我们一个需求完成后，首先会进行开发环境测试，然后部署到Staging（可以理解为Production生产环境的镜像，或者测试环境），最后没有问题后才会发布到Production生产环境，这样做可以避免不当的设计导致对生产环境的破坏。

 

使用这种方案的场景：

 

假如一个新用户使用Kylin，可能他对Cube设计不是很熟悉，创建了一个非常不好的Cube，导致Cube计算时产生大量的不必要的运算，或者查询花费的时间很长，会对其他业务造成影响。我们不希望这个有问题的Cube能进入生产环境，那么就需要建立一个Staging环境，或则成为QA的环境。

 

Kylin提供了一个工具，几分钟就可以将一个Cube从Staging环境迁移到Production环境，不需要在新环境中重新build。因为在生产环境的Cube，将不允许修改，只能做增量的build。这样做保证了Staging和Production的分离，保证发布到Production上的Cube都是经过评审过的，所以对Production环境不会造成不可预料的影响，从而保证了Production环境的稳定。


实测：
 
kylin集群安装 ：

1、配置好单单点的Kylin，配置好HBase的cluster fs,把hbase-site.xml拷贝至conf目录下，配置多台机器 的restserver
2、把单点的Kylin配置整 体拷贝至其他节点，从而组成一个集群。
（机器 本身实现了hbase和yarn的分离）
3、在多个节点中，每个都是admin用户，每 个都 是 mode=all，通过 配置analyst用户的权限 设置，从而达到在多个用户上出现不同的查询结果 。




4、启动kylin的用户一定要有hdfs读写权限（根据 kylin.properties里面的working.dir而定） 

Kylin Cube 优化工具：Kybot
https://kybot.io/#/kybot/

```


```
====== Apache Kylin部署 ======
此次配置为读写分离，分别使用了三台机器，一台写 build , 两台读 query ，两台query机器做负载

^ 机器 ^描述 ^用户名^密码^
|gw1.data.yoyi|负责kylin的build| Admin|KYLIN| 
|10.0.3.98|负责kylin的query|ANALYST|ANALYST|
|10.0.3.95|负责kylin的query|ANALYST|ANALYST|


==== 配置流程 ====
=== 1、Hbase和yarn分离 ===
   搭建新的hbase集群，分离计算平台
=== 2、下载Kylin安装包 ===
   下载kylin 安装包 apache-kylin-1.6.0-cdh5.7-bin.tar.gz,并解压
=== 3、拷贝配置文件 ===
   拷贝分离的hbase集群的hbase-site.xml至$KYLIN_HOME下的conf目录下
=== 4、配置kylin.properties ===
配置$KYLIN_HOME/conf/kylin.properties
   修改 kylin.hbase.cluster.fs=hdfs://nms1.data.yoyi:8020（hbase集群的hdfs地址），
   修改kylin.hdfs.working.dir=/user/ads/kylin
   kylin.hbase.default.compression.codec=snappy,kylin.owner=ads@data.yoyi
   kylin.hbase.region.cut.small=5
   kylin.hbase.region.cut.medium=10
   kylin.hbase.region.cut.large=50
   kylin.rest.servers=gw1.data.yoyi,api1.data.yoyi:7070,api2.data.yoyi:7070
=== 5、配置GC ===
此配置目的在于减缓tomcat的压力，根据线上历史出现问题故障，发现每次大的查询都会利用协处理器在endpoint端做计算，导致tomcat压力过大，所以采用如下配置。

vim $KYLIN_HOME/bin/setenv.sh
   export KYLIN_JVM_SETTINGS="-Xms48000M -Xmx48000M -Xmn3000M -XX:PermSize=3000M -Xss256K -XX:MaxPermSize=3000M -XX:SurvivorRatio=65536 -XX:MaxTenuringThreshold=0 -Xnoclassgc -XX:+DisableExplicitGC -XX:+UseParNewGC -XX:+UseConcMarkSweepGC -XX:+UseCMSCompactAtFullCollection -XX:CMSFullGCsBeforeCompaction=0 -XX:+CMSClassUnloadingEnabled -XX:-CMSParallelRemarkEnabled -XX:CMSInitiatingOccupancyFraction=90 -XX:SoftRefLRUPolicyMSPerMB=0 -XX:+PrintClassHistogram -XX:+PrintGCDetails -XX:+PrintGCTimeStamps -XX:+PrintHeapAtGC -Xloggc:$KYLIN_HOME/logs/kylin.gc.$$ -XX:GCLogFileSize=256M"
<note important>此配置的参数主要意思为：（机器为64Gm内存）调大堆和永久代的大小，每个线程的堆栈大小。禁用类垃圾回收,禁止System.gc(),对年轻代采用多线程并行回收，老年代到达90%时候进行并发地垃圾清理（默认的是单线程的收集，会造成stoptheword）
</note>
==== 6、拷贝配置====
拷贝配置文件$KYLIN_HOME至两台query服务器

==== 7、完成  ====
启动所有节点的kylin即可，另两台query服务器做了密码屏蔽，暂不介绍。
  $KYLIN_HOME/bin/kylin.sh start
==== meta 恢复====
拷贝线上meta数据（ 此次安装拷贝meta_2017_12_13_01_00_04），恢复meta
    $KYLIN_HOME/bin/metastore.sh restore meta_backups/meta_2017_12_13_01_00_04
 <note important>如果是第二次恢复meta，则需要 重置meta信息，执行 bin/metastore.sh reset</note>

==== 存储器清理 ====
清理Kylin的中间存储数据(HDFS & HBase Tables)
   ${KYLIN_HOME}/bin/kylin.sh org.apache.kylin.storage.hbase.util.StorageCleanupJob --delete false 
根据上面的输出结果，挑选一两个资源看看是否是不再需要的。接着，在上面的命令基础上添加“–delete true”选项，开始执行清理操作，命令执行完成后，中间的HDFS文和盒HTables表就被删除了。

==== 定时备份meta信息 ====


```