慢查询相关sql：
#捕获执行时间超过一定数值的SQL语句
show variables like 'slow_query_log'; 
#当SQL语句执行时间超过此数值时，就会被记录到日志中
show variables like 'long_query_time';
#记录日志的文件名
show variables like 'slow_query_log_file';
#这个参数设置为ON，可以捕获到所有未使用索引的SQL语句，尽管这个SQL语句有可能执行得挺快。
show variables like 'log_queries_not_using_indexes';

主从配置：

1.环境描述
master：10.22.0.181
slave： 10.31.44.93


2.主从复制实现过程

(1)设置master数据库的my.cnf文件；

 [root@master ~]# vi /etc/my.cnf

    [mysqld] 

 server-id=1        #数据库唯一ID，主从的标识号绝对不能重复。

 log-bin=mysql-bin    #开启bin-log，并指定文件目录和文件名前缀

 binlog-do-db=gameserver　  #需要同步gameserver数据库。如果是多个同步库，就以此格式另写几行即可。如果不指明对某个具体库同步，就去掉此行，表示同步所有库（除了ignore忽略的库）。

 binlog-ignore-db=mysql  #不同步mysql系统数据库。如果是多个不同步库，就以此格式另写几行；也可以在一行，中间逗号隔开。

 sync_binlog = 1      ＃确保binlog日志写入后与硬盘同步

 binlog_checksum = none  ＃跳过现有的采用checksum的事件

 binlog_format = mixed   ＃bin-log日志文件格式，设置为MIXED可以防止主键重复。


(2)导出master数据库多余slave数据库中的数据，然后导入到slave数据库中。保证双方在同步环境实现前的数据一致。  

   导出数据库之前先锁定数据库

   mysql> flush tables with read lock;    #数据库只读锁定命令，防止导出数据库的时候有数据写入。unlock tables命令解除锁定
 
导出master数据库中需要同步的库(master数据库的root用户登陆密码：jos@Huawei2018)
host-10-31-9-181:/home/yy # mysqldump -uroot -pRoot@2018  --databases jgssysdb2  >/home/yy/jgssysdb2.sql
 
＃将导出的sql文件上传到slave机器上
[root@master ~]#scp  /opt/gameserver.sql root@10.22.0.252:/opt/  


(3)在master上设置数据同步权限

      mysql> grant replication slave,replication client on *.* to root@'10.22.0.252' identified by "jos@Huawei2018";  #只允许10.22.0.252使用root，且密码为"jos@Huawei2018"连接主库做数据同步(密码为主库的密码，可以在)

  Query OK, 0 rows affected (0.02 sec)                                   

  mysql> flush privileges;

  Query OK, 0 rows affected (0.00 sec)


温馨提示：  
  可以单独设置一个用户用来同步。
  
设 192.168.216.128 为主服务器，那么在主服务器上加一个从服务器可以登录的用户，语句如下：

1
GRANT REPLICATION SLAVE ON *.* TO 'sally'@'192.168.216.129' IDENTIFIED BY 'ilovesally';<br>FLUSH PRIVILEGES
建好后，在192.168.216.129 服务器上执行以下语句

1
mysql -h 192.168.216.128 -usally -pilovesally
然后试一下可不可以连上，如果可以，则正确，如果连不上，看一下什么原因，是否是防火墙的原因，如果是则去配置防火墙的规则。）

 
 
 
 温馨提示：

权限查看方式

mysql> show grants;

mysql> show grants for root@'10.22.0.252';

--------------------------------------------------------------------------------

(4)查看主服务器master状态(注意File与Position项，从服务器需要这两项参数)

mysql> show master status;（需要重启，上面的设置才会生效）

ERROR 2006 (HY000): MySQL server has gone away
No connection. Trying to reconnect...
Connection id:    407
Current database: *** NONE ***

+------------------+----------+-----------------------------+------------------+-------------------------------------------------+
| File             | Position | Binlog_Do_DB                | Binlog_Ignore_DB | Executed_Gtid_Set                               |
+------------------+----------+-----------------------------+------------------+-------------------------------------------------+
| mysql-bin.001955 |      190 | coupon,gameserver,jgssysdb2 | mysql            | e60e132b-6e0d-11e8-977e-fa163eadd83d:1-65249280 |
+------------------+----------+-----------------------------+------------------+-------------------------------------------------+

1 row in set (0.00 sec)





下面是slave数据库上的操作：

 

(1)设置slave数据库的my.cnf配置文件

[root@master ~]# vi /etc/my.cnf

.......

[mysqld]

server-id=2   #设置从服务器id，必须于主服务器不同

log-bin=mysql-bin   #启动MySQ二进制日志系统

replicate-do-db=gameserver  #需要同步的数据库名。如果不指明同步哪些库，就去掉这行，表示所有库的同步（除了ignore忽略的库）。

replicate-ignore-db=mysql  #不同步test数据库

slave-skip-errors = all   #跳过所有的错误，继续执行复制操作

-----------------------------------------------------------------------------------------------

温馨提示：

当只针对某些库的某张表进行同步时，如下，只同步liting库的haha表和test库的heihei表：

replicate-do-db = gameserver

replicate-wild-do-table = gameserver.t_xxx       //当只同步几个或少数表时，可以这样设置。注意这要跟上面的库指定配合使用；

replicate-do-db = gameserver

replicate-wild-do-table = gameserver.t_xxx_%      //如果同步的库的表比较多时，就不能这样一一指定了，就把这个选项配置去掉，直接根据指定的库进行同步。

-----------------------------------------------------------------------------------------------


(2)在slave数据库中导入从master传过来的数据。

mysql> CREATE DATABASE gameserver CHARACTER SET utf8 COLLATE utf8_general_ci;   #先创建一个gameserver空库，否则下面导入数据时会报错说此库不存在。

mysql> use jgssysdb2;

mysql> source /home/yy/jgssysdb2.sql;   ＃导入master中多余的数据。 



 (3）配置主从同步指令

mysql> stop slave;   ＃执行同步前，要先关闭slave

mysql> change master to master_host='10.31.9.181',master_user='root',master_password='Root@2018',master_log_file='mysql-bin.001955',master_log_pos=1045251; //注意不要断开，用户名和密码需要单引号。

mysql> start slave;

mysql> show slave status \G;

.......

*************************** 1. row ***************************

        Slave_IO_State: Waiting for master to send event

         Master_Host: 10.29.0.235

         Master_User: root

         Master_Port: 3306

        Connect_Retry: 60

       Master_Log_File: mysql-bin.000007

     Read_Master_Log_Pos: 120

       Relay_Log_File: mysql-relay-bin.000002

       Relay_Log_Pos: 279

   Relay_Master_Log_File: mysql-bin.000007

     Slave_IO_Running: Yes

     Slave_SQL_Running: Yes

      Replicate_Do_DB: gameserver

    Replicate_Ignore_DB: mysql

     .............

   Seconds_Behind_Master: 0

 

如上，当IO和SQL线程的状态均为Yes，则表示主从已实现同步了！
 


二、如何配置MYSQL的主主复制？

上面说了主从复制的配置方法，现在接着上面的配置继续，然后实现双主复制，让以上的两个服务器互为主从。

1. 在主服务器上配置 /etc/my.cnf 文件，配置如下：

auto_increment_increment=2         #步进值auto_imcrement。一般有n台主MySQL就填n
auto_increment_offset=1            #起始值。一般填第n台主MySQL。此时为第一台主MySQL
binlog-ignore=mysql                #忽略mysql库【我一般都不写】
binlog-ignore=information_schema   #忽略information_schema库【我一般都不写】
配置之后重启MYSQL服务


2.在从服务器上配置 /etc/my.cnf 文件，配置如下

auto_increment_increment=2   #步进值auto_imcrement。一般有n台主MySQL就填n
auto_increment_offset=2   #起始值。一般填第n台主MySQL。此时为第二台主MySQL
binlog-ignore=mysql   #忽略mysql库【我一般都不写】
binlog-ignore=information_schema   #忽略information_schema库【我一般都不写】
配置之后重启MYSQL服务




3. 在从服务器上添加一个主服务器可以访问的用户，命令如下：

grant replication slave,replication client on *.* to root@'10.31.9.181' identified by "Root@2018";
flush privileges；
建好后，在10.31.9.181 服务器上执行以下语句

mysql -h 192.168.216.129 -uroot -pRoot@2018
如果可以连上，则进行下一步，连不上的话，参考上面进行问题排查。

4. 因为要互为主从，所以现在从服务器也是master ，所以也要查看一下状态

mysql> show master status;
+------------------+----------+----------------------------+------------------+--------------------------------------------------------------------------------------------------------------------+
| File             | Position | Binlog_Do_DB               | Binlog_Ignore_DB | Executed_Gtid_Set                                                                                                  |
+------------------+----------+----------------------------+------------------+--------------------------------------------------------------------------------------------------------------------+
| mysql-bin.000007 |      250 | replication_test,jgssysdb2 | mysql            | 4e9c94ed-aa1b-11e9-805c-fa163e3a07e6:1-4,
e60e132b-6e0d-11e8-977e-fa163eadd83d:65251940-66339143:66339145-66391415 |
+------------------+----------+----------------------------+-----------------

查到相应的信息后，在原来的主服务器上执行以下命令（因为现在它现在也是另一台的从服务器）

change master to master_host='10.31.44.93',master_user='root',master_password='Root@2018',master_log_file='mysql-bin.000007',master_log_pos=273; //注意不要断开，用户名和密码需要单引号。

三、如何配置MYSQL的双主多从？

现在已经是双主配置了，但是如果要进行读写分离，那么我们要再增加N台从库，如何做呢？非常简单，按如下操作即可：

1. 新增加一台数据库服务器，10.31.44.187，数据库配置均与前两台相同

2. 确定一下要将哪一台当作自己的主服务器，我们姑且设 10.31.9.181 为主服务器

3. 在第三台服务器中编辑 /etc/my.cnf ，将其 server-id 设为 3（保证与前两个不一样即可），然后重启MYSQL服务

4. 在主服务器中，增加一条用户记录，用于当前服务器对主库对的连接，代码如下：

GRANT REPLICATION SLAVE ON *.* TO 'root@10.31.44.187' IDENTIFIED BY 'jos@Huawei2018';
FLUSH PRIVILEGES;
5. 在 10.31.44.187 服务器上测试是否可以连接到主库

mysql -h 10.31.44.187 -uroot -pjos@Huawei2018
如果可以连上，则可以进行下一步，否则根据上面的提示排查问题。

6. 在 10.31.9.181 服务器上查询 master 当前状态


change master to master_host='10.31.9.181',master_user='root',master_password='jos@Huawei2018',master_log_file='mysql-bin.001960',master_log_pos=2774;



8. 此时我们在 192.168.216.128 上建库、建表、插入、更新、删除数据，在 另外两台上分别进行查看，发现均已经同步。但是如果我们在 192.168.216.129 上做相应的操作，则发现只有 192.168.216.128 上进行了相应的同步，而 192.168.216.130 上的数据并未同步。这是为什么呢？因为我们设置的主库是 192.168.216.128，所以在 192.168.216.129 进行数据操作的时候并未同步，这显然不符合我们的需求，那么，我们要怎么修改呢？非常简单，在互为主从的两台服务器的配置文件中均加入以下语句：
log-slave-updates=on
加上后将两台服务器的MYSQL重启，然后再进行测试，发现数据已经可以同步了。如果要再多加一些从服务器，和以上类似，现在我们做的是双主一从，我们可以再加N台从服务器，配置也是一样的。


mysql之log-slave-updates参数(只针对从库，在从库上配置，从库不记录同步日志到binlog中)

答：从库开启log-bin参数，如果直接往从库写数据，是可以记录log-bin日志的，但是从库通过I0线程读取主库二进制日志文件，然后通过SQL线程写入的数据，是不会记录binlog日志的。也就是说从库从主库上复制的数据，是不写入从库的binlog日志的。所以从库做为其他从库的主库时需要在配置文件中添加log-slave-updates参数。