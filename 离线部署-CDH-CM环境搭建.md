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

```
将 CDH 安装包及sha文件、manifest.json一同copy至 主节点 
/opt/cloudera/parcel-repo/ 目录下

#### 注意： CDH-5.16.1-1.cdh5.16.1.p0.3-el7.parcel.sha1 需要改成 CDH-5.16.1-1.cdh5.16.1.p0.3-el7.parcel.sha
```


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
* 所有节点安装 NTP
```
yum install ntp
```
设置同步

```
ntpdate -d 182.92.12.11
```

## 安装jdk1.8
卸载其他版本jdk
```
yum update
yum install java-1.8.0-openjdk -y
```

## 安装配置mysql，并简单优化(mysql 5.7)
* Oracle安装文档 [https://dev.mysql.com/doc/mysql-yum-repo-quick-guide/en/](https://dev.mysql.com/doc/mysql-yum-repo-quick-guide/en/)
```
# 下载yum源
wget https://repo.mysql.com//mysql80-community-release-el7-3.noarch.rpm
# 安装yum源
rpm -Uvh mysql80-community-release-el7-3.noarch.rpm
# 查询yum源安装MySQL包
yum repolist all | grep mysql
#  如果没有yum-config-manager 使用下面命令安装工具
# yum -y install yum-utils
# 禁用MySQL8
yum-config-manager --disable mysql80-community
# 启用MySQL5.7安装版本
yum-config-manager --enable mysql57-community
# 查看是否只有MySQL5.7
yum repolist enabled | grep mysql
# 安装MySQL服务

yum install mysql-community-server
```
* 修改/etc/my.cnf文件
#配置密码校验规则简单
```
validate_password_length=1
validate_password_mixed_case_count=0
validate_password_number_count=0
validate_password_policy=LOW
validate_password_special_char_count=0
```
* 如果是官方版MySQL 密码在/var/log/mysqld.log中查看
```
# mysql登录后使用以下命令修改密码
ALTER USER USER() IDENTIFIED BY '123456';
```
## cloudera manager Server & Agent 安装
* 在所有节点，创建/opt/cloudera-manager
```
mkdir -p /opt/cloudera-manager
```
* 在node01上 将 cloudera-manager-centos7-cm5.16.1_x86_64.tar.gz copy至 node02和node03
```
for a in 02 03; do scp /opt/cloudera-manager-*.tar.gz root@node$a:/opt/ ; done

## 解压CM
cd /opt
tar xvzf cloudera-manager*.tar.gz -C /opt/cloudera-manager
```

* 创建用户 cloudera-scm（所有节点）
cloudera-scm 用户说明，摘自官网：

Cloudera Manager Server and managed services are configured to use the user account cloudera-scm by default, creating a user with this name is the simplest approach. This created user, is used automatically after installation is complete.

Cloudera管理器服务器和托管服务被配置为在默认情况下使用用户帐户Cloudera-scm，创建具有这个名称的用户是最简单的方法。创建用户，在安装完成后自动使用。

执行：在所有节点创建cloudera-scm用户
```
useradd --system --home=/opt/cloudera-manager/cm-5.16.1/run/cloudera-scm-server/ --no-create-home --shell=/bin/false --comment "Cloudera SCM User" cloudera-scm
```
### 配置 CM Agent(node01,node02,node03)
* 配置从节点主机[server_host=node01]
```
vi /opt/cloudera-manager/cm-5.16.1/etc/cloudera-scm-agent/config.ini
```

### 配置 CM Server 的数据库(node01)
* 在主节点 node1 初始化CM5的数据库：下载 mysql 驱动包
```
wget https://cdn.mysql.com//Downloads/Connector-J/mysql-connector-java-5.1.47.tar.gz
tar xzvf mysql-connector-java-5.1.47.tar.gz
cd mysql-connector-java-5.1.47
cp -p mysql-connector-java-5.1.47.jar /opt/cloudera-manager/cm-5.16.1/share/cmf/lib/
# cd /opt/cloudera-manager/cm-5.16.1/share/cmf/lib/
```
* 配置mysql服务
```
mysql -uroot -p123456 -e "grant all privileges on *.*  to  'root'@'%'  identified by '123456'  with grant option;flush privileges;" 
cd /opt/cloudera-manager/cm-5.16.1/share/cmf/schema/
./scm_prepare_database.sh mysql cm -h node01 -uroot -p123456 --scm-host node01 scm scm scm

# 如果有以下输出 正常
#[2019-06-03 21:59:42,518] INFO     0[main] - com.cloudera.enterprise.dbutil.DbCommandExecutor.testDbConnection(DbCommandExecutor.java) - Successfully connected to database.
#All done, your SCM database is configured correctly!
```
```
scm_prepare_database.sh mysql cm -h <hostName> -u<username>  -p<password> --scm-host <hostName>  scm scm scm

对应于：数据库类型  数据库 服务器 用户名 密码  –scm-host  Cloudera_Manager_Server 所在节点……
```

## 创建 Parcel 目录
* Manager 节点创建目录/opt/cloudera/parcel-repo
* Agent 节点创建目录/opt/cloudera/parcels

## 启动 CM Manager&Agent 服务
* Server 在 node01 (master) 执行：
```
# ptree命令不存在
yum install psmisc -y
# 启动服务
/opt/cloudera-manager/cm-5.16.1/etc/init.d/cloudera-scm-server start
```

* 在 Agents node02\03 (agent) 执行：
```
/opt/cloudera-manager/cm-5.16.1/etc/init.d/cloudera-scm-agent start
```

* 访问 http://Master:7180 若可以访问（用户名、密码：admin），则安装成功。

* Manager 启动成功需要等待一段时间，过程中会在数据库中创建对应的表需要耗费一些时间。


```
## 安装CDH时 创建数据库
CREATE DATABASE amon CHARACTER SET 'utf8' COLLATE 'utf8_general_ci';
CREATE DATABASE hive CHARACTER SET 'utf8' COLLATE 'utf8_general_ci';
CREATE DATABASE hue CHARACTER SET 'utf8' COLLATE 'utf8_general_ci';
CREATE DATABASE oozie CHARACTER SET 'utf8' COLLATE 'utf8_general_ci';
```
## 安装CDH 测试hive等链接不通时，在下面路径增加jar
```
# 注意jar包改名
/usr/share/java/mysql-connector-java.jar
``` 

[参考文章一](https://yq.aliyun.com/articles/659448?spm=a2c4e.11153940.blogcont341408.31.2ae662faQQiRIN)

[参考文章二](https://yq.aliyun.com/articles/341408)