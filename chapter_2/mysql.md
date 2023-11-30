### 1，mysql常用引擎

| 引擎  | 是否支持  |  引擎说明 | 是否支持事务  |  是否支持XA | 支持事务保存点Savepoint  |
| ------------ | ------------ | ------------ | ------------ | ------------ | ------------ |
|MEMORY	|YES	|基于哈希，存储在内存中，对临时表很有用	|NO	|NO	|NO|
|MRG_MYISAM	|YES	|相同MyISAM表的集合	|NO	|NO	|NO|
|CSV	|YES	|CSV存储引擎	|NO	|NO	|NO|
|FEDERATED	|NO	|联合MySQL存储引擎	|null	|	null|null|
|PERFORMANCE_SCHEMA	|YES	|Performance Schema	|NO	|NO|NO|
|MyISAM	|YES	|MyISAM 存储引擎	|NO	|NO	|NO|
|InnoDB	|DEFAULT	|支持事务、行级锁定和外键|	YES	|YES	|YES|
|BLACKHOLE	|YES	|/dev/null 存储引擎（写入的任何内容都会消失）	|NO	|NO	|NO|
|ARCHIVE	|YES	|存档存储引擎|NO	|NO	|NO|

参考：https://www.cnblogs.com/bestzhang/p/16202835.html  
MyISAM： 拥有较高的插入，查询速度，但不支持事务     
InnoDB ：5.5版本后Mysql的默认数据库，事务型数据库的首选引擎，支持ACID事务，支持行级锁定
BDB： 源自Berkeley DB，事务型数据库的另一种选择，支持COMMIT和ROLLBACK等其他事务特性
Memory ：所有数据置于内存的存储引擎，拥有极高的插入，更新和查询效率。但是会占用和数据量成正比的内存空间。并且其内容会在Mysql重新启动时丢失   
Merge ：将一定数量的MyISAM表联合而成一个整体，在超大规模数据存储时很有用   
Archive ：非常适合存储大量的独立的，作为历史记录的数据。因为它们不经常被读取。Archive拥有高效的插入速度，但其对查询的支持相对较差   
Federated： 将不同的Mysql服务器联合起来，逻辑上组成一个完整的数据库。非常适合分布式应用
Cluster/NDB ：高冗余的存储引擎，用多台数据机器联合提供服务以提高整体性能和安全性。适合数据量大，安全和性能要求高的应用    
CSV： 逻辑上由逗号分割数据的存储引擎。它会在数据库子目录里为每个数据表创建一个.CSV文件。这是一种普通文本文件，每个数据行占用一个文本行。CSV存储引擎不支持索引。    
BlackHole ：黑洞引擎，写入的任何数据都会消失，一般用于记录binlog做复制的中继     
另外，Mysql的存储引擎接口定义良好。有兴趣的开发者通过阅读文档编写自己的存储引擎。

### utf8mb4_general_ci和utf8mb4_unicode_ci的区别
官方mysql8.0文档地址： https://dev.mysql.com/doc/refman/8.0/en/charset-unicode-sets.html   

_general_ci VS _unicode_ci 排序规则   
对于任何Unicode字符集，执行的操作使用xxx_general_ci都比xxx_unicode_ci的排序规则快，例如：utf8mb4_general_ci 归类的比较更快，但正确性稍差。原因是支持扩展等映射;也就是说，当一个字符与其他字符的组合相等时。   
例如，等于德语和其他一些语言中的 。 还支持收缩和可忽略字符。 是不支持扩展、收缩或可忽略字符的旧版排序规则。它只能在字符之间进行一对一的比较。   xxx_general_ci xxx_unicode_ci utf8mb4_general_ci utf8mb4_unicode_ci utf8mb4_unicode_cißssutf8mb4_unicode_ciutf8mb4_general_ci

解释一下就是：
1，xxx_unicode_ci需要 一个unicode字符集合集去映射不同语言的字符，多了一道去取值映射字符集，再进行排序     
2，utf8mb4_general_ci比如utf8mb4_unicode_ci排序速度快，但是准确性差一点   
3，一般情况下建议使用utf8mb4_general_ci，需要一些中文，英文的字符集排序就使用   utf8mb4_unicode_ci


### 请简述数据库设计的范式及应用
一般第3范式就足以，用于表结构的优化，这样做既可以避免应用程序过于复杂同时也避免了SQL语句过于庞大所造成系统效率低下。  
ANSWER：  
第一范式：若关系模式R的每一个属性是不可再分解的，再属于第一范式。  
第二范式：若R属于第一范式，且所有的非码属性都完全函数依赖于码属性，则为第二范式。  
第三范式：若R属于第二范式，且所有的非码属性没有一个是传递函数依赖于候选码，则属于第三范式

### 完整性约束包括哪些？

答：数据完整性(Data Integrity)是指数据的精确(Accuracy)和可靠性(Reliability)。
分为以下四类：

实体完整性：规定表的每一行在表中是惟一的实体。  
域完整性：是指表中的列必须满足某种特定的数据类型约束，其中约束又包括取值范围、精度等规定。
参照完整性：是指两个表的主关键字和外关键字的数据应一致，保证了表之间的数据的一致性，防止了数据丢失或无意义的数据在数据库中扩散。  
用户定义的完整性：不同的关系数据库系统根据其应用环境的不同，往往还需要一些特殊的约束条件。用户定义的完整性即是针对某个特定关系数据库的约束条件，它反映某一具体应用必须满足的语义要求。  
与表有关的约束：包括列约束(NOT NULL（非空约束）)和表约束(PRIMARY KEY、foreign key、check、UNIQUE)。

### 执行SQL语句：select count(*) from articles 时，MyISAM和InnoDB哪个快
MyISAM快，因为MyISAM本身就记录了数量，而InnoDB要扫描数据

### 聚簇索引和非聚簇索引的区别
聚簇索引的叶节点就是数据节点，而非聚簇索引的页节点仍然是索引检点，并保留一个链接指向对应数据块


### InnoDB引擎中，如何开启一个排它的读写锁
```
lock tables test write; 
```        
经过测试启用另一个mysql回话都不能读和写test表，表明此答案是正确的(答案很简单，其实里面涉及的东西多的吓人)

###  mysql建立索引
```
(普通索引)->
   创建:CREATE INDEX <索引名> ON tablename (索引字段)
   修改:ALTER TABLE tablename ADD INDEX [索引名] (索引字段)
   创表指定索引:CREATE TABLE tablename([...],INDEX[索引名](索引字段)) 
   (唯一索引)->
   创建:CREATE UNIQUE <索引名> ON tablename (索引字段)
   修改:ALTER TABLE tablename ADD UNIQUE [索引名] (索引字段)
   创表指定索引:CREATE TABLE tablename([...],UNIQUE[索引名](索引字段)) 
   (主键)->
   它是唯一索引,一般在创建表是建立,格式为:
   CREATA TABLE tablename ([...],PRIMARY KEY[索引字段])
```

###  mysql varchar和char有什么区别
char 长度是固定的，不管你存储的数据是多少他都会都固定的长度。
而varchar则处可变长度但他要在总长度上加1字符，这个用来存储位置。

char 固定长度，所以在处理速度上要比varchar快速很多，但是浪费存储空间，
所以对存储不大，但在速度上有要求的可以使用char类型，反之可以用varchar类型来实例

char (13)长度固定， 如'www.jb51.net' 存储需要空间 12个字符 
varchar(13) 可变长 如'www.jb51.net' 需要存储空间 13字符


### Mysql 的存储引擎,myisam和innodb的区别

a. MyISAM类型不支持事务处理等高级处理，而InnoDB类型支持.  
b. MyISAM类型的表强调的是性能，其执行数度比InnoDB类型更快.  
c. InnoDB不支持FULLTEXT类型的索引.  
d. InnoDB 中不保存表的具体行数，也就是说，  
执行select count(*) from table时，InnoDB要扫描一遍整个表来计算有多少行，
但是MyISAM只要简单的读出保存好的行数即可.  
e. 对于AUTO_INCREMENT类型的字段，InnoDB中必须包含只有该字段的索引，但是在MyISAM表中，可以和其他字段一起建立联合索引。  
f. DELETE FROM table时，InnoDB不会重新建立表，而是一行一行的删除。  
g. LOAD TABLE FROM MASTER操作对InnoDB是不起作用的，解决方法是首先把InnoDB表改成MyISAM表，导入数据后再改成InnoDB表，
但是对于使用的额外的InnoDB特性(例如外键)的表不适用.  
h. MyISAM支持表锁，InnoDB支持行锁。

###  mysql 数据类型有哪些 ? 分别占用多少存储空间 ?

### windows 和linux mysql怎么导入大文件的sql文件，防止超时
```
C:\wamp\bin\mysql\mysql5.5.20\bin\mysql -u root -p --default-character-set=utf8 tt  < C:\22.sql
上面是windows，请记住一定要设置编码格式 tt 是数据库名称

linux
导出命令
/usr/local/Comsenz/mysql/bin/mysqldump -uroot -p shopnc > /root/22.sql
导入命令
/usr/local/Comsenz/mysql/bin/mysql -uroot -proot@ tt < /root/22.sql
```

###  数据库设计经验,为什么进行分表? 分库?
一般多少数据量开始分表? 分库? 分库分表的目的? 什么是数据库垂直拆分? 水平拆分? 分区等等？可以举例说明


### mysql替换制定的内容的 类似正则表达式的功能

```sql
content= 'asnfojassozxpdsgdspdps神龙架谁骄傲的骄傲搜ID飞机扫'
SELECT content FROM test WHERE id =1
吧zx替换成ZZZZ
UPDATE test SET content = REPLACE(content,'zx','ZZZZ')   WHERE id =1
content  =   asnfojassoZZZZpdsgdspdps神龙架谁骄傲的骄傲搜ID飞机扫

吧ZZZZ到神龙架之间的内容替换成空
UPDATE test SET content = 
INSERT(content, INSTR(content,'ZZZZ')+LENGTH('ZZZZ'), INSTR(content,'神农架')- INSTR(content,'ZZZZ')-LENGTH('神农架'),'')
WHERE id =1

content  = `INSERT`(str,pos,len,newstr)
str 需要替换的字段
pos其实位置
len 长度
newstr 需要替换的字符
```


### 数据库中的事务是什么？
事务（transaction）是作为一个单元的一组有序的数据库操作。如果组中的所有操作都成功，则认为事务成功，即使只有一个操作失败，事务也不成功。如果所有操作完成,事务则提交，其修改将作用于所有其他数据库进程。如果一个操作失败，则事务将回滚，该事务所有操作的影响都将取消

### 优化MYSQL数据库的方法
```
1、选取最适用的字段属性,尽可能减少定义字段长度,尽量把字段设置NOT NULL,例如'省份,性别',最好设置为ENUM
2、使用连接（JOIN）来代替子查询:
   a.删除没有任何订单客户:DELETE FROM customerinfo WHERE customerid NOT in(SELECT customerid FROM orderinfo)
   b.提取所有没有订单客户:SELECT FROM customerinfo WHERE customerid NOT in(SELECT customerid FROM orderinfo)
   c.提高b的速度优化:SELECT FROM customerinfo LEFT JOIN orderid customerinfo.customerid=orderinfo.customerid
   WHERE orderinfo.customerid IS NULL
3、使用联合(UNION)来代替手动创建的临时表
   a.创建临时表:SELECT name FROM `nametest` UNION SELECT username FROM `nametest2`
4、事务处理:
   a.保证数据完整性,例如添加和修改同时,两者成立则都执行,一者失败都失败
   mysql_query("BEGIN");
   mysql_query("INSERT INTO customerinfo (name) VALUES ('$name1')";
   mysql_query("SELECT * FROM `orderinfo` where customerid=".$id");
   mysql_query("COMMIT");
5、锁定表,优化事务处理:
   a.我们用一个 SELECT 语句取出初始数据，通过一些计算，用 UPDATE 语句将新值更新到表中。
     包含有 WRITE 关键字的 LOCK TABLE 语句可以保证在 UNLOCK TABLES 命令被执行之前，
     不会有其它的访问来对 inventory 进行插入、更新或者删除的操作
   mysql_query("LOCK TABLE customerinfo READ, orderinfo WRITE");
   mysql_query("SELECT customerid FROM `customerinfo` where id=".$id);
   mysql_query("UPDATE `orderinfo` SET ordertitle='$title' where customerid=".$id);
   mysql_query("UNLOCK TABLES");
6、使用外键,优化锁定表
   a.把customerinfo里的customerid映射到orderinfo里的customerid,
     任何一条没有合法的customerid的记录不会写到orderinfo里
   CREATE TABLE customerinfo
   (
     customerid INT NOT NULL,
     PRIMARY KEY(customerid)  
   )TYPE = INNODB;
   CREATE TABLE orderinfo
   (
     orderid INT NOT NULL,
     customerid INT NOT NULL,
     PRIMARY KEY(customerid,orderid),
     FOREIGN KEY (customerid) REFERENCES customerinfo
     (customerid) ON DELETE CASCADE   
   )TYPE = INNODB;
   注意:'ON DELETE CASCADE',该参数保证当customerinfo表中的一条记录删除的话同时也会删除order
         表中的该用户的所有记录,注意使用外键要定义事务安全类型为INNODB;
7、建立索引:
   a.格式:
   (普通索引)->
   创建:CREATE INDEX <索引名> ON tablename (索引字段)
   修改:ALTER TABLE tablename ADD INDEX [索引名] (索引字段)
   创表指定索引:CREATE TABLE tablename([...],INDEX[索引名](索引字段)) 
   (唯一索引)->
   创建:CREATE UNIQUE <索引名> ON tablename (索引字段)
   修改:ALTER TABLE tablename ADD UNIQUE [索引名] (索引字段)
   创表指定索引:CREATE TABLE tablename([...],UNIQUE[索引名](索引字段)) 
   (主键)->
   它是唯一索引,一般在创建表是建立,格式为:
   CREATA TABLE tablename ([...],PRIMARY KEY[索引字段])
8、优化查询语句
   a.最好在相同字段进行比较操作,在建立好的索引字段上尽量减少函数操作
   例子1:
   SELECT * FROM order WHERE YEAR(orderDate)<2008;(慢)
   SELECT * FROM order WHERE orderDate<"2008-01-01";(快)
   例子2:
   SELECT * FROM order WHERE addtime/7<24;(慢)
   SELECT * FROM order WHERE addtime<24*7;(快)
   例子3:
   SELECT * FROM order WHERE title like "%good%";
   SELECT * FROM order WHERE title>="good" and name<"good";
```


### 如何按照业务对关系数据库进行拆分?
### 数据库主从分离技术的了解?

###  简述主键，外键，索引的理解和他们之间的联系


###  现在有一个mysql 主库/丛库, 请问php mysql查询的时候怎么在php程序中实现主从分离?主从分离有什么好处配置主从数组文件,自己封转几个model函数,查询的加载slave配置实例化,破坏数据的操作加载master进行实例化优点:并发负载能力提高,利于数据维护和安全,提高可用性缺点:数据同步有些延迟


###  问了innodb的事务与日志的实现方式
(1)有多少种日志
(2)日志的存放形式
( 3)事务是如何通过日志来实现的，说得越深入越好

### 问了mysql binlog的几种日志录入格式以及区别
(1)各种日志格式的涵义
( 2 ) 适用场景
( 3)结合第一个问题，每一种日志格式在复制中的优劣

###  mysql的innodb如何定位锁问题，mysql如何减少主从复制延迟?

### 一主多从，主库宕机，如何切换到从库，其他的从库如何处理?


根据下面的数据写一条你认为最优的SQL查询出投资金额大于2000，uid为6，投资项目id为5的记录。



有应用数据40万，其中有2万是照名单应用不显示出来。取20条不在黑名单的记录应用app表


介绍MySQL的锁机制


SQL 左连接中的on and 和on where 的区别
例: select a.* from a left join b on a.id=b.id and a.size = 20
select a.*from a left join b on a.id=b.id where a.size = 20

mysql_fetch_row()和mysql_fetch array()有什么分别?
MySQL中 varchar 与char 的区别以及 varchar(20)中的20代表的涵义。哪种字段的查找效率要高，为什么?
描述 join和union 的区别。
Mysql的存储引擎myisam和innodb的区别。
写出5条以上MySQL优化常用方法。
MySQL 中视图和表的区别以及联系是什么?

### Redis，Memecached 这两者有什么区别?


### MySQL 对于千万级的大表要怎么优化?

###  误操作drop语句导致数据破坏，请给出恢复思想及实际步骤





































