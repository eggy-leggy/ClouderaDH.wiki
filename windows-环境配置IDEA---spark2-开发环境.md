# # 环境准备
### 1. 下载apache-hadoop：https://hadoop.apache.org/releases.html
* 版本根据需求下载
### 2. 配置HADOOP_HOME环境变量
* 例如：  HADOOP_HOME     C:\Applications\hadoop-2.7.7
### 3. 检查JAVA_HOME变量，JAVA_HOME路径中不可有空格，否则hadoop命令不可执行
* 如果有路径中含有“C:\Program Files”，可用“C:\PROGRA~1”代替
### 4. 在命令行执行 hadoop checknative -a，检查本地工具包
* 如果出现“Unable to load native-hadoop library for your platform...”错误，至GitHub“https://github.com/4ttty/winutils”中下载响应windows已编译的工具包
* 将hadoop.dll和winutils.exe拷贝至%HADOOP_HOME%\bin中，lib拷贝至%HADOOP_HOME%\lib\native中
* hadoop不可执行的原因是，hadoop自带工具包为linux中编译，windows不兼容

***
# Spark程序开发
### 1. 待整理