获取short_uuid：
short_sql = "select uuid_short();"
res = cursor.execute(short_sql)
short_uuid = cursor.fetchone()
print(res)
print(short_uuid)
short_uuid = short_uuid['uuid_short()']
print(short_uuid)

str(uuid.uuid1()).replace("-","")

python中获取uuid：

def uuid1():
 
    return str(uuid.uuid1()).replace("-","")

a = str(uuid.uuid1()).replace("-","")
1.  uuid.uuid1([node[, clock_seq]]) -- 基于时间戳
由 MAC 地址（主机物理地址）、当前时间戳、随机数生成。可以保证全球范围内的唯一性， 
但 MAC 的使用同时带来安全性问题，局域网中可以使用 IP 来代替MAC。
该函数两个参数, 如果 node 参数未指定, 系统将会自动调用 getnode() 函数来获取主机的硬件地址. 如果 clock_seq  参数未指定系统会使用一个随机产生的14位序列号来代替.
注意： uuid1() 返回的不是普通的字符串，而是一个 uuid 对象，其内含有丰富的成员函数和变量。
2.  uuid.uuid2() -- 基于分布式计算环境DCE（Python中没有这个函数）
算法与uuid1相同，不同的是把时间戳的前 4 位置换为 POSIX 的 UID。 
实际中很少用到该方法。
3.  uuid.uuid3(namespace, name) -- 基于名字的MD5散列值
通过计算名字和命名空间的MD5散列值得到，保证了同一命名空间中不同名字的唯一性， 
和不同命名空间的唯一性，但同一命名空间的同一名字生成相同的uuid。
4.  uuid.uuid4() -- 基于随机数
由伪随机数得到，一定的重复概率，该概率可以计算出来。
5.  uuid.uuid5() -- 基于名字的SHA-1散列值
算法与uuid3相同，不同的是使用 Secure Hash Algorithm 1 算法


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


**## python URL编码**

from urllib import parse

packageList = '{"packageInfos":[%s]}' % packageInfos
packageList_url = parse.quote(packageList)
print(packageList_url)

 if r.status_code != 200:
        print('LBSLocateCity API Error' + str(r.status_code))
    print(data['CityEntities'][0]['CityID'])  # 打印返回json中的某个key的value
    print(data['ResponseStatus']['Ack'])
    print(
        json.dumps(data, indent=4, sort_keys=True, ensure_ascii=False))  # 树形打印json，ensure_ascii必须设为False否则中文会显示为unicode


python 查询数据库操作

import pymysql
import json

host = "10.31.9.181"
user = "gameserver"
password = "Jxs@2018"
port = 3306
sql_select = "select * from t_joint_realname ;"

db = pymysql.connect(host=host,
                     database='gameserver',
                     user=user,
                     password=password,
                     port=port,
                     charset='utf8')

# 返回字典类型的数据
cursor = db.cursor(cursor=pymysql.cursors.DictCursor)

# # 默认返回元祖类型的数据,没key-value对应的元祖，只值
# cursor = db.cursor()


3时间命名文件：

但是Windows系统中  文件名不能包含下列任何字符：
\  /  : *  ?  ”(英文右引号)  <  > | 
所以考虑下修改下时间格式

因为文件格式中不能有冒号


所以需要注意他们之间的转换关系
时间戳——时间元祖&时间元祖——格式化时间 是能相互转换的
但是，时间戳——格式化时间 不能直接相互转换，需要转为时间元祖进行过渡


一、discover更多测试用例
可以根据不同的功能创建不同的测试文件，甚至是不同的测试目录，测试文件中还可以将不同的小功能划分为不同的测试类，在类下编写测试用例，让整体结构更加清晰
但通过addTest()添加、删除测试用例就变得非常麻烦
TestLoader 类中提供的discover（）方法可以自动识别测试用例
discover(start_dir,pattern='test*.py',top_level_dir= None)
找到指定目录下所测试模块，并可递归查到子目录下的测试模块，只匹配到文件名时才加载
start_dir：要测试的模块名或测试用例目录
pattern='test*.py'：表示用例文件名的匹配原则。此处匹配以“test”开头的.py 类型的文件，* 表示任意多个字符
top_level_dir= None 测试模块的顶层目录，如果没有顶层目录，默认为None

test_dir = './'
#定义测试目录为当前目录
discover = unittest.defaultTestLoader.discover(test_dir,pattern='test*.py')

if __name__ == '__main__':
runner = unittest.TextTestRunner()
runner.run(discover)
discover（）方法会自动根据测试目录test_dir 匹配查找测试用例文件，并将查找到的测试用例组装到测试套件中，因此，可以直接通过
run()方法执行discover，大大简化了测试用例的查找与执行