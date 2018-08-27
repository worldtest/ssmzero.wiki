http://www.cnblogs.com/annofyf/p/9519552.html
dirverClassName：
MySQL6.0之后Driver名改为“com.mysql.cj.jdbc.Driver”，之前是“com.mysql.jdbc.Driver”。需要注意的是这里要在CLASSPATH中指定“mysql-connector-java-8.0.12.jar”文件的位置，否则会报错，提示driverClassName属性不能识别：
　　a.mysql-connector-java-8.0.12.jar复制到D:\env\apache-tomcat-8.5.32\lib下
　　b.在环境变量中设定CATALINA_HOME为tomcat路径“D:\env\apache-tomcat-8.5.32”；
　　c.CLASSPATH中添加%CATALINA_HOME%\lib;
url:
指定数据库连接ip和数据库名称
jdbc:mysql://127.0.0.1:3306/databaseName
对于MySQL5.*及之前版本只需写到此处就行，MySQL6.0及之后版本需要 指定服务器时区属性，设定useSSL属性等，个属性之间用&连接，在xml/html文件中&用&amp;转义表示，应该写成：
jdbc:mysql://127.0.0.1:3306/databaseName?serverTimeZone=GMT%2B8&amp;useSSL=false