
SHOW FULL PROCESSLIST；
显示全流程列表


select * from information_schema.innodb_trx;


INNODB_TRX 表包含信息关于每个事务(不包含只读事务) 当前在InnoDB内执行的,
 
包含交易是否是等待一个lock,当 事务开始后,和SQL 语句正在执行的
 
 


mysql> SELECT * FROM INFORMATION_SCHEMA.INNODB_TRX\G
*************************** 1. row ***************************
                    trx_id: 197239  
                 trx_state: LOCK WAIT
               trx_started: 2016-10-19 12:21:11
     trx_requested_lock_id: 197239:29:3:2
          trx_wait_started: 2016-10-19 12:21:11
                trx_weight: 2
       trx_mysql_thread_id: 64328
                 trx_query: delete from aa where username='admin'  ###等待锁
       trx_operation_state: starting index read
         trx_tables_in_use: 1
         trx_tables_locked: 1
          trx_lock_structs: 2
     trx_lock_memory_bytes: 360
           trx_rows_locked: 1
         trx_rows_modified: 0
   trx_concurrency_tickets: 0
       trx_isolation_level: REPEATABLE READ
         trx_unique_checks: 1
    trx_foreign_key_checks: 1
trx_last_foreign_key_error: NULL
 trx_adaptive_hash_latched: 0
 trx_adaptive_hash_timeout: 10000
          trx_is_read_only: 0
trx_autocommit_non_locking: 0




 INNODB_TRX Columns 相关列信息:
 
TRX_ID：
唯一的事务ID号, 内部与InnoDB(从MySQL 5.6开始, 那些IDs 能用被创建用于只读和非锁定事务
 
TRX_WEIGHT:
 
一个事务的权重,反映(但不一定全是确定的计数) 改变的记录数和被事务锁定的记录数。
 
为了释放一个死锁, InnoDB 选择一个具有小权重的事务作为"受害者”回滚。
 
事务改变了非事务表是被认为是严重的相比其他, 无论是被改变的行或者锁定的行
 
TRX_STATE: 事务执行的状态, 允许的值为 RUNNING, LOCK WAIT, ROLLING BACK, and COMMITTING.
 
TRX_STARTED：事务开始时间
 
TRX_REQUESTED_LOCK_ID: lock 的ID 事务当前等待的,如果TRX_STATE 是lock_wait;
 
否则就是NULL. 得到信息关于lock,使用LOCK_ID和INNODB_LOCKS表关联
	
TRX_WAIT_STARTED:时间 当事务开始等待锁的时间, 如果TRX_STATE is LOCK WAIT;  否则为空	
	
TRX_MYSQL_THREAD_ID: MySQL thread ID,得到细节关于thread, 使用这个列和NFORMATION_SCHEMA PROCESSLIST table的ID进行关联	



TRX_QUERY：事务执行的语句
 
TRX_OPERATION_STATE:事务的当前操作 如果有的话 否则为NULL
 
TRX_TABLES_IN_USE:InnoDB表的数据用于当处理当前的SQL语句
 
TRX_TABLES_LOCKED: InnoDB 表的数量 当前SQL语句有行锁在上面( 因为那些是行锁,不是表锁,表仍旧可以读取和写入通过多个事务m
 
尽管一些记录被锁定)
 
TRX_LOCK_STRUCTS：事务保留的锁的数量
 
TRX_LOCK_MEMORY_BYTES：这个事务在内存中lock结构占据的大小
 
TRX_ROWS_LOCKED:这个事务锁定的记录,这个值可能包含标记为删除的记录,但是物理存在的 但是对于事务不可见
 
TRX_ROWS_MODIFIED: 此事务中修改和插入记录的数目
 
TRX_ISOLATION_LEVEL: 当前事务的隔离级别

————————————————
版权声明：本文为CSDN博主「zhaoyangjian724」的原创文章，遵循 CC 4.0 BY-SA 版权协议，转载请附上原文出处链接及本声明。
原文链接：https://blog.csdn.net/zhaoyangjian724/article/details/52858519