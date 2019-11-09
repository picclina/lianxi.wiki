adb remount

把手机hosts文件拷贝到桌面
adb pull /etc/hosts C:\Users\yWX596678\Desktop\work


把桌面work文件夹下的hosts文件 拷到手机，替换原来的文件
adb push  C:\Users\yWX596678\Desktop\work\hosts /etc/hosts


adb devices 无法连接问题

C:\Users\yWX596678>adb devices

* daemon not running. starting it now on port 5037 *
ADB server didn't ACK
* failed to start daemon *
error: cannot connect to daemon

4.adb start-server，成功就很好。


1.如果敲入命令adb start-server启动失败。

2.敲入命令adb nodaemon server查看是否是端口绑定的问题，很多时候都是，如果出现“cannot bind 'tcp:5037' ”,则说明真的事端口绑定的问题

3.敲入命令netstat -ano | findstr "5037"查看占用端口的进程，查看最后一列的数字，那就是占用该端口的进程号PID