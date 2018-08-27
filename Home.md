Welcome to the ssmzero wiki!
### MySQL的下载与安装
* 下载MySQL：https://dev.mysql.com/downloads/ （官网）<br />
选择 MySQL on Windows (Installer & Tools)<br />
* 下载后安装(下载后的msi文件应该是270+M)<br />
参照：https://www.cnblogs.com/xch-yang/p/7661069.html
* MySQL环境变量的配置<br />
创建 MYSQL_HOME 环境变量<br />
     （1）变量名：MYSQL_HOME<br />
     （2）变量值：C:\Program Files\MySQL\MySQL Server 5.6（MySQL的安装目录）<br />
配置 path 环境变量<br />
     （1）变量名：path<br />
     （2）变量值：%MYSQL_HOME%\bin 或  C:\Program Files\MySQL\MySQL Server 5.6\bin （MySQL的安装目录里的bin目录）<br />