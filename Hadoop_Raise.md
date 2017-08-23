# hadoop性能调优
```
1.运行namenode的节点要稳定
2.多路多核，高频率cpu、大内存
namenode的内存决定了集群保存文件数的总量，resourcemanager也会消耗一定内存
3.从节点的内存需要根据cpu的虚拟核数进行配比
cpu的vcore数=cpu个数*单cpu核数*HT(超线程 数)
内存容量=vcore数*2GB
4.根据数据量集群规模
如有1TB 每天增加10GB
则：（1TB+10GB*365)*3*1.3=17.8TB
节点数=18TB/2TB=9
总节点数=9+2=11（需要加主节点）
5.不要网络io成为瓶颈
交换机要选好的
```

/***hadoop参数调优****/
```
1.dfs.block.size 块越大，元数据越少，但是影响分片时间
2.mapred.local.dir
将中间结果目录设置为分部在多个磁盘以提升写入速度
3.dfs.datanode.hander.count 默认为三
设置datanode处理rpc的线程数，大集群可以适当加大
4.dfs.namenode.hander.count 
设置namenode能够同时处理的请求数，一般为集群规模的自然对数lnN 的20倍
5.yarn的资源模型为container
容器内存
yarn.nodemanager.resource.memory-mb
最小容器内存
yarn.sheduler.minimum-allocation-mb
容器内存增量
yarn.scheduler.increment-allocation-mb
最大容器内存
yarn.sheduler.maximun-allocation-mb
如果内存为120G可以给容器内存设置为100G
```


CPU资源

```
yarn.nodemanager.resource.cpu-vcores
最小虚拟cpu内核数量
yarn.sheduler.minimum-cpu-vcores
容器虚拟cpu内核增量
yarn.scheduler.increment-allocation-mb
最大容器虚拟cpu内核数量
yarn.sheduler.maximun-cpu-vcores

//mapreduce调优1.增大作业并行程度
改变输入分片的大小，增大数量,计算公式
max(mapred.min.split.size,min(mapred.max.split.size,dfs.block.size)) 
默认
mapre.min.split.size=1
mapred.max.split.size=9223372036854775807
dfs.block.size为块的大小
最好分片大小和块大小一样这样可以减少网络传输
```
2.内存
```
Map任务内存
mapreduce.map.memory.bm
Reduce任务内存
mapreduce.reduce.memory.bm
Map任务最大堆栈
mapreduce.map.java.ops.max.heap
Reduce任务最大堆栈
mapreduce.reduce.java.ops.max.heap
ApplicationMaster内存
yarn.app.mapreduce.am.resource.mb
```
3.把所有资源留个shuffle包含拷贝和排序
```
最大洗牌连接
mapred.shuttle.max.connections
I/O排序内存缓冲（MIB)
mapreduce.task.io.sort.mb
I/O排序因子
mapreduce.task.io.sort.fastor
洗牌期间并行传输的默认数量,reduce通过rcp条用map的输出
太大造成拥堵
mapreduce.reduce.shuffle.parallelcopies
压缩map输出
mapreduce.map.output.compress
```
4.MapReduce重要配置参数

```
1.  资源相关参数
(1) mapreduce.map.memory.mb: 一个Map Task可使用的资源上限（单位:MB），默认为1024。如果Map Task实际使用的资源量超过该值，则会被强制杀死。
(2) mapreduce.reduce.memory.mb: 一个Reduce Task可使用的资源上限（单位:MB），默认为1024。如果Reduce Task实际使用的资源量超过该值，则会被强制杀死。
(3) mapreduce.map.java.opts: Map Task的JVM参数，你可以在此配置默认的java heap size等参数, e.g.
“-Xmx1024m -verbose:gc -Xloggc:/tmp/@taskid@.gc” （@taskid@会被Hadoop框架自动换为相应的taskid）, 默认值: “”
(4) mapreduce.reduce.java.opts: Reduce Task的JVM参数，你可以在此配置默认的java heap size等参数, e.g.
“-Xmx1024m -verbose:gc -Xloggc:/tmp/@taskid@.gc”, 默认值: “”
(5) mapreduce.map.cpu.vcores: 每个Map task可使用的最多cpu core数目, 默认值: 1
(6) mapreduce.map.cpu.vcores: 每个Reduce task可使用的最多cpu core数目, 默认值: 1
2.  容错相关参数
(1) mapreduce.map.maxattempts: 每个Map Task最大重试次数，一旦重试参数超过该值，则认为Map Task运行失败，默认值：4。
(2) mapreduce.reduce.maxattempts: 每个Reduce Task最大重试次数，一旦重试参数超过该值，则认为Map Task运行失败，默认值：4。
(3) mapreduce.map.failures.maxpercent: 当失败的Map Task失败比例超过该值为，整个作业则失败，默认值为0. 如果你的应用程序允许丢弃部分输入数据，则该该值设为一个大于0的值，比如5，表示如果有低于5%的Map Task失败（如果一个Map Task重试次数超过mapreduce.map.maxattempts，则认为这个Map Task失败，其对应的输入数据将不会产生任何结果），整个作业扔认为成功。
(4) mapreduce.reduce.failures.maxpercent: 当失败的Reduce Task失败比例超过该值为，整个作业则失败，默认值为0.
(5) mapreduce.task.timeout: Task超时时间，经常需要设置的一个参数，该参数表达的意思为：如果一个task在一定时间内没有任何进入，即不会读取新的数据，也没有输出数据，则认为该task处于block状态，可能是卡住了，也许永远会卡主，为了防止因为用户程序永远block住不退出，则强制设置了一个该超时时间（单位毫秒），默认是300000。如果你的程序对每条输入数据的处理时间过长（比如会访问数据库，通过网络拉取数据等），建议将该参数调大，该参数过小常出现的错误提示是“AttemptID:attempt_14267829456721_123456_m_000224_0 Timed out after 300 secsContainer killed by the ApplicationMaster.”。
3.  本地运行mapreduce 作业
设置以下几个参数:
mapreduce.framework.name=local
mapreduce.jobtracker.address=local
fs.defaultFS=local
4.  效率和稳定性相关参数
(1) mapreduce.map.speculative: 是否为Map Task打开推测执行机制，默认为false
(2) mapreduce.reduce.speculative: 是否为Reduce Task打开推测执行机制，默认为false
(3) mapreduce.job.user.classpath.first & mapreduce.task.classpath.user.precedence：当同一个class同时出现在用户jar包和hadoop jar中时，优先使用哪个jar包中的class，默认为false，表示优先使用hadoop jar中的class。
(4) mapreduce.input.fileinputformat.split.minsize: 每个Map Task处理的数据量（仅针对基于文件的Inputformat有效，比如TextInputFormat，SequenceFileInputFormat），默认为一个block大小，即 134217728。
HBase 相关配置参数(1) hbase.rpc.timeout：rpc的超时时间，默认60s，不建议修改，避免影响正常的业务，在线上环境刚开始配置的是3秒，运行半天后发现了大量的timeout error，原因是有一个region出现了如下问题阻塞了写操作：“Blocking updates … memstore size 434.3m is >= than blocking 256.0m size”可见不能太低。
(2) ipc.socket.timeout：socket建立链接的超时时间，应该小于或者等于rpc的超时时间，默认为20s
(3) hbase.client.retries.number：重试次数，默认为14，可配置为3
(4) hbase.client.pause：重试的休眠时间，默认为1s，可减少，比如100ms
(5) hbase.regionserver.lease.period：scan查询时每次与server交互的超时时间，默认为60s，可不调整。
Spark 相关配置参数1.  效率及稳定性相关参数
建议打开map（注意，在spark引擎中，也只有map和reduce两种task，spark叫ShuffleMapTask和ResultTask）中间结果合并及推测执行功能：
spark.shuffle.consolidateFiles=true
spark.speculation=trure
2.  容错相关参数
建议将这些值调大，比如：
spark.task.maxFailures=8
spark.akka.timeout=300
spark.network.timeout=300
spark.yarn.max.executor.failures=100


```

5.Yarn

```
通过yarn.nodemanager.resource.memory-mb可指定每台nodemanager可分配的内存大小，如对于一台64G的nodemanager而言，若保留8G给操作系统及其他进程用，可将剩余的56G内存分给nodemanager用。
对于container而言，可通过yarn.scheduler.minimum-allocation-mb和yarn.scheduler.maximum-allocation-mb来分配设置单个container可用的最小和最大内存。
Nodemanager会检查container中虚拟内存和物理内存的使用情况，yarn.nodemanager.vmem-pmem-ratio用于指定虚拟内存与物理内存的比值，默认为2.1，即每使用1M的物理内存，最多使用2.1M的虚拟内存。默认情况下，当container使用的内存超过设置物理内存或虚拟内存时，都会发生"Killing container"的情况。container中任务物理内存的设置为上面提过的mapreduce.map/reduce.memory.mb，若超出该值则报错。若map/reduce任务使用的虚拟内存大于yarn.nodemanager.vmem-pmem-ratio * mapreduce.map/reduce.memory.mb，也会报错。可通过yarn.nodemanager.pmem-check-enabled和yarn.nodemanager.vmem-check-enabled停掉物理内存和虚拟内存的检查。
AM使用内存由yarn.app.mapreduce.am.resource.mb指定，AM的JVM的内存大小由yarn.app.mapreduce.am.command-opts指定。


```

6.Scheduler


```
一般情况下，各任务根据scheduler的设置运行在相应的queue中，因此，queue的设置也相当重要。CDH不支持Capacity Scheduler。Fair Scheduler有几个参数如下：

	* yarn.scheduler.fair.preemption
开启抢占后，当一个pool的最小资源请求无法满足时，会从其他pool抢占部分资源。

	* yarn.scheduler.fair.sizebasedweight
按每个app的size大小分配资源。默认关闭，即给所有app分配相同资源。

	* yarn.scheduler.fair.assignmultiple
允许一个heartbeat分配多个container。当小任务很多时，开启这个参数能提高集群吞吐量。


这部分的设置和业务比较紧密，因此这里暂不赘述。


```


7.Shuffle

```
shuffle做为MR奇迹发生的地方，优化好的话能很大程序提高job的运行速度。shuffle的具体过程可参考这里。总得来说应该多给shuffle分配资源，但同时也应确保map和reduce运行正常。优化分为两方面：1)减少磁盘读写次数；2)减少磁盘读写量。
对于前者来言，在map端，可调大mapreduce.task.io.sort.mb的值，减少spill次数；在reduce端的shuffle过程中，a).可调大mapreduce.reduce.shuffle.input.buffer.percent（占mapreduce.reduce.java.opts的比例）的值，以分配更多内存给reduce端的shuffle接收map端的数据。b). 当reduce端copy阶段的内存达到mapred.job.shuffle.merge.percent或map输出结果个数达到mapreduce.reduce.merge.inmem.threshold时，即做merge操作，一般而言，可将mapreduce.reduce.merge.inmem.threshold调整为0来做优化。c). 另外，若reduce函数需求内存不是很多，可提高mapreduce.reduce.input.buffer.percent的值来缓存部分merge合并数据给reduce以减小磁盘读写次数。
对于后者，可将map的中间结果和最终的输出结果进行压缩。对map的中间结果压缩，需设置mapreduce.map.output.compress为True，并指定mapreduce.map.output.compress.codec为需要的编码解码器。对最终结果压缩，需设置mapreduce.output.fileoutputformat.compress为True，并设置mapreduce.output.fileoutputformat.compress.codec为需要的codec，若最终输出会写到SequenceFiles，还可设置mapreduce.output.fileoutputformat.compress.type为BLOCK来提高性能。
另外mapreduce.reduce.shuffle.parallelcopies定义了reduce并发copy map输出的线程个数，当map数较多时，可适当提高该值来提高copy速度。
HDFS其他调整

```