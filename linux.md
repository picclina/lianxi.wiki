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