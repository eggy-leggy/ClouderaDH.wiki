## 程序示例参考 [spark2-demo](https://github.com/eggy-leggy/ClouderaDH/tree/master/spark2-demo)
## pom.xml 依赖说明
```
        <!-- 版本号一定要与 CDH中spark一致，注意scala版本要统一，否则submit程序后运行报错 -->
        <dependency>
            <groupId>org.apache.spark</groupId>
            <artifactId>spark-core_2.11</artifactId>
            <version>2.3.3</version>
        </dependency>
        <dependency>
            <groupId>org.apache.spark</groupId>
            <artifactId>spark-sql_2.11</artifactId>
            <version>2.3.3</version>
        </dependency>
```
## JavaWordCount 示例运行
* 运行方式
1. 需将程序上传至服务器，通过以下命令执行
2. 参数【hdfs:///user/developuser/ftest/file/wordCountFile.txt】为hdfs系统位置，需通过 hadoop fs -put \<lcoalFile> \<hdfsPath>
```
# 单机模式
spark2-submit --class com.cdh.app.JavaWordCount \
    --master yarn \
    --deploy-mode client \
    --executor-memory 1G \
    --num-executors 1 \
   spark2-demo-1.0-SNAPSHOT-jar-with-dependencies.jar hdfs:///user/developuser/ftest/file/wordCountFile.txt

# 集群模式
spark2-submit --class com.cdh.app.JavaWordCount \
    --master yarn \
    --deploy-mode cluster\
    --executor-memory 1G \
    --num-executors 1 \
   spark2-demo-1.0-SNAPSHOT-jar-with-dependencies.jar hdfs:///user/developuser/ftest/file/wordCountFile.txt
```
针对【hdfs:///user/developuser/ftest/file/wordCountFile.txt】说明，
spark程序可读取本地（file://）和分布式系统（hdfs://）的文件

如果读取file://需要各个集群服务器的同一位置都有该文件，否则会找不到文件，而读取hdfs://文件只要通过hadoop fs -put上传一次即可


* 查看运行状态
**通过cmf平台的【yarn】查看**


## 常见错误
* 错误一
```
Caused by: java.lang.NoSuchMethodError: org.apache.spark.internal.Logging.$init$(Lorg/apache/spark/internal/Logging;)V
        at org.apache.spark.sql.execution.streaming.sources.TextSocketSourceProvider.<init>(socket.scala:230)
        at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
        at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
        at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
        at java.lang.reflect.Constructor.newInstance(Constructor.java:422)
        at java.lang.Class.newInstance(Class.java:442)
        at java.util.ServiceLoader$LazyIterator.nextService(ServiceLoader.java:380)
        ... 26 more
```
原因：报错是因为本地pom文件spark包版本与服务器不匹配,服务器版本可通过 spark2-shell 命令查看
```
        <!-- https://mvnrepository.com/artifact/org.apache.spark/spark-core -->
        <dependency>
            <groupId>org.apache.spark</groupId>
            <artifactId>spark-core_2.11</artifactId>
            <version>2.3.3</version>
        </dependency>
        <!-- https://mvnrepository.com/artifact/org.apache.spark/spark-sql -->
        <dependency>
            <groupId>org.apache.spark</groupId>
            <artifactId>spark-sql_2.11</artifactId>
            <version>2.3.3</version>
        </dependency>
```