获取short_uuid：
short_sql = "select uuid_short();"
res = cursor.execute(short_sql)
short_uuid = cursor.fetchone()
print(res)
print(short_uuid)
short_uuid = short_uuid['uuid_short()']
print(short_uuid)

str(uuid.uuid1()).replace("-","")

从Finder中的目录就可以看出来，每个package实际上是一个目录（Directory),那么IDE是怎么识别它为package呢？没错，__init__.py的第一个作用就是package的标识，如果没该文件，该目录就不会认为是package。
Python中的包和模块有两种导入方式：精确导入和模糊导入：
精确导入：
from Root.Pack1 import Pack1Class

import Root.Pack1.Pack1Class
模糊导入：
from Root.Pack1 import *
模糊导入中的*中的模块是由__all__来定义的，__init__.py的另外一个作用就是定义package中的__all__，用来模糊导入，如__init__.py：
__all__ = ["Pack1Class","Pack1Class1"]

mysql自带语句：
查询uid在论坛的t_user_info中哪张表：
select CRC32('40086000000001300')%32;


**# ## python URL编码**
from urllib import parse

packageList = '{"packageInfos":[%s]}' % packageInfos
packageList_url = parse.quote(packageList)
print(packageList_url)
