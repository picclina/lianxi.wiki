import threading
import pymysql
import time

db_host = '10.31.44.187'
db_user = 'root'
db_password = 'jos@Huawei2018'
db_port = 3306

db_connect = pymysql.connect(host=db_host,
                             database='jgssysdb1',
                             user=db_user,
                             password=db_password,
                             port=db_port,
                             charset='utf8')
cursor = db_connect.cursor(cursor=pymysql.cursors.DictCursor)

del_tab = "DROP TABLE IF EXISTS `t_games_achievement_flow_tmp`;"
create_sql = 'CREATE TABLE `t_games_achievement_flow_tmp` (' \
             '`id` bigint(20) unsigned NOT NULL COMMENT "uuid-short",' \
             '`flow_no` varchar(64) NOT NULL COMMENT "workflow流程实例ID",' \
             '`as_id` bigint(20) NOT NULL COMMENT "成就snapshot ID",' \
             '`recycle` tinyint(4) NOT NULL COMMENT "成就是否已回收:0：否;1：是",' \
             '`recycle_partition` int(11) DEFAULT NULL COMMENT "回收分区（yymm）",' \
             '`create_time` datetime(3) NOT NULL COMMENT "创建时间",' \
             '`update_time` datetime(3) NOT NULL COMMENT "修改时间",' \
             '`tableID` bigint(20) NOT Null COMMENT "表名",PRIMARY KEY (`id`),' \
             'KEY `idx_flowno_asid` (`flow_no`,`as_id`)' \
             ') ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT="成就工作流索引表";'

cursor.execute(del_tab)
cursor.execute(create_sql)

short_sql = "select uuid_short();"
res = cursor.execute(short_sql)
short_uuid = cursor.fetchone()
print(res)
print(short_uuid)
short_uuid = short_uuid['uuid_short()']
print(short_uuid)

# 调用CRC32算法，获取分片id


start_time = time.time()
insert_sql = "INSERT INTO `t_games_achievement_flow_tmp` (`id`, `flow_no`, `as_id`, `recycle`, `recycle_partition`," \
             " `create_time`, `update_time`, `tableID`) VALUES"
insert_num = 0
# 每10个数据插入数据库
num = 0
commit_num = 0
appid = 30009999999
for i in range(33975805840208396, 33975806040408396):
    short_uuid += 1
    appid += 1

    id = short_uuid
    flow_no = "apply_" + str(time.strftime("%Y-%m-%d %H:%M:%S", time.localtime())) + '_000335'
    as_id = i
    recycle = 0
    recycle_partition = 1807
    create_time = str(time.strftime("%Y-%m-%d %H:%M:%S", time.localtime())) + '.357'
    update_time = str(time.strftime("%Y-%m-%d %H:%M:%S", time.localtime())) + '.999'
    id_sql = "select CRC32(%s)%% %d;" % (appid, 16)
    cursor.execute(id_sql)
    sn = cursor.fetchone()
    # print(sn)
    tableID = sn['CRC32(%s)%% %d' % (appid, 16)]
    data = (id, flow_no, as_id, recycle_partition, create_time, update_time, tableID)
    sql = " (%d, '%s', '%s',0,%d,'%s' , '%s' , %d)" % data
    if insert_num == 0:
        insert_sql += sql
    else:
        insert_sql = insert_sql + "," + sql
    insert_num += 1
    num += 1
    commit_num += 1
    if num % 100 == 0:
        insert_num = 0
        print('执行第%d批数据预制' % (num / 100))
        # print(insert_sql)
        cursor.execute(insert_sql)
        # db_connect.commit()
        print('成功插入', cursor.rowcount, '条数据')
        insert_sql = "INSERT INTO `t_games_achievement_flow_tmp` (`id`, `flow_no`, `as_id`, `recycle`, " \
                     "`recycle_partition`, `create_time`, `update_time`, `tableID`) VALUES"
    if commit_num % 5000 == 0:
        db_connect.commit()
        print('成功插入', cursor.rowcount, '条数据')
        print('一共插入插入%d条数据' % commit_num)

middle_time = time.time()
print('预制数据一共用了：%s 秒' % (middle_time - start_time))
# # sel_sql = "select count(*) from t_games_achievement_flow_tmp;"
# cursor.execute(sel_sql)
# res = cursor.fetchone()

# 将数据插入分片表中
for i in range(20):
    del_sql = 'delete from  t_games_achievement_flow_%s  where recycle_partition = 1807 ' % str(i)
    # print(del_sql)
    cursor.execute(del_sql)
    last_sql = 'insert into t_games_achievement_flow_%s (select `id`, `flow_no`, `as_id`, `recycle`,`recycle_partition`, ' \
               '`create_time`, `update_time` from t_games_achievement_flow_tmp where tableID = %d);' % (str(i), i)
    cursor.execute(last_sql)
    db_connect.commit()
    print('t_games_multi_lang_%d 表的数据有 %d 个' % (i, cursor.rowcount))
print(res)

end_time = time.time()
print('一共用了：%s 秒' % (end_time - start_time))
