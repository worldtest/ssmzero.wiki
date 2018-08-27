### 工程添加Tomcat服务后<br />
* 默认的Dynamic Web Module为2.3，使用Tomcat 8.5，需要修改为3.1；<br />
* MySQL在高版本需要指明是否进行SSL连接。解决方案如下：<br />
在mysql连接字符串url中加入ssl=true或者false即可，如下所示。<br />
url=jdbc:mysql://127.0.0.1:3306/framework?characterEncoding=utf8&useSSL=true<br />
* 驱动器版本也要相应高版本；<br />
        `<!-- MySQL相关包 -->`<br />
        `<dependency>`<br />
            `<groupId>mysql</groupId>`<br />
            `<artifactId>mysql-connector-java</artifactId>`<br />
            `<!-- <version>5.1.26</version> -->`<br />
            `<version>8.0.12</version>`<br />
        `</dependency>`<br />
        `<!-- 数据库连接池 -->`<br />
        `<dependency>`<br />
            `<groupId>com.alibaba</groupId>`<br />
            `<artifactId>druid</artifactId>`<br />
            `<version>1.1.10</version>`<br />
        `</dependency>`<br />
工程打包时.xml文件没有<br />
        `<resources>`<br />
        `<resource>`<br />
        `<directory>src/main/java</directory>`<br />
        `<includes>`<br />
        `<include>**/*.properties</include>`<br />
        `<include>**/*.xml</include>`<br />
        `</includes>`<br />
        `<filtering>false</filtering>`<br />
        `</resource>`<br />
        `<resource>`<br />
        `<directory>src/main/resources</directory>`<br />
        `<includes>`<br />
        `<include>**/*.properties</include>`<br />
        `<include>**/*.xml</include>`<br />
        `</includes>`<br />
        `<filtering>false</filtering>`<br />
        `</resource>`<br />
        `</resources>`<br />



