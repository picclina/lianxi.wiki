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