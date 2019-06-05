# maven 项目构建
## 生成 parent 项目(parent)
```
mvn archetype:generate -DgroupId=com.cdh -DartifactId=cdh-parent -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false
```
* 在生成的文件夹中，将src文件夹删除
* 然后修改pom.xml文件，将\<packaging>jar\</packaging>修改为\<packaging>pom\</packaging>，pom表示它是一个被继承的模块

## 创建 sub-simple模块
```
cd cdh-parent
mvn archetype:generate -DgroupId=com.cdh -DartifactId=cdh-sub-simple -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false
```
* 在cdh-parent目录中的pom.xml文件自动添加了如下内容
```
  <modules>
    <module>cdh-sub-simple</module>
  </modules>
```
* 修改cdh-sub-simple目录中的pom.xml文件，把\<groupId>com.cdh\</groupId>和\<version>1.0-SNAPSHOT\</version>去掉，加上\<packaging>jar\</packaging>，因为groupId和version会继承cdh-parent中的groupId和version，packaging设置打包方式为jar


## 编译测试
```
cd cdh-sub-simple
mvn package
java -cp cdh-sub-simple-1.0-SNAPSHOT.jar com.cdh.App
```