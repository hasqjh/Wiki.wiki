# Hive Raise

## Hive 结构优化
1: USE TEZTez 是一个开源的支持DAG作业的计算框架，它来源于MapReduce框架。可以通过设置
```
set hive.execution.engine=tez;
来启动Tez。
注意Hive2.1.0的版本有一个BUGHIVE-14121。使用Tez的时候需要
set hive.mapjoin.hybridgrace.hashtable=false
```
2: USE ORCFILEORCfile 使用了predicate push-down, compression等多种技术。Hive使用 ORCfile 作为表结构不仅可以节省存储空间，而且能够快速提高Hive Query的速度。
```
CREATE TABLE A_ORC (
    customerID int, 
    name string, 
    age int, 
    address string

) STORED AS ORC tblproperties (“orc.compress" = “SNAPPY”);
```
3: USE VECTORIZATION矢量查询(Vectorized query) 每次处理数据时会将1024行数据组成一个batch进行处理，而不是一行一行进行处理，这样能够显著提高执行速度。
```可以通过设置
set hive.vectorized.execution.enabled = true;
set hive.vectorized.execution.reduce.enabled = true;
开启来。
具体请参考：
[1] https://cwiki.apache.org/confluence/display/Hive/Vectorized+Query+Execution
```

4: COST BASED QUERY OPTIMIZATIONCOST BASED QUERY OPTIMIZATION可以优化hive的每次查询。如果想要使用CBO，需要开启一下选项:
```
set hive.cbo.enable=true;

set hive.compute.query.using.stats=true;

set hive.stats.fetch.column.stats=true;

set hive.stats.fetch.partition.stats=true;

如果我们想要使用CBO，需要通过HIVE的分析模式来收集表的不同统计数据，我们可以通过下面的命令来进行:
analyze table tweets compute statistics for columns;
这样子，HIVE就可以通过消耗评估和不同的执行计划来让我们的查询跑的更快。
更多的查询请看这里.
```

5: WRITE GOOD SQLSQL是一种强有力的解释性语言，在执行sql查询的时候，可以通过不同的sql语法来实现。虽然查询的结果是相同的，但是不同的SQL语句会有不同的性能表现。
```
例如,创建一个点击事件表，表中的每条记录都代表一个事件。
CREATE TABLE clicks (

timestamp date, sessionID string, url string, source_ip string

) STORED as ORC tblproperties (“orc.compress” = “SNAPPY”);

如果想要查询出每个sessionID 最后访问的url，一种可能的执行方式是这样的：
SELECT clicks.* FROM clicks inner join

(select sessionID, max(timestamp) as max_ts from clicks

group by sessionID) latest

ON clicks.sessionID = latest.sessionID and

clicks.timestamp = latest.max_ts;

上面的查询语句通过一个子查询获取每个sessionID最后的访问时间，然后通过inner join
来过滤到其它的事件。下面是另一种方法:
SELECT * FROM

(SELECT *, RANK() over (partition by sessionID,

order by timestamp desc) as rank

FROM clicks) ranked_clicks

WHERE ranked_clicks.rank=1;

第二种方法通过HIVE的开窗函数避免了两个大表的join，这样就能提高查询效率。
其实还有很多其它的优化方式，例如LLAP，优化无止境。

```

## Hive 参数优化

1、Hive常用优化方法

```
1、join连接时的优化：当三个或多个以上的表进行join操作时，如果每个on使用相同的字段连接时只会产生一个mapreduce。
2、join连接时的优化：当多个表进行查询时，从左到右表的大小顺序应该是从小到大。原因：hive在对每行记录操作时会把其他表先缓存起来，直到扫描最后的表进行计算
3、在where字句中增加分区过滤器。
4、当可以使用left semi join 语法时不要使用inner join，前者效率更高。原因：对于左表中指定的一条记录，一旦在右表中找到立即停止扫描。
5、如果所有表中有一张表足够小，则可置于内存中，这样在和其他表进行连接的时候就能完成匹配，省略掉reduce过程。设置属性即可实现，set hive.auto.covert.join=true; 用户可以配置希望被优化的小表的大小 set hive.mapjoin.smalltable.size=2500000; 如果需要使用这两个配置可置入$HOME/.hiverc文件中。
6、同一种数据的多种处理：从一个数据源产生的多个数据聚合，无需每次聚合都需要重新扫描一次。
例如：insert overwrite table student select 　from employee; insert overwrite table person select from employee;
可以优化成：from employee insert overwrite table student select insert overwrite table person select
7、limit调优：limit语句通常是执行整个语句后返回部分结果。set hive.limit.optimize.enable=true;
8、开启并发执行。某个job任务中可能包含众多的阶段，其中某些阶段没有依赖关系可以并发执行，开启并发执行后job任务可以更快的完成。设置属性：set hive.exec.parallel=true;
9、hive提供的严格模式，禁止3种情况下的查询模式。
a：当表为分区表时，where字句后没有分区字段和限制时，不允许执行。
b：当使用order by语句时，必须使用limit字段，因为order by 只会产生一个reduce任务。
c：限制笛卡尔积的查询。
10、合理的设置map和reduce数量。
11、jvm重用。可在hadoop的mapred-site.xml中设置jvm被重用的次数。
```

2、参数优化：

```
set mapreduce.max.split.size = 128000000;
set mapreduce.min.split.size = 100000000;
set hive.input.format = org.apache.hadoop.hive.ql.io.CombineHiveInputFormat;

set hive.merge.mapfiles = true;
set hive.merge.size.per.task = 128000000;

SET hive.exec.compress.output=true;
SET mapreduce.map.output.compress.codec=org.apache.hadoop.io.compress.SnappyCodec;
SET mapred.output.compression.codec=org.apache.hadoop.io.compress.GzipCodec;
SET mapred.output.compression.type=BLOCK;
SET hive.auto.convert.join.noconditionaltask=true;
SET hive.auto.convert.join.noconditionaltask.size=100000000;
```
3、hive merge小文件
 
```
当Hive输入由很多个小文件组成，由于每个小文件都会启动一个map任务，如果文件过小，以至于map任务启动和初始化的时间大于逻辑处理的时间，会造成资源浪费，甚至OOM。
为此，当我们启动一个任务，发现输入数据量小但任务数量多时，需要注意在Map前端进行输入合并
当然，在我们向一个表写数据时，也需要注意输出文件大小

1. Map输入合并小文件
对应参数：
set mapred.max.split.size=256000000;  #每个Map最大输入大小
set mapred.min.split.size.per.node=100000000; #一个节点上split的至少的大小 
set mapred.min.split.size.per.rack=100000000; #一个交换机下split的至少的大小
set hive.input.format=org.apache.Hadoop.hive.ql.io.CombineHiveInputFormat;  #执行Map前进行小文件合并

在开启了org.apache.hadoop.hive.ql.io.CombineHiveInputFormat后，一个data node节点上多个小文件会进行合并，合并文件数由mapred.max.split.size限制的大小决定。
mapred.min.split.size.per.node决定了多个data node上的文件是否需要合并~
mapred.min.split.size.per.rack决定了多个交换机上的文件是否需要合并~


2.输出合并
set hive.merge.mapfiles = true #在Map-only的任务结束时合并小文件
set hive.merge.mapredfiles = true #在Map-Reduce的任务结束时合并小文件
set hive.merge.size.per.task = 256*1000*1000 #合并文件的大小
set hive.merge.smallfiles.avgsize=16000000 #当输出文件的平均大小小于该值时，启动一个独立的map-reduce任务进行文件merge

```

## Hive Join优化

```
1.Hive表优化
1.1 分区
分区是以字段的形式在表结构中存在，通过describe table命令可以查看到字段存在， 但是该字段不存放实际的数据内容，仅仅是分区的表示（伪列）。

1.1.1静态分区
create table if not exists tablename(id int,name string,tel string)
partitioned by(dt string)
row format delimited
fields terminated by '\t'
stored as textfile;

1.1.2动态分区
使用动态分区前，需要配置以下参数：
hive.exec.dynamic.partition：在DML/DDL中是否支持动态分区，配置为true
hive.exec.dynamic.partition.mode：默认strict，在strict模式下，动态分区的使用必须在一个静态分区确认的情况下，其他分区可以是动态，可以考虑配置成nostrict。
```
1.2 分桶
```
使用分桶前，需要配置以下参数：

hive.enforce.bucketing：数据分桶是否被强制执行，默认false，如果开启，则写入table数据时会启动分桶。
hive.enforce.sorting：开启强制排序时，插数据到表中会进行强制排序，默认false；


对于每一个表（table）或者分区， Hive可以进一步组织成桶，也就是说桶是更为细粒度的数据范围划分。Hive也是 针对某一列进行桶的组织。Hive采用对列值哈希，然后除以桶的个数求余的方式决定该条记录存放在哪个桶当中。
```
2. Hive查询优化
2.1 join优化
2.1.1 和数据倾斜有关的优化
```
hive.optimize.skewjoin：是否优化数据倾斜的 Join，对于倾斜的 Join 会开启新的 Map/Reduce Job 处理，默认值为false。
hive.skewjoin.key 倾斜键数目阈值，超过此值则判定为一个倾斜的 Join 查询。默认值为100000
```

2.1.2和mapjoin有关的优化
```
hive.auto.convert.join：是否根据输入小表的大小，自动将 Reduce 端的 Common Join 转化为 Map Join，从而加快大表关联小表的 Join 速度。
hive.mapjoin.smalltable.filesize：输入表文件的mapjoin阈值，如果输入文件的大小小于该值，则试图将普通join转化为mapjoin，默认25MB；

上面的两个参数是自动启用mapjoin，也可以手动启动mapjoin。
```

2.1.3 和where有关的优化
```
由于join操作是在where操作之前执行，所以当你在执行join时，where条件并不能起到减少join数据的作用。
优化前：
select o.cid,c.id from order o
join customer c
on o.cid=c.id where o.dt='2013-12-12';
优化后：
select o.cid,c.id from (select cid from order where dt='2013-12-12') o
join customer c
on o.cid=c.id;
优化后会在map端通过where语句过滤掉一些数据，提高了效率
```

2.2 group by优化
```
hive.groupby.skewindata：group by操作是否允许数据倾斜，默认是false，当设置为true时，执行计划会生成两个map/reduce作业，第一个MR中会将map的结果随机分布到reduce中，达到负载均衡的目的来解决数据倾斜。
hive.groupby.mapaggr.checkinterval：map端做聚合时，group by 的key所允许的数据行数，超过该值则进行分拆，默认是100000；
```

2.3 count distinct优化
```
优化前：
select count(distinct id) from tablename;
在数据量大时，可以使用如下优化：
select count(1) from (selectdistinct id from tablename) tmp;
select count(1) from (select id from tablename group by id) tmp;

优化前查询只会启动一个job来完成，完成数据去重和计数时都只在一个reduce端（即便通过mapred.reduce.tasks设置reduce的数目为多个，但实际执行时仍然只有一个）进行，优化后会启动两个job来完成，同时可以通过mapred.reduce.tasks设定更多的reduce数目，所以适合在数据量很大的情况下使用，因为初始化一个job时花费的时间也会很长。

看一个更复杂的例子：
优化前：

select a,sum(b),count(distinct c),count(distinct d)
from test group by a;

优化后：
select a,sum(b),sum(c),count(sum d)
from (
select a,0 as b,c,null as d from test group by a,c
union all
select a,0 as b,null as c,d from test group by a,d
union all
select a,b,null as c,null as d from test
) tmp1 group by a;

```

3. Hive job优化
```
3.1 并行化执行
每个查询被Hive转化为多个阶段，有些阶段的关联性不大，则可以并行化执行，减少执行时间。
使用并行化执行前，需要配置以下参数：

hive.exec.parallel：hive的执行job是否并行执行，默认不开启false，在很多操作如join时，子查询之间并无关联可独立运行，这种情况下开启并行运算可以大大加速；
hvie.exec.parallel.thread.number：并行运算开启时，允许多少作业同时计算，默认是8；
```

3.2 本地化执行
```
使用本地化执行前，需要配置以下参数：
hive.exec.mode.local.auto：是否由hive决定自动在local模式下运行，默认是false。
配置了上面参数后，该job还必须满足以下条件，才能真正的使用本地模式：
1. job的输入数据大小必须小于参数

hive.exec.mode.local.auto.inputbytes.max（默认128MB)
2. job的map数必须小于参数：
hive.exec.mode.local.auto.tasks.max（默认4），我使用的hive版本为1.2.1，貌似已经取消了该配置

3. job的reduce数必须为0或1。
```


3.3 合并小文件
```
1. 合并输入小文件
set mapred.max.split.size=256000000; #每个Map最大输入大小

set mapred.min.split.size.per.node=100000000; #一个节点上split的至少的大小 

set mapred.min.split.size.per.rack=100000000; #一个交换机下split的至少的大小

set hive.input.format=org.apache.hadoop.hive.ql.io.CombineHiveInputFormat; #执行Map前进行小文件合并

2. 合并输出小文件
hive.merge.mapfiles：在只有map的作业结束时合并小文件，默认开启true；
hive.merge.mapredfiles：在一个map/reduce作业结束后合并小文件，默认不开启false；
hive.merge.size.per.task： 合并后每个文件的大小，默认256000000
```
3.4 JVM重利用

```
Hadoop中有个参数是mapred.job.reuse.jvm.num.tasks(hadoop2 为：mapreduce.job.jvm.numtasks)，默认是1，表示一个JVM上最多可以顺序执行的task数目（属于同一个Job）是1。也就是说一个task启一个JVM。
适当地增大该值对于有较多task的job是分厂有意义的，但是也有个缺点就是：开启JVM重用将会一直占用使用到的task插槽，以便进行重用，直到任务完成后才能释放。如果某个“不平衡“的job中有几个reduce task 执行的时间要比其他reduce task消耗的时间多得多的话，那么保留的插槽就会一直空闲着却无法被其他的job使用，直到所有的task都结束了才会释放。
```
3.5 压缩数据
```
1.中间结果压缩
中间结果压缩就是处理hive查询的多个job之间的数据，对于中间压缩，最好选择一个节省CPU耗时的压缩方式。
hive.exec.compress.intermediate：决定查询的中间 map/reduce job （中间 stage）的输出是否为压缩格式。 
hive.intermediate.compression.codec：中间 map/reduce job 的压缩编解码器的类名（一个压缩编解码器可能包含多种压缩类型），该值可能在程序中被自动设置。

hive.intermediate.compression.type：中间 map/reduce job 的压缩类型，如 "BLOCK""RECORD"。 
我自己使用的是hive1.2.1版本，但是没有找到hive.intermediate.compression.codec和hive.intermediate.compression.type这两个配置项，如果有朋友跟我的不一样，可以跟我说下。

2.最终结果压缩
hive.exec.compress.output：决定查询中最后一个 map/reduce job 的输出是否为压缩格式。 
mapred.output.compression.codec：最后结果的压缩编解码器的类名

mapred.output.compression.type：最后结果的压缩类型

```