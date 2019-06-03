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

将 CDH 安装包及sha文件copy至 主节点 /opt/cloudera/parcel-repo/ 目录下
* 注意： CDH-5.16.1-1.cdh5.16.1.p0.3-el7.parcel.sha1 需要改成 CDH-5.16.1-1.cdh5.16.1.p0.3-el7.parcel.sha

### 配置环境
* 修改主机名称(node01,node02,node03)
```
vi /etc/hostname
```
* 修改hosts文件IP映射
```
vi /etc/hosts
```
```
172.26.30.232 node01
172.26.30.233 node02
172.26.30.234 node03
```
* 服务器间root用户免密登录
```
此处省略
```
* 关闭防火墙和SELinux
```
-- 关闭防火墙及SELINUX（master、slave1、slave2均需修改）
-- 关闭防火墙
# systemctl stop firewalld.service
# systemctl disable firewalld.service

-- 关闭SELINUX
# vim /etc/selinux/config
-- 注释掉
#SELINUX=enforcing
#SELINUXTYPE=targeted
-- 添加
SELINUX=disabled

-- 重启生效
reboot
```
* 切换yum源(可切换国内yum源或者本地yum源)
```
需要时补充
```

## 设置时间同步 ，安装NTP服务（重点）
所有节点安装 NTP
```
yum install ntp
```
设置同步
```
ntpdate -d 182.92.12.11
```

## 安装jdk1.8