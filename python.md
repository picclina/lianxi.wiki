获取short_uuid：
short_sql = "select uuid_short();"
res = cursor.execute(short_sql)
short_uuid = cursor.fetchone()
print(res)
print(short_uuid)
short_uuid = short_uuid['uuid_short()']
print(short_uuid)
