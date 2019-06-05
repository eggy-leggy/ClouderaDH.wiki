# maven 多模块项目构建
## 生成 parent 项目(parent)
```
mvn archetype:generate -DgroupId=com.cdh -DartifactId=cdh-parent -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false
```
* 在生成的文件夹中，将src文件夹删除
* 然后修改pom.xml文件，将\<packaging>jar\</packaging>修改为\<packaging>pom\</packaging>，pom表示它是一个被继承的模块

## 创建 sub-simple模块（可选择使用IDEA创建）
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


## 编译测试（暂时支持java）
```
cd cdh-sub-simple
mvn package
java -cp cdh-sub-simple-1.0-SNAPSHOT.jar com.cdh.App
```

# Scala配置
## IDEA 安装Scala插件
* 参考 [Spark2.2,IDEA,Maven开发环境搭建附测试](https://www.cnblogs.com/purstar/p/8043631.html)  【一、在IDEA上安装Scala插件】
## 修改pom.xml文件 (重要)
* 增加以下scala依赖,scala.version 根据服务器spark使用scala版本，否则在spark环境运行不可
```
        <!-- 以下是scala依赖 -->
        <dependency>
            <groupId>org.scala-lang</groupId>
            <artifactId>scala-library</artifactId>
            <version>${scala.version}</version>
            <scope>compile</scope>
        </dependency>
        <dependency>
            <groupId>org.scala-lang</groupId>
            <artifactId>scala-compiler</artifactId>
            <version>${scala.version}</version>
        </dependency>
        <dependency>
            <groupId>org.scala-lang</groupId>
            <artifactId>scala-reflect</artifactId>
            <version>${scala.version}</version>
        </dependency>
```
```
  <!-- 以下是构建插件 -->
<build>
        <plugins>
            <!-- 这是个编译java代码的 -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.0</version>
                <configuration>
                    <source>8</source>
                    <target>8</target>
                    <encoding>UTF-8</encoding>
                </configuration>
                <executions>
                    <execution>
                        <phase>compile</phase>
                        <goals>
                            <goal>compile</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
            <!-- 这是个编译scala代码的 -->
            <plugin>
                <groupId>net.alchim31.maven</groupId>
                <artifactId>scala-maven-plugin</artifactId>
                <version>3.2.1</version>
                <executions>
                    <execution>
                        <id>scala-compile-first</id>
                        <phase>process-resources</phase>
                        <goals>
                            <goal>add-source</goal>
                            <goal>compile</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-assembly-plugin</artifactId>
                <version>2.5.5</version>
                <configuration>
                    <archive>
                        <manifest>
                            <mainClass>com.cdh.ja.App</mainClass> <!-- 此处是jar包运行main函数 -->
                        </manifest>
                    </archive>
                    <descriptorRefs>
                        <descriptorRef>jar-with-dependencies</descriptorRef>
                    </descriptorRefs>
                </configuration>
                <executions>
                    <execution>
                        <id>make-assembly</id>
                        <phase>package</phase>
                        <goals>
                            <goal>single</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
```

* 创建java & scala 示例程序

参考示例代码 [scala-java-demo](https://github.com/eggy-leggy/ClouderaDH/tree/master/scala-java-demo)


## 完成

