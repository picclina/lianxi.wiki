./redis-cli -p 2908 -h 10.29.0.24 -a huawei -c get GS_user_playerId_190086000000000802

查询hash类key值

./redis-cli -p 2908 -h 10.29.0.24 -a huawei hgetall GS_cpKeyNew_890086000000000015

redis = StrictRedis(host="10.25.0.252", port=10012, db=0, password='huawei')
a = redis.get("GS_hiAppId_101026515")
print(a)

