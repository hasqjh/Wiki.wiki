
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


## Kylin Basic

 