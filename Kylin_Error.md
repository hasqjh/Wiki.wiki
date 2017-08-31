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


