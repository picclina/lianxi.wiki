1.抓包

服务器抓包命令：

抓包之前清一下缓存：（client.hms.gs.getJointParams有缓存就抓不到了）

新进一个目录比较好

先服务器抓包到文件中，vi进去查找需要的接口，注意不要多复制了（下面一行session容易误复制）

tcpdump -s0 -i any -w a1.cap  host 10.31.9.111 -vv   && strings a1.cap > a1.txt  .......

tcpdump -ni any port 8188 -s0 -A 

strings a1.cap>a1.txt

vi-->/client.hms.gs.getGameAuthSign



使用项 -E
grep -E 选项可以用来扩展选项为正则表达式。 如果使用了grep 命令的选项-E，则应该使用 | 来分割多个pattern，以此实现OR操作。
grep -E 'pattern1|pattern2' filename

netstat -anp|grep -iE "tcp|udp" |grep -iE "listen|udp" |grep -v "127.0.0.1"

grep and 操作
使用 -E 'pattern1.*pattern2'
grep命令本身不提供AND功能。但是，使用 -E 选项可以实现AND操作。


grep -E 'pattern1.*pattern2' filename  
grep -E 'pattern1.*pattern2|pattern2.*pattern1' filename 
第一个例子如下：（其中两个pattern的顺序是指定的）

$ grep -E 'Dev.*Tech' employee.txt  
200  Jason   Developer  Technology  $5,500 
第二个例子：（两个pattern的顺序不是固定的，可以是乱序的）

$ grep -E 'Manager.*Sales|Sales.*Manager' employee.txt  




清内存：
echo 1 > /proc/sys/vm/drop_caches

未加固版本：在tomcat的bin目录下，执行version.sh脚本即可

查看加固的tomcat版本：
jar -xvf catalina.jar


value="0 */1 * * * ?"每分钟执行一次

vi替换：
全局替换
:1,$s/2019-04/2018-05/g
		%s/2019-04/2018-05/g


删除路由：

route delete 10.21.0.0 10.45.40.1
route delete 10.22.0.0 10.45.40.1
route delete 10.23.0.0 10.45.40.1
route delete 10.24.0.0 10.45.40.1