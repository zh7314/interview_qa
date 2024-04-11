### 通过binlog恢复mysql数据
```
# 查询 BINLOG 格式
show VARIABLES like 'binlog_format';

# 查询 BINLOG 位置
show VARIABLES like 'datadir';

# 查询当前数据库中 BINLOG 名称及大小
show binary logs;

# 查看 master 正在写入的 BINLOG 信息
show master status\G;

# 通过 offset 查看 BINLOG 信息
show BINLOG events in 'mysql-bin.000034' limit 9000,  10;

# 通过 position 查看 binlog 信息
show BINLOG events in 'mysql-bin.000034' from 1742635 limit 10;

 mysqlbinlog --no-defaults --base64-output=decode-rows -v \
 --start-datetime  "2023-04-03 14:00:00" \
 --database beifen  mysql-bin.000002 | less


根据position

mysqlbinlog --no-defaults --base64-output=decode-rows -v \
 --start-position "xxxxx" --stop-position "xxxxx" \
 --database=beifen  binlog_file \
 > /HLW/JSZX/HLWdata/xxxx.sql

其中， start_position 和 stop_position 是在步骤1中记录的binlog位置，binlog_file 是在步骤1中记录的binlog文件名，
/HLW/JSZX/HLWdata/xxxx.sql是保存SQL语句的文件路径。

根据时间

mysqlbinlog --no-defaults --base64-output=decode-rows -v \
 --start-datetime="2023-04-03 17:00:00" --stop-datetime="2023-04-03 19:00:00" \
 --database=beifen  mysql-bin.000002 \
 > /HLW/JSZX/HLWdata/xxxx.sql

其它查看方式

less & more & grep

# less  
mysqlbinlog --no-defaults --base64-output=decode-rows -v \
 --start-datetime  "2023-04-03 14:00:00" \
 --database sync_test  mysql-bin.000034 | less

# more grep  
mysqlbinlog --no-defaults --database=jiangbei_construction \
--start-datetime="2023-04-03 14:00:00" \
/var/lib/mysql/mysql-bin.000044 |grep jb_purchase_enroll |more 

mysqlbinlog 常用参数说明：
–database 仅仅列出配置的数据库信息
–no-defaults 读取没有选项的文件, 指定的原因是由于 mysqlbinlog 无法识别 BINLOG 中的 default-- character-set=utf8 指令
–offset 跳过 log 中 N 个条目
–verbose 将日志信息重建为原始的 SQL 陈述。
-v 仅仅解释行信息
-vv 不但解释行信息，还将 SQL 列类型的注释信息也解析出来
–start-datetime 显示从指定的时间或之后的时间的事件。
接收 DATETIME 或者 TIMESTRAMP 格式。
–base64-output=decode-rows 将 BINLOG 语句中事件以 base-64 的编码显示，对一些二进制的内容进行屏蔽。
AUTO 默认参数，自动显示 BINLOG 中的必要的语句
NEVER 不会显示任何的 BINLOG 语句，如果遇到必须显示的 BINLOG 语言，则会报错退出。
DECODE-ROWS 显示通过 -v 显示出来的 SQL 信息，过滤到一些 BINLOG 二进制数据。


```




































