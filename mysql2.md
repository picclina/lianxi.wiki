set global long_query_time=3;
show variables like 'long_query_time';
service mysql restart
service mysql stop
用root启动


log-bin [= filename]  把对数据进行修改的所SQL命令(也就是INSERT、UPDATE和DELETE命令)以二进制格式记入日志(二进制变更日志，binary update log)。这种日志的文件名是filename.n或默认的hostname.n，其中n是一个6位数字的整数(日志文件按顺序编号)。

show variables like 'log%';

1.mysql> set time_zone='+8:00';

mysql> flush privileges;   # 立即生效


binlog-do-db = coupon_online
此参数表示只记录指定数据库的二进制日志

sync_binlog
这个参数直接影响mysql的性能和完整性

对于高并发事务的系统来说，"sync_binlog"设置为0和
设置为1的系统写入性能差距可能高达5倍甚至更多。

如果没设置它为1，那么崩溃后可能导致二进制日志没有同步事务数据，这可以轻而易举的导致复制中断，并且使得及时恢复变得不可能，无论如何，可以
把这个值设置为1来获得安全的保障，这样就会要求mysql同步把二进制日志和事务日志这两个文件刷新到两个不同的位置，这可能需要磁盘寻道，相对来说
是个很慢的操作。

而是100或者是0。这样牺牲一定的一致性，可以获得更高的并发和性能。

## **mysqlbinlog --no-defaults /DBperf/mysql/mysql-bin.000528 |more**

远程登录mysql：
mysql -h 10.31.9.181 -uroot -pRoot@2018



mysqlbinlog --no-defaults /DBperf/mysql/mysql-bin.000528 |more




1.flush tables with read lock;
关闭所打开的表，同时对于所有数据库中的表都加一个读锁，直到显示地执行unlock tables，该操作常常用于数据备份的时候。也就是将所的脏页都要刷新到磁盘，然后对所的表加上了读锁，于是这时候直接拷贝数据文件也就是安全的



select TABLE_NAME, TABLE_ROWS from information_schema.`TABLES` where TABLE_NAME = 't_user_coupon';


Mysql配置文件/etc/my.cnf中innodb_file_per_table默认开启（5.6+版本），数据库会自动在对应的以实例名命名的目录下创建一个表结构定义文件（.frm）和表数据文件（.ibd），而不会像以前版本一样默认将数据直接存储在系统表空间ibdata1文件内（包含：索引、数据字典、undo日志、插入缓存、双写缓存、回滚段）




mysql锁等待Lock wait timeout exceeded; try restarting transaction

# 查询全局等待事务锁超时时间
SHOW GLOBAL VARIABLES LIKE 'innodb_lock_wait_timeout';
 
 2. 增加锁等待时间，即增大下面配置项参数值，单位为秒（s）

SET GLOBAL innodb_lock_wait_timeout=100;

 
# 查询当前会话等待事务锁超时时间
SHOW VARIABLES LIKE 'innodb_lock_wait_timeout';

备份：

mysqldump -hlocalhost -u用户名 -p密码  --set-gtid-purged=OFF --databases jusdb --tables t_user_playerid_0 t_user_playerid_1 t_user_playerid_2 t_user_playerid_3 t_user_playerid_4 t_user_playerid_5 t_user_playerid_6 t_user_playerid_7 t_user_playerid_8 t_user_playerid_9 t_user_playerid_10 t_user_playerid_11 t_user_playerid_12 t_user_playerid_13 t_user_playerid_14 t_user_playerid_15 t_user_playerid_16 t_user_playerid_17 t_user_playerid_18 t_user_playerid_19 --skip-add-locks --skip-comments --no-create-info --insert-ignore --complete-insert --where="FLOOR(userId/1000000000000)mod 10000 = 90" > t_user_playerid_tr.sql

mysqldump -hlocalhost -ugameserver -pjxs@Huawei2018  --set-gtid-purged=OFF --databases gameserver --tables t_user_playerid_0 t_user_playerid_1 t_user_playerid_2 t_user_playerid_3 t_user_playerid_4 t_user_playerid_5 t_user_playerid_6 t_user_playerid_7 t_user_playerid_8 t_user_playerid_9 t_user_playerid_10 t_user_playerid_11 t_user_playerid_12 t_user_playerid_13 t_user_playerid_14 t_user_playerid_15 t_user_playerid_16 t_user_playerid_17 t_user_playerid_18 t_user_playerid_19 --skip-add-locks --skip-comments --no-create-info --insert-ignore --complete-insert --where="FLOOR(userId/1000000000000)mod 10000 = 90" > /opt/huawei/db/mysql/temp/t_user_playerid_tr.sql;


mysqldump -uroot -pRoot@2018  --databases jgssysdb2  >/home/yy/jgssysdb2.sql

单个表备份，
1.用mysqldump
mysqldump -hlocalhost -uroot -pjos@Huawei2018  --set-gtid-purged=OFF --databases coupon_online --tables t_user_coupon >/home/yy/t_user_coupon.sql

scp root@10.22.0.137:/home/yy/t_user_coupon.sql /home/yy/

导入：
use coupon_online
source >/home/yy/t_user_coupon.sql

2.需要进入mysql
select * from t_user_playerid_0 t where floor(t.userId/1000000000000)mod 10000=90 or floor(t.userId/1000000000000)mod 10000=972 INTO OUTFILE '/opt/huawei/db/mysql/temp/playerid_0';

单个表全部备份：（数据已逗号分隔）
select * from jgssysdb2.sds_t_games_user_achievement_revealed into outfile '/opt/huawei/mysql-files/sds_t_games_user_achievement_revealed.txt' fields terminated by ',';

（3）恢复，导入数据库数据：
将导出的本地文件导入到指定数据库
1、系统命令行
格式：mysql -h链接ip -P(大写)端口 -u用户名 -p密码 数据库名 < d:XX.sql(路劲) 
mysql -uusername -ppassword db1 <tb1tb2.sql
2、或mysql命令行
mysql>
user db1;
source tb1_tb2.sql;
3、恢复整个数据库的方法：
mysql -u  b_user -h 101.3.20.33 -p'H_password' -P3306   < all_database.sql

导出文件报：The MySQL server is running with the --secure-file-priv option so it cannot execute this statement


修改MySQL安装路径（/etc/mysql/）下的my.cnf，在末尾添加“secure-file-priv=路径名”这一行，重启mysql

将要通过load data infile的文件放在上面所定义的路径下进行操作即可, --- (我这里没修改成功)

设置允许远程连接：
mysql> UPDATE user SET Password=PASSWORD('5uun2n!@') where USER='root';
mysql> FLUSH PRIVILEGES;



select MOD(15163758,20) ;

1、备份命令
格式：mysqldump -h主机名 -P端口 -u用户名 -p密码 --database 数据库名 > 文件名.sql
例如： mysqldump -h 192.168.1.100 -p 3306 -uroot -ppassword --database cmdb > /data/backup/cmdb.sql
2、备份压缩
导出的数据可能比较大，不好备份到远程，这时候就需要进行压缩
格式：mysqldump -h主机名 -P端口 -u用户名 -p密码 --database 数据库名 | gzip > 文件名.sql.gz
例如： mysqldump -h192.168.1.100 -p 3306 -uroot -ppassword --database cmdb | gzip > /data/backup/cmdb.sql.gz
3、备份同个库多个表
格式：mysqldump -h主机名 -P端口 -u用户名 -p密码 --database 数据库名 表1 表2 .... > 文件名.sql
例如 mysqldump -h192.168.1.100 -p3306 -uroot -ppassword cmdb t1 t2 > /data/backup/cmdb_t1_t2.sql
4、同时备份多个库
格式：mysqldump -h主机名 -P端口 -u用户名 -p密码 --databases 数据库名1 数据库名2 数据库名3 > 文件名.sql
例如：mysqldump -h192.168.1.100 -uroot -ppassword --databases cmdb bbs blog > /data/backup/mutil_db.sql
5、备份实例上所有的数据库
格式：mysqldump -h主机名 -P端口 -u用户名 -p密码 --all-databases > 文件名.sql
例如：mysqldump -h192.168.1.100 -p3306 -uroot -ppassword --all-databases > /data/backup/all_db.sql
6、备份数据出带删除数据库或者表的sql备份
格式：mysqldump -h主机名 -P端口 -u用户名 -p密码 --add-drop-table --add-drop-database 数据库名 > 文件名.sql
例如：mysqldump -uroot -ppassword --add-drop-table --add-drop-database cmdb > /data/backup/all_db.sql
7、备份数据库结构，不备份数据
格式：mysqldump -h主机名 -P端口 -u用户名 -p密码 --no-data 数据库名1 数据库名2 数据库名3 > 文件名.sql
例如：mysqldump --no-data –databases db1 db2 cmdb > /data/backup/structure.sql



mysql-binlog日志删除，
第一种方法： 　　
mysql> show binary logs; 查看mysql bin-log日志，除了这个以外的，其它都可以使用删除。 　　
mysql>PURGE BINARY LOGS TO 'mysql-bin.000300';（删除mysql bin-log日志,不包括binlog.000058

切记不要rm -rf 启动会报错，或者删除之后再用purge一下（以用来更新索引）。
4.切记不能在操作系统上直接删除binlog文件,虽然释放了空间,但是在Index中,还是有记录.

rm后最好执行下 purge 或者 更改 mysql-bin.index,不然mysql重启可能会报错
备注:遇到这种问题,直接通过purge binary logs删除就行了.同时也会更新index文件



如何关闭MySQL的日志功能：
 
删除日志：
 
执行：/usr/local/mysql/bin/mysql -u root -p
 
输入密码登录后再执行：reset master;
 
修改/etc/my.cnf 文件，找到
 
log-bin=mysql-bin
binlog_format=mixed
 
再这两行前面加上#，将其注释掉，再执行/etc/init.d/mysql restart即可。
 
本文以LNMP一件安装包安装的环境为例 除MySQL重启命令和配置文件路径可能略有不同，其他一样。

1.导出整个数据库 

　　mysqldump -u用户名 -p密码 数据库名 > 导出的文件名 
　　C:\Users\jack> mysqldump -uroot -pmysql sva_rec > e:\sva_rec.sql 

　　2.导出一个表，包括表结构和数据 

　　mysqldump -u用户名 -p 密码 数据库名 表名> 导出的文件名 
　　C:\Users\jack> mysqldump -uroot -pmysql sva_rec date_rec_drv> e:\date_rec_drv.sql 

　　3.导出一个数据库结构 
　　C:\Users\jack> mysqldump -uroot -pmysql -d sva_rec > e:\sva_rec.sql 

4.导出一个表，只有表结构
　　mysqldump -u用户名 -p 密码 -d数据库名 表名> 导出的文件名 
　　C:\Users\jack> mysqldump -uroot -pmysql -d sva_rec date_rec_drv> e:\date_rec_drv.sql 

　　5.导入数据库 

　　常用source 命令 
　　进入mysql数据库控制台， 
　　如mysql -u root -p 
　　mysql>use 数据库 
　　然后使用source命令，后面参数为脚本文件(如这里用到的.sql) 
　　mysql>source d:wcnc_db.sql

显示数据库所有表
show table;

show table status;


连接超时时间
  # vi /etc/my.cnf

[mysqld]
wait_timeout=10

# /etc/init.d/mysql restart

不过这个方法太生硬了，线上服务重启无论如何都应该尽可能避免，看看如何在MySQL命令行里通过SET来设置：

mysql> set global wait_timeout=10;

mysql> show global variables like 'wait_timeout';
+----------------------------+-------+
| Variable_name              | Value |
+----------------------------+-------+
| wait_timeout               | 10    |
+----------------------------+-------+

这里一个容易把人搞蒙的地方是如果查询时使用的是show variables的话，会发现设置好像并没有生效，这是因为单纯使用show variables的话就等同于使用的是show session variables，查询的是会话变量，只有使用show global variables，查询的才是全局变量。



lower_case_file_system：OFF表示大小写敏感，ON表示大小写不敏感。
lower_case_table_names：0表示敏感，1表示不敏感。
新建的数据库，注意应跟 现网保持一致。比如 都是 大小写不敏感


--修改发现变量为只读变量
mysql> set global lower_case_table_names=1;
ERROR 1238 (HY000): Variable 'lower_case_table_names' is a read only variable

修改my.cnf后重启数据库
lower_case_table_names=1

变量含义解释
lower_case_file_system：数据库所在的文件系统对文件名大小写敏感度。ON表示大小写不敏感 OFF表示敏感
lower_case_table_names：表名大小写敏感度
0表示使用Create语句指定的大小写保存文件
1表示大小写敏感 文件系统以小写保存
2表示使用Create语句指定的大小写保存文件，但MySQL会将之转化为小写(?)
(当Linux设置为2时，错误日志显示[Warning] lower_case_table_names was set to 2, even though your the file system '/home/mysql/master_a/data/' is case sensitive. Now setting lower_case_table_names to 0 to avoid future problems.)

TABLE_NAME ：表名字；
DATA_LENGTH ： 数据大小；
INDEX_LENGTH ：索引大小；
TABLE_ROWS ： 记录数量；
TABLE_SCHEMA ： 数据库名字；
ENGINE：所使用的存储引擎；
information_schema ： 
是mysql自带的，它提供了访问数据库元数据的方式，元数据是关于数据的数据，
如数据库名或表名，列的数据类型，或访问权限等。些时候用于表述该信息的其他术语包括“数据词典”和“系统目录”。

一个表占用空间的大小，相当于是 数据大小 + 索引大小；
