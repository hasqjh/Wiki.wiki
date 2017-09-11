# Kylin　Error

## 1、Kylin 和 cdh 版本对应问题

```
kylin1.6forcd5.7 --> cdh quickstart 5.12
kylin2.00forcd5.7 --> cdh quickstart 5.12
Kylin目前暂不支持低版本向高版本的cdh集成（典型Error为ClassNotFound）
```


## 2、MaplocalTask问题

修改kylin_hive_conf.xml，关闭自动convert_join（这一变化在kylin1.6中并未出现，在kylin2.0之后才出现）
vim kylin_hive_conf.xml

```
  <property>
        <name>hive.auto.convert.join</name>
        <value>false</value>
        <description>Enables the optimization about converting common join into mapjoin</description>
    </property>
```


## 3、Kylin的 send_mail问题

```
需要在Kylin.properties 中添加 # If true, will send email notification;
mail.enabled=true
mail.host=mail.yoyi.tv
mail.username=monit@yoyi.tv
mail.password=yoyi123467890
mail.sender=monit@yoyi.tv
然后，在cube setting里面设置它的 Notification Email List， Notification Events， Description
```

## 4、Kylin的 storage 删除 
before:
```
$KYLIN_HOME/bin/kylin. sh storage cleanup [--delete true]
```
1.6：
```
显示要被删除的详细信息列表
hbase org.apache.hadoop.util.RunJar ${KYLIN_HOME}/lib/kylin-job-1.6.0.jar org.apache.kylin.storage.hbase.util.StorageCleanupJob --delete false

删除
hbase org.apache.hadoop.util.RunJar ${KYLIN_HOME}/lib/kylin-job-1.6.0.jar org.apache.kylin.storage.hbase.util.StorageCleanupJob --delete true
```
