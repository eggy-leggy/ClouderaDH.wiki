## 关于CDH和Cloudera Manager
Cloudera Manager 分为两个部分：CDH和CM。
CDH是Cloudera Distribution Hadoop的简称，顾名思义，就是cloudera公司发布的Hadoop版本，封装了Apache Hadoop，提供Hadoop所有的服务，包括HDFS,YARN,MapReduce以及各种相关的components:HBase, Hive, ZooKeeper,Kafka等。

CM是cloudera manager的简称，是CDH的管理平台，主要包括CM server, CM agent。通过CM可以对CDH进行配置，监测，报警，log查看，动态添加删除各种服务等。

## 基本环境信息
三台ecs主机:阿里云
操作系统 : centos7.4 

4C 16G 2M

## 安装步骤
1. 准备环境
   1. 网络配置
   2. 配置ssh免密登陆
   3. 关闭防火墙
   4. 安装jdk7以上
   5. 安装mysql并配置优化（一般装主节点就行了）
   6. 配置时间同步 ntp服务
2. 安装cm（cdh管理软件）
3. 安装cdh

## 安装软件准备（CDH5.16.1）
Cloudera Manager 下载目录 [http://archive.cloudera.com/cm5/cm/5/](http://archive.cloudera.com/cm5/cm/5/)

CDH              下载目录 [http://archive.cloudera.com/cdh5/parcels/5.16.1/](http://archive.cloudera.com/cdh5/parcels/5.16.1/)

manifest.json    下载     [http://archive.cloudera.com/cdh5/parcels/5.16.1/manifest.json](http://archive.cloudera.com/cdh5/parcels/5.16.1/manifest.json)
