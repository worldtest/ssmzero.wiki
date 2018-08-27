### eclipse + maven搭建SSM框架 <br />
https://www.cnblogs.com/liangguangqiong/p/7965778.html <br />
**注意：**
* JDK版本号；
* Spring版本号；
* Tomcat版本号；
* MySQL版本号；
* MySQL驱动版本号；
默认的Dynamic Web Module为2.3，使用Tomcat 8.5，需要修改为3.1
修改方法： <br />
① maven工程所在目录下org.eclipse.wst.common.project.facet.core.xml <br />
`<installed facet="jst.web" version="2.3"/>` <br />
改为 <br />
`<installed facet="jst.web" version="3.1"/>` <br />
② maven工程下的web.xml文件修改为 <br />
`<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee http://xmlns.jcp.org/xml/ns/javaee/web-app_3_1.xsd"
       version="3.1" metadata-complete="true">
</web-app>` <br />
③ pom.xml文件中修改build节点，添加如下内容 <br />
`<plugins>
       <plugin>
              <groupId>org.apache.maven.plugins</groupId>
              <artifactId>maven-compiler-plugin</artifactId>
              <configuration>
                     <source>1.8</source>
                     <target>1.8</target>
              </configuration>
       </plugin>
</plugins>` <br />
④ 修改后，在项目上右键，找到Maven属性下的Update Project，点击之 <br />


