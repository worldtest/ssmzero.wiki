http://www.cnblogs.com/annofyf/p/9519552.html<br />
dirverClassName：<br />
MySQL6.0之后Driver名改为“com.mysql.cj.jdbc.Driver”，之前是“com.mysql.jdbc.Driver”。
<br />需要注意的是这里要在CLASSPATH中指定“mysql-connector-java-8.0.12.jar”文件的位置，否则会报错，提示driverClassName属性不能识别：<br />
　　a.mysql-connector-java-8.0.12.jar复制到D:\env\apache-tomcat-8.5.32\lib下<br />
　　b.在环境变量中设定CATALINA_HOME为tomcat路径“D:\env\apache-tomcat-8.5.32”；<br />
　　c.CLASSPATH中添加%CATALINA_HOME%\lib;<br />
※若修改环境变量还不能连接数据库，则将驱动包（mysql-connector-java-6.0.2-bin.jar）放到jdk下的jre\lib\ext文件夹下（D:\programfiles\Java\jdk1.8.0_91\jre\lib\ext）试试。<br />
* 找不到 javax.servlet.http.HttpServlet<br />
从tomcat 的 lib 目录下copy, servlet-api.jar 到 JDK 目录下面的:/jre/lib/ext , 例如  jdk1.6.0_12 , 则路径为:  jdk1.6.0_12/jre/lib/ext<br />
url:<br />
指定数据库连接ip和数据库名称<br />
jdbc:mysql://127.0.0.1:3306/databaseName<br />
对于MySQL5.*及之前版本只需写到此处就行，MySQL6.0及之后版本需要 指定服务器时区属性，设定useSSL属性等，各属性之间用&连接，<br />
在xml/html文件中&用&amp;转义表示，应该写成：<br />
jdbc:mysql://127.0.0.1:3306/databaseName?serverTimeZone=GMT%2B8&amp;useSSL=false<br />