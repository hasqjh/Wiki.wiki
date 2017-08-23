# Hadoop常见错误

1.Hadoop常见错误

```
 1、mapreduce报错：java.io.IOException: Split metadata size exceeded 10000000
Java代码  

	1. Failure Info:Job initialization failed: java.io.IOException: Split metadata size exceeded 10000000.   
	2. Aborting job job_201205162059_1073852 at   
	3. org.apache.hadoop.mapreduce.split.SplitMetaInfoReader.readSplitMetaInfo(SplitMetaInfoReader.java:48) at   
	4. org.apache.hadoop.mapred.JobInProgress.createSplits(JobInProgress.java:817) at   
	5. org.apache.hadoop.mapred.JobInProgress.initTasks(JobInProgress.java:711) at   
	6. org.apache.hadoop.mapred.JobTracker.initJob(JobTracker.java:4028) at   
	7. org.apache.hadoop.mapred.EagerTaskInitializationListener$InitJob.run(EagerTaskInitializationListener.java:79) at   
	8. java.util.concurrent.ThreadPoolExecutor$Worker.runTask(ThreadPoolExecutor.java:886) at   
	9. java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:908) at java.lang.Thread.run(Thread.java:662)   

 
出错原因：该job的job.splitmetainfo文件大小超过限制；
 
1. job.splitmetainfo，该文件记录split的元数据信息，job split ----> HDFS block && slave node
  存放路径位于：${hadoop.tmp.dir}/mapred/staging/${user.name}/.staging/jobId/
 
2. 参数mapreduce.jobtracker.split.metainfo.maxsize控制该文件的最大大小，默认为：10000000（10M）
 
 
解决方法：
 
1. 修改mapreduce.jobtracker.split.metainfo.maxsize参数值，但需要重启jobtracker才能生效；
或者是临时指定 bin/hadoop jar jarPackage -Dmapreduce.jobtracker.split.metainfo.maxsize =-1 input output 
2. 该问题的根本原因还是因为input小文件或者目录太多导致的，所以建议合并小文件；


2、Hadoop Map Reduce 限制counter的默认数量120

最近用Hadoop统计将近一亿行的数据,由于每一行的列再加上Overall的统计 counter数量超过了120,故在Hadoop的运行过程中,抛出如下异常:

1. org.apache.hadoop.mapreduce.counters.LimitExceededException: Too many counters: 121 max=120  

由于无法修改Hadoop的配置(因为很多人在用),解决这个异常,我尝试了如下方法进行解决:

1. 在conf配置文件job-local.xml中增加修改Configuration的内容

	1. <property>  
	2.     <name>mapreduce.job.counters.limit</name>  
	3.     <value>200</value>  
	4. </property>  

      运行的时候加上这个参数: *********** -conf job-local.xml ,运行后还是抛上面的LimitExceededException异常,但是在程序中输出con.get("mapreduce.job.counters.limit")的结果已经由120 变为了 200, 说明参数已经设置到con中,但是并没有起作用.

结果: 失败


2. 在程序中直接设置mapreduce.job.counters.limit

[java] view plain copy print?

	1. con.set("mapreduce.job.counters.limit", "200");  
	2. ....  
	3. ....  
	4. logger.info(con.get("mapreduce.job.counters.limit"));  


结果输出已经是200了,但是运行后还是抛出上面的LimitExceededException异常

结果: 失败, 方法 1 和方法 2 的设置过程和结果都是一样的,但是并没有起作用


3. 在Hadoop的配置文件mapred-default.xml 如下内容, 详细见博客: http://blog.csdn.net/xin_jmail/article/details/24086919 , 但是前面说了因为很多项目在用Hadoop机群,不可能因为我的原因就修改整个Hadoop机群的配置

	1. <property>  
	2.           <name>mapreduce.job.counters.limit</name>  
	3.           <value>120</value>  
	4.           <description>Limit on the number of counters allowed per job. </description>  
	5. </property>  

结果: 伪失败


hadoop安装完以后，经常会提示一下警告：

WARN util.NativeCodeLoader: Unable to load native-hadoop library for your platform... 
using builtin-java classes where applicable

搜了好多文章，都说是跟系统位数有关系，我使用的是Centos 6.5 64位操作系统。

前两天在做Docker镜像的时候发现了一个步骤可以解决这个问题，亲试了一下，果然不再提示了。

首先下载hadoop-native-64-2.4.0.tar：
http://dl.bintray.com/sequenceiq/sequenceiq-bin/hadoop-native-64-2.4.0.tar
如果你是hadoop2.6的可以下载下面这个：
http://dl.bintray.com/sequenceiq/sequenceiq-bin/hadoop-native-64-2.6.0.tar
下载完以后，解压到hadoop的native目录下，覆盖原有文件即可。操作如下：
tar -x hadoop-native-64-2.4.0.tar -C  hadoop/lib/native/

4、Hadoop，Error :null Task被 Kill的问题

日志：
Error: null
17/01/10 12:33:01 INFO mapreduce.Job: Task Id : attempt_1478773514714_25425_m_002667_1, Status : FAILED
Error: null
17/01/10 12:33:10 INFO mapreduce.Job: Task Id : attempt_1478773514714_25425_m_002667_2, Status : FAILED
Error: null
17/01/10 12:33:47 INFO mapreduce.Job: Task Id : attempt_1478773514714_25425_m_002667_3, Status : FAILED
Error: null
17/01/10 12:34:40 INFO mapreduce.Job: Task Id : attempt_1478773514714_25425_m_002667_4, Status : FAILED
Error: null
17/01/10 12:36:16 INFO mapreduce.Job: Task Id : attempt_1478773514714_25425_m_002667_5, Status : FAILED
Error: null
17/01/10 12:37:10 INFO mapreduce.Job: Task Id : attempt_1478773514714_25425_m_002667_6, Status : FAILED
Error: null
17/01/10 12:38:47 INFO mapreduce.Job: Task Id : attempt_1478773514714_25425_m_002667_7, Status : FAILED
Error: null
17/01/10 12:39:40 INFO mapreduce.Job: Task Id : attempt_1478773514714_25425_m_002667_8, Status : FAILED

问题：失败的task过多，致使Job杀死，调整mapred.max.map.failures.percent，即使有失败的task，也不会使整个Job挂断
解决：
 
        configuration.set("mapreduce.map.maxattempts","10");
        configuration.set("mapreduce.map.speculative","true");
        configuration.set("mapred.max.map.failures.percent","60");5|-

5、
版本信息： hadoop 2.3.0 hive 0.11.0
1. Application Master 无法访问
点击application mater 链接，出现 http 500 错误，java.lang.Connect.exception： 问题是由于设定web ui时，50030 端口对应的ip地址为0.0.0.0，导致application master 链接无法定位。
解决办法: yarn-site.xml 文件 <property> <description>The address of the RM web application.</description> <name>yarn.resourcemanager.webapp.address</name> <value>xxxxxxxxxx:50030</value> </property> 这是2.3.0 的里面的一个bug 1811 ，2.4.0已经修复
2. History UI 无法访问 和 container 打不开 点击 Tracking URL:History无法访问 问题是 history service 没有启动
解决办法: 配置：选择（xxxxxxxxxx: 作为history sever） <property> <name>yarn.log-aggregation-enable</name> <value>true</value> </property> <property> <name>mapreduce.jobhistory.address</name> <value>xxxxxxxxxx::10020</value> </property>
<property> <name>mapreduce.jobhistory.webapp.address</name> <value>xxxxxxxxxx:19888</value> </property>
sbin/mr-jobhistory-daemon.sh start historyserver 相关链接:http://www.iteblog.com/archives/936
3 yarn 平台的优化 设置 虚拟cpu的个数
 <property>
 <name>yarn.nodemanager.resource.cpu-vcores</name>
<value>23</value> </property>
设置使用的内存
 <property> <name>yarn.nodemanager.resource.memory-mb</name>
<value>61440</value>
<description>the amount of memory on the NodeManager in GB</description> </property>
 设置每个任务最大使用的内存
<property> <name>yarn.scheduler.maximum-allocation-mb</name> <value>49152</value> <source>yarn-default.xml</source> </property>
4 运行任务 提示： Found interface org.apache.hadoop.mapreduce.Counter, but class was expected 修改pom，重新install <dependency> <groupId>org.apache.hadoop</groupId> <artifactId>hadoop-common</artifactId> <version>2.3.0</version> </dependency> <dependency> <groupId>org.apache.hadoop</groupId> <artifactId>hadoop-mapreduce-client-core</artifactId> <version>2.3.0</version> </dependency> <dependency> <groupId>org.apache.mrunit</groupId> <artifactId>mrunit</artifactId> <version>1.0.0</version> <classifier>hadoop2</classifier> <scope>test</scope> </dependency> jdk 换成1.7
5 运行任务提示shuffle内存溢出Java heap space 2014-05-14 16:44:22,010 FATAL [IPC Server handler 4 on 44508] org.apache.hadoop.mapred.TaskAttemptListenerImpl: Task: attempt_1400048775904_0006_r_000004_0 - exited : org.apache.hadoop.mapreduce.task.reduce.Shuffle$ShuffleError: error in shuffle in fetcher#3 at org.apache.hadoop.mapreduce.task.reduce.Shuffle.run(Shuffle.java:134) at org.apache.hadoop.mapred.ReduceTask.run(ReduceTask.java:376) at org.apache.hadoop.mapred.YarnChild$2.run(YarnChild.java:168) at java.security.AccessController.doPrivileged(Native Method) at javax.security.auth.Subject.doAs(Subject.java:415) at org.apache.hadoop.security.UserGroupInformation.doAs(UserGroupInformation.java:1548) at org.apache.hadoop.mapred.YarnChild.main(YarnChild.java:163) Caused by: java.lang.OutOfMemoryError: Java heap space at org.apache.hadoop.io.BoundedByteArrayOutputStream.<init>(BoundedByteArrayOutputStream.java:56) at org.apache.hadoop.io.BoundedByteArrayOutputStream.<init>(BoundedByteArrayOutputStream.java:46) at org.apache.hadoop.mapreduce.task.reduce.InMemoryMapOutput.<init>(InMemoryMapOutput.java:63) at org.apache.hadoop.mapreduce.task.reduce.MergeManagerImpl.unconditionalReserve(MergeManagerImpl.java:297) at org.apache.hadoop.mapreduce.task.reduce.MergeManagerImpl.reserve(MergeManagerImpl.java:287) at org.apache.hadoop.mapreduce.task.reduce.Fetcher.copyMapOutput(Fetcher.java:411) at org.apache.hadoop.mapreduce.task.reduce.Fetcher.copyFromHost(Fetcher.java:341) at org.apache.hadoop.mapreduce.task.reduce.Fetcher.run(Fetcher.java:165)
来源： <http:/xxxxxxxxxx:19888/jobhistory/logs/ST-L09-05-back-tj-yarn15:8034/container_1400048775904_0006_01_000001/job_1400048775904_0006/hadoop/syslog/?start=0>
解决方法：调低mapreduce.reduce.shuffle.memory.limit.percent的值 默认为0.25 现在调成0.10
参考： http://www.sqlparty.com/yarn%E5%9C%A8shuffle%E9%98%B6%E6%AE%B5%E5%86%85%E5%AD%98%E4%B8%8D%E8%B6%B3%E9%97%AE%E9%A2%98error-in-shuffle-in-fetcher/
8  hive 任务自动把join装换mapjoin时内存溢出
解决方法：关闭自动装换，11前的版本默认值为false，后面的为true; 在任务脚本里面加上：set hive.auto.convert.join=false; 或者在hive-site.xml 配上为false；


6、
HDFS-Could not obtain block
Hadoop
 
MapReduce Total cumulative CPU time: 33 seconds 380 msec
Ended Job = job_201308291142_4635 with errors
Error during job, obtaining debugging information...
Job Tracking URL: http://xxx /jobdetails.jsp?jobid=job_201308291142_4635
Examining task ID: task_201308291142_4635_m_000019 (and more) from job job_201308291142_4635
Examining task ID: task_201308291142_4635_m_000007 m(and more) from job job_201308291142_4635
Examining task ID: task_201308291142_4635_m_000009 (and more) from job job_201308291142_4635
 
Task with the most failures(5):
-----
Task ID:
  task_201308291142_4635_m_000009
 
URL:
  http://xxxxxxx:50030/taskdetails.jsp?jobid=job_201308291142_4635&tipid=task_201308291142_4635_m_000009
-----
Diagnostic Messages for this Task:
java.io.IOException: java.io.IOException: org.apache.hadoop.hdfs.BlockMissingException: Could not obtain block: BP-1555036314-10.115.5.16-1375773346340:blk_-2678705702538243931_541142 file=/user/hive/warehouse/playtime/dt=20131119/access_pt.log.2013111904.log
        at org.apache.hadoop.hive.io.HiveIOExceptionHandlerChain.handleRecordReaderNextException(HiveIOExceptionHandlerChain.java:121)
        at org.apache.hadoop.hive.io.HiveIOExceptionHandlerUtil.handleRecordReaderNextException(HiveIOExceptionHandlerUtil.java:77)
        at org.apache.hadoop.hive.shims.HadoopShimsSecure$CombineFileRecordReader.doNextWithExceptionHandler(HadoopShimsSecure.java:330)
        at org.apache.hadoop.hive.shims.HadoopShimsSecure$CombineFileRecordReader.next(HadoopShimsSecure.java:246)
        at org.apache.hadoop.mapred.MapTask$TrackedRecordReader.moveToNext(MapTask.java:215)
        at org.apache.hadoop.mapred.MapTask$TrackedRecordReader.next(MapTask.java:200)
        at org.apache.hadoop.mapred.MapRunner.run(MapRunner.java:48)
        at org.apache.hadoop.mapred.MapTask.runOldMa 
 

	*   Reson
	*  Solution 

     　HDFS FILE 
            - If HDFS block is missing 
         1. confirm status
              Confirm missing block is exit or not.
              If missing block is over 1, file is not able to read. 
 $ hadoop dfsadmin -report
 
 Configured Capacity: 411114887479296 (373.91 TB)
Present Capacity: 411091477784158 (373.89 TB)
DFS Remaining: 411068945908611 (373.87 TB)
DFS Used: 22531875547 (20.98 GB)
DFS Used%: 0.01%
Under replicated blocks: 0
Blocks with corrupt replicas: 0
Missing blocks: 0
 
-------------------------------------------------
Datanodes available: 20 (20 total, 0 dead)
 
             2. detail block file
               hadoop fsck
      hadoop fsck / -files -blocks
    
...
Status: HEALTHY
 Total size:    4056908575 B (Total open files size: 3505453 B)
 Total dirs:    533
 Total files:   15525 (Files currently being written: 2)
 Total blocks (validated):  15479 (avg. block size 262091 B) (Total open file blocks (not validated): 2)
 Minimally replicated blocks:   15479 (100.0 %)
 Over-replicated blocks:    0 (0.0 %)
 Under-replicated blocks:   0 (0.0 %)
 Mis-replicated blocks:     0 (0.0 %)
 Default replication factor:    3
 Average block replication: 3.0094967
 Corrupt blocks:        0
 Missing replicas:      0 (0.0 %)
 Number of data-nodes:      20
 Number of racks:       1
FSCK ended at Tue Nov 19 10:17:19 KST 2013 in 351 milliseconds
 
The filesystem under path '/' is HEALTHY
 
            3.  remove corrupted file

 $ hadoop fsck -delete
 
.....
.........................Status: HEALTHY
 Total size:    4062473881 B (Total open files size: 3505453 B)
 Total dirs:    533
 Total files:   15525 (Files currently being written: 2)
 Total blocks (validated):      15479 (avg. block size 262450 B) (Total open file blocks (not validated): 2)
 Minimally replicated blocks:   15479 (100.0 %)
 Over-replicated blocks:        0 (0.0 %)
 Under-replicated blocks:       0 (0.0 %)
 Mis-replicated blocks:         0 (0.0 %)
 Default replication factor:    3
 Average block replication:     3.0094967
 Corrupt blocks:                0
 Missing replicas:              0 (0.0 %)
 Number of data-nodes:          20
 Number of racks:               1
FSCK ended at Tue Nov 19 10:21:41 KST 2013 in 294 milliseconds
 
 
The filesystem under path '/' is HEALTHY
    
     HIVE FILE 
               -  If hive block is missing 
       alter table drop partition 


7、---------------------------------------------------------------------------------------------------------------

虚拟内存超出：

yarn.nodemanager.vmem-pmem-ratio
解决方法：关闭虚拟内存检查
 <property>
    <name>yarn.nodemanager.vmem-check-enabled</name>
        <value>false</value>

  </property>
其实他主要 就是个虚拟的 ， yarn 预计算他会使用多少内存 ，然后超出虚拟内存就报错，不过实际可能用不了那么多内存，如果用不了就不报oom 否则就oom。
      

```


2.对TextFile格式文件的lzo压缩建立index索引


```

hadoop中可以对文件进行压缩，可以采用gzip、lzo、snappy等压缩算法。
对于lzo压缩，常用的有LzoCodec和lzopCodec，可以对sequenceFile和TextFile进行压缩，但是有一点，对TextFile压缩后，mapred对压缩后的文件默认是不能够进行split操作，需要对该lzo压缩文件进行index操作，生成lzo.index文件，map操作才可以进行split。
/hadoop jar hadoop-lzo.jar com.hadoop.compression.lzo.LzoIndexer   xxx.lzo
索引完成后，在lzo压缩文件的相同目录下，生成.lzo.index文件
 
需要说明的是，
1、不支持对sequenceFile 生成.lzo格式的压缩文件，虽然支持对sequenceFile压缩
      只支持对Store as textFile的生成.lzo后缀的文件
2、如果设置LzoCodec，那么就生成.lzo后缀的文件，可以用LzoIndexer 进行支持split的index计算，如果设置LzopCodec，那么生成.lzo_deflate后缀的文件，不支持建立index。


```

3.Hadoop在运行几个T数据量时报堆内存溢出

```
Hadoop提交作业，运行几个T数据量，由于数据量巨大，造成HADOOP频频的报出JAVA堆内存溢出。
错误日志：
Error: java.lang.OutOfMemoryError: Java heap space
        at sun.net.www.http.ChunkedInputStream.processRaw(ChunkedInputStream.java:354)
        at sun.net.www.http.ChunkedInputStream.readAheadNonBlocking(ChunkedInputStream.java:511)
        at sun.net.www.http.ChunkedInputStream.readAhead(ChunkedInputStream.java:602)
        at sun.net.www.http.ChunkedInputStream.hurry(ChunkedInputStream.java:759)
        at sun.net.www.http.ChunkedInputStream.closeUnderlying(ChunkedInputStream.java:216)
        at sun.net.www.http.ChunkedInputStream.close(ChunkedInputStream.java:740)
        at java.io.FilterInputStream.close(FilterInputStream.java:172)
        at sun.net.www.protocol.http.HttpURLConnection$HttpInputStream.close(HttpURLConnection.java:2456)
        at org.apache.hadoop.mapred.ReduceTask$ReduceCopier$ShuffleRamManager.reserve(ReduceTask.java:1052)
        at org.apache.hadoop.mapred.ReduceTask$ReduceCopier$MapOutputCopier.shuffleInMemory(ReduceTask.java:1580)
        at org.apache.hadoop.mapred.ReduceTask$ReduceCopier$MapOutputCopier.getMapOutput(ReduceTask.java:1472)
        at org.apache

解决方案:

      调整hadoop-env.sh文件，增大datanode节点的JVM内存：
        export HADOOP_DATANODE_OPTS="-Xmx26214m -Xms256m -Dcom.sun.management.jmxremote $HADOOP_DATANODE_OPTS"
        将所有配置文件统一，重新启动集群。
        问题还是依旧出现“Java heap space ”
调整mapred-site.xml文件，增加JVM的重用次数：
        <property>
                <name>mapred.job.reuse.jvm.num.tasks</name>
                <value>50</value>
        </property>
将所有配置文件统一，重新启动集群。
设置了jvm复用，即一个job内，多个task共享jvm，避免多次启动jvm，浪费资源和时间。提高运行效率，减少JOB执行的时间。

```

4.Hadoop distcp错误（fork错误）

```
当前hadoop版本2.6.0，在使用distcp拷贝数据时，始终报错如下：
Error: java.io.IOException: File copy failed: hftp://A:50070/user/hive/warehouse/sdk.db/log/tt=2016091608/k1_.1473984000418 --> webhdfs://B:50070/user/hive/warehouse/idmap.db/log/tt=2016091608/k1_.1473984000418
        at org.apache.hadoop.tools.mapred.CopyMapper.copyFileWithRetry(CopyMapper.java:284)
        at org.apache.hadoop.tools.mapred.CopyMapper.map(CopyMapper.java:252)
        at org.apache.hadoop.tools.mapred.CopyMapper.map(CopyMapper.java:50)
        at org.apache.hadoop.mapreduce.Mapper.run(Mapper.java:145)
        at org.apache.hadoop.mapred.MapTask.runNewMapper(MapTask.java:787)
        at org.apache.hadoop.mapred.MapTask.run(MapTask.java:341)
        at org.apache.hadoop.mapred.YarnChild$2.run(YarnChild.java:163)
        at java.security.AccessController.doPrivileged(Native Method)
        at javax.security.auth.Subject.doAs(Subject.java:415)
        at org.apache.hadoop.security.UserGroupInformation.doAs(UserGroupInformation.java:1671)
        at org.apache.hadoop.mapred.YarnChild.main(YarnChild.java:158)
Caused by: java.io.IOException: Couldn't run retriable-command: Copying hftp://A:50070/user/hive/warehouse/sdk.db/log/tt=2016091608/k1_.1473984000418 to webhdfs://B:50070/user/hive/warehouse/idmap.db/log/tt=2016091608/k1_.1473984000418
        at org.apache.hadoop.tools.util.RetriableCommand.execute(RetriableCommand.java:101)
        at org.apache.hadoop.tools.mapred.CopyMapper.copyFileWithRetry(CopyMapper.java:280)
        ... 10 more
Caused by: java.io.IOException: Mismatch in length of source:hftp://A:50070/user/hive/warehouse/sdk.db/log/tt=2016091608/k1_.1473984000418 and target:webhdfs://B:50070/user/hive/warehouse/idmap.db/log/tt=2016091608/.distcp.tmp.attempt_1470826899353_60634_m_000000_0
        at org.apache.hadoop.tools.mapred.RetriableFileCopyCommand.compareFileLengths(RetriableFileCopyCommand.java:194)
        at org.apache.hadoop.tools.mapred.RetriableFileCopyCommand.doCopy(RetriableFileCopyCommand.java:127)
        at org.apache.hadoop.tools.mapred.RetriableFileCopyCommand.doExecute(RetriableFileCopyCommand.java:100)
        at org.apache.hadoop.tools.util.RetriableCommand.execute(RetriableCommand.java:87)
        ... 11 more

查看文件文件状态，如下：
# sudo -u hdfs hdfs fsck -openforwrite /user/hive/warehouse/sdk.db/log/tt=2016091608/k1_.1473984000418
Connecting to namenode via http://A:50070
FSCK started by hdfs (auth:SIMPLE) from /10.6.25.21 for path /user/hive/warehouse/sdk.db/log/tt=2016091608/k1_.1473984000418 at Fri Dec 23 12:00:41 CST 2016
/user/hive/warehouse/sdk.db/log/tt=2016091608/k1_.1473984000418 545955110 bytes, 5 block(s), OPENFORWRITE: Status: HEALTHY
 Total size:    545955110 B
 Total dirs:    0
 Total files:   1
 Total symlinks:                0
 Total blocks (validated):      5 (avg. block size 109191022 B)
 Minimally replicated blocks:   5 (100.0 %)
 Over-replicated blocks:        0 (0.0 %)
 Under-replicated blocks:       0 (0.0 %)
 Mis-replicated blocks:         0 (0.0 %)
 Default replication factor:    3
 Average block replication:     3.0
 Corrupt blocks:                0
 Missing replicas:              0 (0.0 %)
 Number of data-nodes:          58
 Number of racks:               1
FSCK ended at Fri Dec 23 12:00:41 CST 2016 in 1 milliseconds

执行recoverLease操作，如下：
# sudo -u flume hdfs debug recoverLease -path /user/hive/warehouse/sdk.db/log/tt=2016091608/k1_.1473984000418
recoverLease returned false.
Giving up on recoverLease for /user/hive/warehouse/sdk.db/log/tt=2016091608/k1_.1473984000418 after 1 try.
[root@bd15-026 ~]# sudo -u hdfs hdfs dfs -ls /user/hive/warehouse/sdk.db/log/tt=2016091608/
Found 3 items
-rwxrwxr-x+  3 flume hive  654612572 2016-12-23 12:04 /user/hive/warehouse/sdk.db/log/tt=2016091608/k1_.1473984000418
-rw-r--r--   3 hdfs  hive  654612572 2016-12-23 11:57 /user/hive/warehouse/sdk.db/log/tt=2016091608/k1_.1473984000418_new
-rwxrwxr-x+  3 flume hive  656178310 2016-09-16 09:02 /user/hive/warehouse/sdk.db/log/tt=2016091608/k1_.1473985936422
# sudo -u hdfs hdfs fsck -openforwrite /user/hive/warehouse/sdk.db/log/tt=2016091608/k1_.1473984000418
Connecting to namenode via http://bd15-001:50070
FSCK started by hdfs (auth:SIMPLE) from /10.6.25.21 for path /user/hive/warehouse/sdk.db/log/tt=2016091608/k1_.1473984000418 at Fri Dec 23 12:04:42 CST 2016
.Status: HEALTHY
 Total size:    654612572 B
 Total dirs:    0
 Total files:   1
 Total symlinks:                0
 Total blocks (validated):      5 (avg. block size 130922514 B)
 Minimally replicated blocks:   5 (100.0 %)
 Over-replicated blocks:        0 (0.0 %)
 Under-replicated blocks:       0 (0.0 %)
 Mis-replicated blocks:         0 (0.0 %)
 Default replication factor:    3
 Average block replication:     3.0
 Corrupt blocks:                0
 Missing replicas:              0 (0.0 %)
 Number of data-nodes:          58
 Number of racks:               1
FSCK ended at Fri Dec 23 12:04:42 CST 2016 in 0 milliseconds


The filesystem under path '/user/hive/warehouse/sdk.db/log/tt=2016091608/k1_.1473984000418' is HEALTHY

再次执行distcp，文件成功。
由上知，在拷贝过程中，也发生了recoverLease的过程。


```
