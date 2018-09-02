Oracle下载:https://developer.oracle.com/databases <br />
找到Open source and Oracle Database downloads for developers. <br />
安装前如果是win10系统，要确认安装文件中cvu_prereq.xml文件里存在win10,否则手动添加；<br />
安装前的安装信息最好保存；<br />
参考：https://www.cnblogs.com/JourneyOfFlower/p/9077919.html <br />
自带sql developer: <br />
D:\WINDOWS.X64_180000_db_home\sqldeveloper\sqldeveloper\bin <br />
用户名：system <br />
SID:orcl <br />
inthedark	system@//localhost:1521/orcl <br />
安装后可以在cmd中用指令登录查看:<br />
sqlplus<br />
connect /as sysdba<br />
输入之前写的口令<br />
或者<br />
sqlplus / as sysdba<br />
<br />
select name from v$database; /*查看数据库名*/<br />
select instance_name from v$instance; /*查看sid*/<br />
select * from dba_users; /*查看数据库里面所有用户,前提是有dba权限的帐号,如sys,system*/<br />
select * from all_users; /*查看能管理的所有用户*/<br />
select * from user_users; /*查看当前用户信息*/<br />
alter user sys identified by123;<br />
 <br />
要测试数据安装是否成功，可按顺序执行以下两个步骤： <br />
测试步骤1：请执行操作系统级的命令：tnsping orcl <br />
----------------------------------------------------- <br />
PS C:\WINDOWS\system32> tnsping orcl <br />
 <br />
TNS Ping Utility for 64-bit Windows: Version 18.0.0.0.0 - Production on 01-9月 -2018 22:54:32 <br />
 <br />
Copyright (c) 1997, 2018, Oracle.  All rights reserved. <br />
 <br />
已使用的参数文件: <br />
D:\WINDOWS.X64_180000_db_home\network\admin\sqlnet.ora <br />
 <br />

已使用 TNSNAMES 适配器来解析别名 <br />
尝试连接 (DESCRIPTION = (ADDRESS = (PROTOCOL = TCP)(HOST = localhost)(PORT = 1521)) (CONNECT_DATA = (SERVER = DEDICATED) (SERVICE_NAME = orcl)))
OK (20 毫秒) <br />
PS C:\WINDOWS\system32> <br />
---------------------------------------------------------------------- <br />
其中，结果OK 至关重要。上述结果如果正确，表明侦听器配置无误。 <br />
如果没有看到此结果，不要继续进行下一步。请检查： <br />
              使用 Oracle Net Configuration Assistant检查网络配置（netca命令） <br />
              使用 Database Configuration Assistant检查数据库配置（dbca命令） <br />
测试步骤 2：请执行操作系统级的命令：sqlplus system/My_World2018@orcl <br />
上述命令假定 SYSTEM用户对应的口令是 My_World2018，假定全局数据库名是 orcl。 <br />
以下是命令执行后的示例（请手工输入红色部分文字）： <br />
----------------------------------------------- <br />
PS C:\WINDOWS\system32> sqlplus system/My_World2018@orcl <br />
 <br />
SQL*Plus: Release 18.0.0.0.0 - Production on 星期六 9月 1 22:58:32 2018 <br />
Version 18.3.0.0.0 <br />
 <br />
Copyright (c) 1982, 2018, Oracle.  All rights reserved. <br />
 <br />
上次成功登录时间: 星期六 9月  01 2018 22:23:38 +08:00 <br />
 <br />
连接到: <br />
Oracle Database 18c Standard Edition 2 Release 18.0.0.0.0 - Production <br />
Version 18.3.0.0.0 <br />
 <br />
SQL> <br />
--------------------------------------------------------- <br />
上述结果如果正确，表明数据库例程安装和启动正常。 <br />
创建数据库：http://www.cnblogs.com/jxldjsn/p/8202545.html <br />
选择高级(pdb) <br />
创建表空间，用户名和权限：https://www.cnblogs.com/zhaojiedi1992/p/zhaojiedi_oracle_createuser.html <br />
sqlplus / as sysdba<br />
启用oracle OMF功能要指定数据文件位置： <br />
show parameter db_create_file_d; <br />
 alter system set db_create_file_dest='D:\oracle\product\10.2.0\oradata\FJFZHB'; <br />
show parameter db_create_file_d <br />
※CDB类型数据库用户名前要加C## <br />
创建用户而不用加c##：https://www.cnblogs.com/fzj16888/p/5538137.html<br />
select con_id, dbid, guid, name , open_mode from v$pdbs;
打开PDBORCL <br />
alter pluggable database PDB open; <br />
关闭PDB为： <br />
alter pluggable database PDB close;  <br />
 <br />
create tablespace D01; <br />
create user C##D01 identified by D01;<br />
grant dba to C##D01;<br />
<br />
重新定义默认表空间的：<br />
alter user username default tablespace userspace;<br />
create user username identified by userpassword default tablespace userspace; <br />

--删除db库(DCA工具)<br />
输入sqlplus,然后提示输入用户名,直接输入user/password@database就可以了，然后出来sql>，就可以输入各种语句了<br />

