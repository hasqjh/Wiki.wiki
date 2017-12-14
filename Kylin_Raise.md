# Kylin 优化
- 以下观点有部分摘抄于网络
## 常用优化
```
1.生产场景
号称亚秒级的大数据分析引擎---Apache Kylin就要投产了，但这只OLAP中的神兽，在build数据的时候，速度奇慢且太耗空间，大概一个月的数据，build将近半个小时，且大小将近2GB！！！

2.需求
如何正确驾驭这只OLAP界的“神兽”，让它发挥应有的水平，降低数据膨胀率并且缩短Cube的build时间。

3.解决方案
①数据层面
生产场景中Kylin是以Hive做MetaData的，之前会有这么一种Cube，一个大表，关联两个数据量也颇多的表，经Kylin官方人士解答，这样子是不行的，所以更新后的建表方案转为若干大表关联成的一个视图，类似一张宽表，作为Cube的主表，而和这个主表相关联的lookup表均为数据量相当小的小表。

②Kylin层面
1.尽量将需要展现的字段作为维度，没必要所有的一股脑加进去。
2.每次查询或者要经常group by的字段作为Mandatory维度。且该维度放在rowkey的最前面。
3.将数量相近也就是说某两个字段通过select count("字段名")获取的结果近似1:1，设置为joint维度。
4.rowkey的顺序按查询频率从高到低，从前往后排。
5.将经常出现在同一SQL中的不同维度放置在一个维度组中，将从不出现在一个SQL查询中的不同维度设置在不同的维度组中。
6.Dictionary默认为dict类型，如果某个字段中的值非常大（小幽遇到过的一个字段中的值保存成文本足足有23Kb！！！），大到以至或者可能使得Cube在build过程中出现OOM的错误，则需要将该字段的值设置为fixed_length类型,取可以展现这个维度的前length个字节，比如对于之前那个23kb的字段值，经和业务人员协商，发现取前4000个字节就可以表示这个字段了。所以fixed_length的值设置为4000.值得一提的是，Dictionary默认为false，是不给该字段在内存中建立词典树的，而更改为true则表示给该字段建立词典树。有词典树，则会优化带有该字段的SQL查询，提升查询速度，但相应地也会消耗一些内存。

4.优化结果
经过优化，近似每月数据量均匀分布的一年Cube，build时长均在10min中以内，且大小也维持在10M以内。

5.参考文献
Apache Kylin的Joint Dimensions怎么用
Kylin使用之创建Cube和高级设置
6、使用Apache Kylin的实践总结

1、大的事实表采用天分区增量构建，为了不影响查询性能，可以定期做合并(Merge)，周期可以根据实际情况确定，我们一周进行一次合并。

2、对于维表比较大的情况，或者查询Select部分存在复杂的逻辑判断，存在Apache Kylin不支持的函数或语句时，可以将事实表和维表的关联处理创建为Hive视图，之后根据视图创建Cube模型。

3、每次查询必然带有的条件建议在字典设置步骤将其设置为Mandatory。这样会最终 Build出来Cube的大小会减少一半。

4、Cube的维度如果超过10个，建议将常用的聚合字段做分组，我们对于最大的16个维度分了三个组，每组大概在5个维度左右。

5、Cube定义中RowKey顺序：Mandatory维度，Where过滤条件中出现频率较多的维度，高基数维度，低基数维度。

6、对于Hierarchies，Derived维度方面配置优化可以参考社区文档：

    http://kylin.incubator.apache.org/docs/howto/howto_optimize_cubes.html

7、部署层面，可以通过Nginx在前端做负载均衡，后端启动多个Query Server接收查询请求处理。

```



## Kylin配置优化
配置优化可以从 资源使用优化，hive配置优化，hbase配置优化
```
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

1、Kylin_job_conf.xml配置：

<configuration>

<property>
<name>mapreduce.job.split.metainfo.maxsize</name>
<value>-1</value>
<description>The maximum permissible size of the split metainfo file.
The JobTracker won't attempt to read split metainfo files bigger than
the configured value. No limits if set to -1.
</description>
</property>

<property>
<name>mapred.compress.map.output</name>
<value>true</value>
<description>Compress map outputs</description>
</property>

<property>
<name>mapred.map.output.compression.codec</name>
<value>org.apache.hadoop.io.compress.SnappyCodec</value>
<description>The compression codec to use for map outputs
</description>
</property>

<property>
<name>mapred.output.compress</name>
<value>true</value>
<description>Compress the output of a MapReduce job</description>
</property>

<property>
<name>mapred.output.compression.codec</name>
<value>org.apache.hadoop.io.compress.SnappyCodec</value>
<description>The compression codec to use for job outputs
</description>
</property>

<property>
<name>mapred.output.compression.type</name>
<value>BLOCK</value>
<description>The compression type to use for job outputs</description>
</property>


<property>
<name>mapreduce.job.max.split.locations</name>
<value>2000</value>
<description>No description</description>
</property>

<property>
<name>dfs.replication</name>
<value>2</value>
<description>Block replication</description>
</property>

<property>
<name>mapred.task.timeout</name>
<value>3600000</value>
<description>Set task timeout to 1 hour</description>
</property>

<property>
<name>mapreduce.reduce.java.opts</name>
<value>-Djava.net.preferIPv4Stack=true -Xmx2000000000</value>
</property>
<property>
<name>mapreduce.reduce.memory.mb</name>
<value>3096</value>
</property>

<property>
<name>mapreduce.reduce.shuffle.input.buffer.percent</name>
<value>0.1</value>
</property>

<property>
<name>mapreduce.reduce.shuffle.parallelcopies</name>
<value>7</value>
</property>
<property>
        <name>mapreduce.job.queuename</name>
        <value>root.kylin</value>
</property>
</configuration>


-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------


2、Kylin_hive_conf.xml配置：

<configuration>
<property>
<name>dfs.replication</name>
<value>2</value>
<description>Block replication</description>
</property>

<property>
<name>hive.exec.compress.output</name>
<value>true</value>
<description>enable compress</description>
</property>

<property>
<name>hive.auto.convert.join.noconditionaltask</name>
<value>true</value>
<description>enable map-side join</description>
</property>

<property>
<name>hive.auto.convert.join.noconditionaltask.size</name>
<value>100000000</value>
<description>enable map-side join</description>
</property>

<property>
<name>mapreduce.map.output.compress.codec</name>
<value>org.apache.hadoop.io.compress.SnappyCodec</value>
<description></description>
</property>
<property>
<name>mapreduce.output.fileoutputformat.compress.codec</name>
<value>org.apache.hadoop.io.compress.SnappyCodec</value>
<description></description>
</property>

<property>
<name>mapred.output.compression.type</name>
<value>BLOCK</value>
<description>The compression type to use for job outputs</description>
</property>

<property>
<name>mapreduce.job.split.metainfo.maxsize</name>
<value>-1</value>
<description>The maximum permissible size of the split metainfo file.
The JobTracker won't attempt to read split metainfo files bigger than
the configured value. No limits if set to -1.
</description>
</property>
</configuration>

-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------


3、Kylin.properties配置：

# kylin server's mode
kylin.server.mode=all

# optional information for the owner of kylin platform, it can be your team's email
# currently it will be attached to each kylin's htable attribute
kylin.owner=daming.sun@yoyi.com.cn

# List of web servers in use, this enables one web server instance to sync up with other servers.
kylin.rest.servers=r2s10.data.yoyi:7070,api2.data.yoyi:7070,api1.data.yoyi:7070

# The metadata store in hbase
kylin.metadata.url=kylin_metadata@hbase

# The storage for final cube file in hbase
kylin.storage.url=hbase

# Temp folder in hdfs, make sure user has the right access to the hdfs directory
kylin.hdfs.working.dir=/user/ads/kylin2

# HBase Cluster FileSystem, which serving hbase, format as hdfs://hbase-cluster:8020
# leave empty if hbase running on same cluster with hive and mapreduce
kylin.hbase.cluster.fs=hdfs://r2s6.data.yoyi:8020

kylin.job.mapreduce.default.reduce.input.mb=500

# max job retry on error, default 0: no retry
kylin.job.retry=0

# If true, job engine will not assume that hadoop CLI reside on the same server as it self
# you will have to specify kylin.job.remote.cli.hostname, kylin.job.remote.cli.username and kylin.job.remote.cli.password
# It should not be set to "true" unless you're NOT running Kylin.sh on a hadoop client machine
# (Thus kylin instance has to ssh to another real hadoop client machine to execute hbase,hive,hadoop commands)
kylin.job.run.as.remote.cmd=false

# Only necessary when kylin.job.run.as.remote.cmd=true
kylin.job.remote.cli.hostname=

# Only necessary when kylin.job.run.as.remote.cmd=true
kylin.job.remote.cli.username=

# Only necessary when kylin.job.run.as.remote.cmd=true
kylin.job.remote.cli.password=

# Used by test cases to prepare synthetic data for sample cube
kylin.job.remote.cli.working.dir=/user/ads/tmp/kylin2

# Max count of concurrent jobs running
kylin.job.concurrent.max.limit=10

# Time interval to check hadoop job status
kylin.job.yarn.app.rest.check.interval.seconds=10

# Hive database name for putting the intermediate flat tables
kylin.job.hive.database.for.intermediatetable=tmp

#default compression codec for htable,snappy,lzo,gzip,lz4
kylin.hbase.default.compression.codec=snappy

#the percentage of the sampling, default 100%
kylin.job.cubing.inmem.sampling.percent=100

# The cut size for hbase region, in GB.
kylin.hbase.region.cut=5

# The hfile size of GB, smaller hfile leading to the converting hfile MR has more reducers and be faster
# set 0 to disable this optimization
kylin.hbase.hfile.size.gb=2

# Enable/disable ACL check for cube query
kylin.query.security.enabled=false

# whether get job status from resource manager with kerberos authentication
kylin.job.status.with.kerberos=false


## kylin security configurations

# spring security profile, options: testing, ldap, saml
# with "testing" profile, user can use pre-defined name/pwd like KYLIN/ADMIN to login
kylin.security.profile=testing

# default roles and admin roles in LDAP, for ldap and saml
acl.defaultRole=ROLE_ANALYST,ROLE_MODELER
acl.adminRole=ROLE_ADMIN

#LDAP authentication configuration
ldap.server=ldap://ldap_server:389
ldap.username=
ldap.password=

#LDAP user account directory;
ldap.user.searchBase=
ldap.user.searchPattern=
ldap.user.groupSearchBase=

#LDAP service account directory
ldap.service.searchBase=
ldap.service.searchPattern=
ldap.service.groupSearchBase=

#SAML configurations for SSO
# SAML IDP metadata file location
saml.metadata.file=classpath:sso_metadata.xml
saml.metadata.entityBaseURL=https://hostname/kylin
saml.context.scheme=https
saml.context.serverName=hostname
saml.context.serverPort=443
saml.context.contextPath=/kylin


ganglia.group=
ganglia.port=8664

## Config for mail service

# If true, will send email notification;
mail.enabled=false
mail.host=
mail.username=
mail.password=
mail.sender=

###########################config info for web#######################

#help info ,format{name|displayName|link} ,optional
kylin.web.help.length=4
kylin.web.help.0=start|Getting Started|
kylin.web.help.1=odbc|ODBC Driver|
kylin.web.help.2=tableau|Tableau Guide|
kylin.web.help.3=onboard|Cube Design Tutorial|

#guide user how to build streaming cube
kylin.web.streaming.guide=http://kylin.apache.org/

#hadoop url link ,optional
kylin.web.hadoop=
#job diagnostic url link ,optional
kylin.web.diagnostic=
#contact mail on web page ,optional
kylin.web.contact_mail=

###########################config info for front#######################

#env DEV|QA|PROD
deploy.env=PROD

###########################deprecated configs#######################
kylin.sandbox=true
kylin.web.hive.limit=20
# The cut size for hbase region,
#in GB.
# E.g, for cube whose capacity be marked as "SMALL", split region per 5GB by default
kylin.hbase.region.cut.small=5
kylin.hbase.region.cut.medium=10
kylin.hbase.region.cut.large=50

```

```
JVM:
推荐配置二：
配置一：
#export KYLIN_JVM_SETTINGS="
-Xmx36000M
-Xms36000M
-Xmn3000M
-XX:PermSize=3000M
-XX:MaxPermSize=3000M
-Xss256K
-XX:+DisableExplicitGC
-XX:SurvivorRatio=1
-XX:+UseConcMarkSweepGC
-XX:+UseParNewGC
-XX:+CMSParallelRemarkEnabled
-XX:+UseCMSCompactAtFullCollection
-XX:CMSFullGCsBeforeCompaction=0
-XX:+CMSClassUnloadingEnabled
-XX:LargePageSizeInBytes=1280M
-XX:+UseFastAccessorMethods
-XX:+UseCMSInitiatingOccupancyOnly
-XX:CMSInitiatingOccupancyFraction=70
-XX:SoftRefLRUPolicyMSPerMB=0
-XX:+PrintClassHistogram
-XX:+PrintGCDetails
-XX:+PrintGCTimeStamps
-XX:+PrintHeapAtGC
-Xloggc:$KYLIN_HOME/logs/kylin.gc.$$
"
配置二：
#export KYLIN_JVM_SETTINGS="-Xms48000M -Xmx48000M -Xmn4000M -XX:PermSize=4000M -Xss256K -XX:MaxPermSize=4000M 
-XX:SurvivorRatio=65536 
-XX:MaxTenuringThreshold=0 
-Xnoclassgc 
-XX:+DisableExplicitGC 
-XX:+UseParNewGC 
-XX:+UseConcMarkSweepGC 
-XX:+UseCMSCompactAtFullCollection 
-XX:CMSFullGCsBeforeCompaction=0 
-XX:+CMSClassUnloadingEnabled 
-XX:-CMSParallelRemarkEnabled 
-XX:CMSInitiatingOccupancyFraction=90 
-XX:SoftRefLRUPolicyMSPerMB=0 
-XX:+PrintClassHistogram 
-XX:+PrintGCDetails 
-XX:+PrintGCTimeStamps 
-XX:+PrintHeapAtGC 
-Xloggc:$KYLIN_HOME/logs/kylin.gc.$$ 
-XX:GCLogFileSize=256M"
```

## Kulin元数据管理
```
Kylin组织它所有的元数据(包括cube descriptions and instances, projects, inverted index description and instances,jobs, tables and dictionaries)作为一个层次的文件系统。

然而，Kylin使用HBase来进行存储，而不是普通的文件系统。

我们可以从Kylin的配置文件kylin.properties中查看到：



## The metadata store in hbase

kylin.metadata.url=kylin_metadata@hbase

表示Kylin的元数据被保存在HBase的kylin_metadata表中。

 

备份Kylin的元数据

./bin/metastore.sh backup

这将备份元数据到本地目录KYLIN_HOME/metadata_backps下面，目录的命名格式为：

KYLIN_HOME/meta_backups/meta_year_month_day_hour_minute_second

比如我的Kylin的家目录为/var/lib/kylin/kylin，那么备份数据的目录为：

/var/lib/kylin/kylin/meta_backups/meta_2016_05_01_11_50_32

 

我们来查看一下目录：

[kylin@kylin]$ cd /var/lib/kylin/kylin/meta_backups/meta_2016_05_01_11_50_32

[kylin@meta_2016_05_01_11_50_32]$ ll

total 44

drwxrwxr-x 2 kylin kylin 4096 May  1 11:50 cube

drwxrwxr-x 2 kylin kylin 4096 May  1 11:50 cube_desc

drwxrwxr-x 4 kylin kylin 4096 May  1 11:50 cube_statistics

drwxrwxr-x 6 kylin kylin 4096 May  1 11:50 dict

drwxrwxr-x 2 kylin kylin 4096 May  1 11:50 execute

drwxrwxr-x 2 kylin kylin 4096 May  1 11:50 execute_output

drwxrwxr-x 2 kylin kylin 4096 May  1 11:50 model_desc

drwxrwxr-x 2 kylin kylin 4096 May  1 11:50 project

drwxrwxr-x 2 kylin kylin 4096 May  1 11:50 table

drwxrwxr-x 2 kylin kylin 4096 May  1 11:50 table_exd

drwxrwxr-x 5 kylin kylin 4096 May  1 11:50 table_snapshot

 

恢复元数据 

假如你的Kylin元数据挂掉了，那么我们就可以使用之前备份的数据进行恢复：

1.      首先reset当前Kylin的元数据存储，这将清理掉所有存储在HBase中的Kylin元数据，确保在此之前做过备份

./bin/metastore.sh reset

2.      接着，上传备份的元数据到Kylin的元数据中

./bin/metastore.sh restore $KYLIN_HOME/meta_backups/meta_xxxx_xx_xx_xx_xx_xx

 
从Kylin元数据中清理掉无用的资源

随着时间的推移，有些资源，比如字典,表的快照等变得无用了(cube的segment被删除或合并了)，但是他们仍然占用空间。可以执行如下命令查找和清理无用的元数据：

1.      首先，执行检查，这是安全的操作，不会修改任何内容：

./bin/metastore.sh clean

将需要被删除的资源(resources)罗列出来

2.      接着，在上面的命令中，添加“--delete true”参数，这样就会清理掉哪些无用的资源。切记，在这个命令操作之前，一定要备份Kylin元数据：

./bin/metastore.sh clean --delete true

清理Kylin的中间存储数据(HDFS & HBase Tables)
Kylin在创建cube过程中会在HDFS上生成中间数据。另外，当我们对cube执行purge/drop/merge时，一些HBase的表可能会保留在HBase中，而这些表不再被查询，尽管Kylin会做一些自动的垃圾回收，但是它可能不会覆盖所有方面，所以需要我们能够每隔一段时间做一些离线存储的清理工作。具体步骤如下：

1.     检查哪些资源需要被清理，这个操作不会删除任何内容：

${KYLIN_HOME}/bin/kylin.sh org.apache.kylin.storage.hbase.util.StorageCleanupJob --delete false 
2.     根据上面的输出结果，挑选一两个资源看看是否是不再需要的。接着，在上面的命令基础上添加“–delete true”选项，开始执行清理操作，命令执行完成后，中间的HDFS文和盒HTables表就被删除了。

```