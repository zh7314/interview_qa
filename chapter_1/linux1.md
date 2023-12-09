## nologin用户执行crontab命令
一般网站的跑的用户比如www都是设置成  /sbin/nologin，只提供ftp账号权限给www用户使用
`cat /etc/passwd`  
可以看到权限，但是执行 crontab是需要bash权限的

但是你使用root 账号 crontab -e 跑的时候，比如代码里有生产文件的时候就是root:root导致权限不对，其实解决办法也很简单  

使用sudo -u www 执行命令 比如
```
* * * * * sudo -u www /usr/local/php8/bin/php /data/wwwroot/mc/artisan schedule:run >> /data/root.log
```
查看日志
`tail -f /data/root.log`

你会发现 root.log 还是root:root  
但是你发现你执行的计划任务，比如创建新的日志文件会变成 www:www 

###  linux下释放内存的命令 ，怎么样即可释放内存又影响主要业务程序来释放  
```
echo 3 > /proc/sys/vm/drop_caches
```

### PHP进程间通信的几种方式
 
消息队列  
信号量+共享内存  
信号   
管道  
socket  

###  简述 linux下查看当前系统负载信息的一些方法

###  vim的基本快捷键。

###  请描述 ssh 安全增强方法。

###  Makefile 的基本格式，gcc 编译，连接的命令,-00 和-03 区别

###  gdb,strace,valgrind的基本使用。

###  简述 linux 的运维安全策略及防范。

### 磁盘报错“Nospacelefton device”，但是 df-h 查看磁盘空间没满，请问为什么

inode区域被占满
inode是Linux文件系统中用来存储文件元信息（如所有者、权限、大小、时间、位置等）的数据结构。每个文件都有一个对应的inode，而每个分区都有一个固定的inode数量。当您创建了过多的小文件时，可能会消耗完所有的inode，即使磁盘空间还有剩余。这种情况下，系统也无法创建新的inode来存储新文件的元信息，所以也会报错“No space left on device”。要检查这个原因，您可以使用df -i命令来查看您的inode情况，

如果您看到某个分区的inode使用率（IUse%）接近或达到100%，那么就说明该分区已经没有剩余inode了。要解决这个问题，您需要删除一些小文件来释放inode，或者调整该分区的inode数量。

原因三：被进程占用中的文件未真正删除
有时候，您可能会删除一些文件，但是这些文件还被某些进程占用着。这种情况下，系统并不会立即从磁盘中清除这些文件，而是先将它们标记为deleted。只有当进程结束后，才会真正删除这些文件。如果这些文件占用了大量的空间，那么就可能导致磁盘空间不足。要检查这个原因，您可以使用lsof | grep deleted命令来查看被进程占用中的已删除文件，例如：

文件假删除 要解决这个问题，您需要结束掉占用这些文件的进程，或者重启系统来释放这些文件
