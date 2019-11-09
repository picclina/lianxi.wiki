
jstack 2902 > stack4.txt;sleep 3;jstack 2902 > stack5.txt;sleep 3; jstack 2902 > stack5.txt;sleep 3;
这个 就是看 内存问题吧
找出线程
通过打印 堆 内存的问题

因为 你主要查看的是 这个 线程 id   的信息
printf %x 2902 


# 总核数 = 物理CPU个数 X 每颗物理CPU的核数 
# 总逻辑CPU数 = 物理CPU个数 X 每颗物理CPU的核数 X 超线程数

# 查看物理CPU个数
cat /proc/cpuinfo| grep "physical id"| sort| uniq| wc -l

# 查看每个物理CPU中core的个数(即核数)
cat /proc/cpuinfo| grep "cpu cores"| uniq

# 查看逻辑CPU的个数
cat /proc/cpuinfo| grep "processor"| wc -l