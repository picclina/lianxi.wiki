#捕获执行时间超过一定数值的SQL语句
show variables like 'slow_query_log'; 
#当SQL语句执行时间超过此数值时，就会被记录到日志中
show variables like 'long_query_time';
#记录日志的文件名
show variables like 'slow_query_log_file';
#这个参数设置为ON，可以捕获到所有未使用索引的SQL语句，尽管这个SQL语句有可能执行得挺快。
show variables like 'log_queries_not_using_indexes';



explain select * from t_user_coupon where id = 1 \G;

mysqldumpslow -s c -t 10 host-10-22-0-137-slow.log
（查询前十条）

mysql> show variables like 'log_queries_not_using_indexes';
+-------------------------------+-------+
| Variable_name                 | Value |
+-------------------------------+-------+
| log_queries_not_using_indexes | OFF   |
+-------------------------------+-------+
1 row in set (0.00 sec)

mysql> set log_queries_not_using_indexes = ON;
ERROR 1229 (HY000): Variable 'log_queries_not_using_indexes' is a GLOBAL variable and should be set with SET GLOBAL
mysql> set GLOBAL log_queries_not_using_indexes = ON;
Query OK, 0 rows affected (0.00 sec)

mysql> 
mysql> 
mysql> show variables like 'log_queries_not_using_indexes';
+-------------------------------+-------+
| Variable_name                 | Value |
+-------------------------------+-------+
| log_queries_not_using_indexes | ON    |
+-------------------------------+-------+
1 row in set (0.00 sec)



mysqldumpslow -s c -t 10 host-10-22-0-137-slow.log
