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

xx_general_ci VS xx_unicode_ci 排序规则   
对于任何Unicode字符集，执行的操作使用xxx_general_ci都比xxx_unicode_ci的排序规则快，  
例如：utf8mb4_general_ci 归类的比较更快，但正确性稍差。原因是支持扩展等映射;也就是说，当一个字符与其他字符的组合相等时。   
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


### XA 事务

mysql为了保证redo Log 和binlog一致性，内部事物提交采用xa两阶段提交。

注：redo log为引擎层日志，binlog为server层日志。

MySQL中的XA实现分为：外部XA和内部XA；前者是指我们通常意义上的分布式事务实现；后者是指单台MySQL服务器中，Server层作为TM(事务协调者)，而服务器中的多个数据库实例作为RM，而进行的一种分布式事务，也就是MySQL跨库事务；也就是一个事务涉及到同一条MySQL服务器中的两个innodb数据库(因为其它引擎不支持XA)。

XA 将事务的提交分为两个阶段，而这种实现，解决了 binlog 和 redo log的一致性问题，这就是MySQL内部XA的第三种功能。

MySQL为了兼容其它非事物引擎的复制，在server层面引入了 binlog, 它可以记录所有引擎中的修改操作，因而可以对所有的引擎使用复制功能；MySQL在4.x 的时候放弃redo的复制策略而引入binlog的复制(淘宝丁奇)。

但是引入了binlog，会导致一个问题——binlog和redo log的一致性问题：一个事务的提交必须写redo log和binlog，那么二者如何协调一致呢？事务的提交以哪一个log为标准？如何判断事务提交？事务崩溃恢复如何进行？

MySQL通过两阶段提交(内部XA的两阶段提交)很好地解决了这一问题：

第一阶段：InnoDB prepare，持有prepare_commit_mutex，并且write/sync redo log； 将回滚段设置为Prepared状态，binlog不作任何操作；

第二阶段：包含两步，1> write/sync Binlog； 2> InnoDB commit (写入COMMIT标记后释放prepare_commit_mutex)；

以 binlog 的写入与否作为事务提交成功与否的标志，innodb commit标志并不是事务成功与否的标志。因为此时的事务崩溃恢复过程如下：

1> 崩溃恢复时，扫描最后一个Binlog文件，提取其中的xid； 
2> InnoDB维持了状态为Prepare的事务链表，将这些事务的xid和Binlog中记录的xid做比较，如果在Binlog中存在，则提交，否则回滚事务。

通过这种方式，可以让InnoDB和Binlog中的事务状态保持一致。如果在写入innodb commit标志时崩溃，则恢复时，会重新对commit标志进行写入；

在prepare阶段崩溃，则会回滚，在write/sync binlog阶段崩溃，也会回滚。这种事务提交的实现是MySQL5.6之前的实现。

 binlog 组提交
上面的事务的两阶段提交过程是5.6之前版本中的实现，有严重的缺陷。当sync_binlog=1时，很明显上述的第二阶段中的 write/sync binlog会成为瓶颈，而且还是持有全局大锁(prepare_commit_mutex: prepare 和 commit共用一把锁)，这会导致性能急剧下降。解决办法就是MySQL5.6中的 binlog组提交。 

 MySQL5.6中的binlog group commit:

将Binlog Group Commit的过程拆分成了三个阶段：
1> flush stage 将各个线程的binlog从cache写到文件中; 
2> sync stage 对binlog做fsync操作（如果需要的话；最重要的就是这一步，对多个线程的binlog合并写入磁盘）；
3> commit stage 为各个线程做引擎层的事务commit(这里不用写redo log，在prepare阶段已写)。每个stage同时只有一个线程在操作。(分成三个阶段，每个阶段的任务分配给一个专门的线程，这是典型的并发优化)

这种实现的优势在于三个阶段可以并发执行，从而提升效率。注意prepare阶段没有变，还是write/sync redo log.

(另外：5.7中引入了MTS：多线程slave复制，也是通过binlog组提交实现的，在binlog组提交时，给每一个组提交打上一个seqno，然后在slave中就可以按照master中一样按照seqno的大小顺序，进行事务组提交了。)

 MySQL5.7中的binlog group commit:

淘宝对binlog group commit进行了进一步的优化，其原理如下：

从XA恢复的逻辑我们可以知道，只要保证InnoDB Prepare的redo日志在写Binlog前完成write/sync即可。因此我们对Group Commit的第一个stage的逻辑做了些许修改，大概描述如下：

 Step2. 进入Group Commit的flush stage；Leader搜集队列，同时算出队列中最大的LSN。 
 Step3. 将InnoDB的redo log write/fsync到指定的LSN  (注：这一步就是redo log的组写入。因为小于等于LSN的redo log被一次性写入到ib_logfile[0|1])
 Step4. 写Binlog并进行随后的工作(sync Binlog, InnoDB commit , etc)

也就是将 redo log的write/sync延迟到了 binlog group commit的 flush stage 之后，sync binlog之前。

通过延迟写redo log的方式，显式的为redo log做了一次组写入(redo log group write)，并减少了(redo log) log_sys->mutex的竞争。

也就是将 binlog group commit 对应的redo log也进行了 group write. 这样binlog 和 redo log都进行了优化。

参数innodb_support_xa默认为true，表示启用XA，虽然它会导致一次额外的磁盘flush(prepare阶段flush redo log). 但是我们必须启用，而不能关闭它。因为关闭会导致binlog写入的顺序和实际的事务提交顺序不一致，会导致崩溃恢复和slave复制时发生数据错误。如果启用了log-bin参数，并且不止一个线程对数据库进行修改，那么就必须启用innodb_support_xa参数。


### mysql常用索引
```
MySQL 索引分类
1、B+树
	1.1、聚簇索引（clustered index）
		⑴、主键索引（primary key）
	1.2、辅助索引 又称 二级索引（secondary key）
		⑴、唯一索引（unique index）
		⑵、普通索引（normal index）
		⑶、组合索引（composite index）
		⑷、前缀索引（prefix index）
2、FullText【倒排索引（inverted index）】
	⑴、全文索引（full text）
3、Hash
	⑴、哈希索引（hash index）
		内存表与临时表区别
	⑵、InnoDB的自适应哈希
4、R-树
	⑴、空间索引（spatial index）

```
MySQL 索引分类
由上面官方提供的表格可以看出常用的存储引擎对于各种索引的支持，  
我们常用的索引有：主键索引、唯一索引、普通索引、组合索引、前缀索引 等，如果没有特别指明，默认都是使用B+树结构的索引。  
而其他的索引如：全文索引 使用的是倒排索引、空间索引 则使用R-树结构。

B+树索引应该是 MySQL 里最广泛的索引的了，除了archive基本所有的存储引擎都支持它。
主要的索引结构有： B-tree、T-tree、R-tree、hash、fulltext

### MyISAM和InnoDB的落地文件区别
```
MyISAM：
*.frm：与表相关的元数据信息都存放在frm文件，包括表结构的定义信息等
*.MYD：MyISAM DATA，用于存储MyISAM表的数据
*.MYI：MyISAM INDEX，用于存储MyISAM表的索引相关信息

InnoDB：
*.frm：与表相关的元数据信息都存放在frm文件，包括表结构的定义信息等
*.ibd：InnoDB DATA，表数据和索引的文件。该表的索引(B+树)的每个非叶子节点存储索引，叶子节点存储索引和索
```
### 聚集索引与非聚集索
按照不同的分类方式，索引可以分为以下几类：

按「数据结构」分类：B+ 树索引、B 树索引、Hash 索引等。   
按「物理存储」分类：聚簇索引（主键索引）、非聚簇索引（二级索引）。  
按「字段特性」分类：主键索引、唯一索引、普通索引、前缀索引、全文索引、空间索引等。  
按「字段个数」分类：单列索引、联合索引。  
参考：https://mp.weixin.qq.com/s?__biz=MzAxMjY5NDU2Ng==&mid=2651861539&idx=1&sn=77e036f27b300dfddc979842f3255b30&chksm=8049776ab73efe7cdc3c777e6c499bfcd92538d97210e8b745e7402d2e1068367a9877f8dca4&scene=27

InnoDB中，表数据文件本身就是按B+Tree组织的一个索引结构，聚簇索引就是按照每张表的主键构造一颗B+树，同时叶子节点中存放的就是整张表的行记录数据，也将聚集索引的叶子节点称为数据页。这个特性决定了索引组织表中数据也是索引的一部分；

　　一般建表会用一个自增主键做聚簇索引，没有的话MySQL会默认创建，但是这个主键如果更改代价较高，故建表时要考虑自增ID不能频繁update这点。

　　我们日常工作中，根据实际情况自行添加的索引都是辅助索引，辅助索引就是一个为了需找主键索引的二级索引，现在找到主键索引再通过主键索引找数据；

### 索引原则
参考：https://www.cnblogs.com/bestzhang/p/16202835.html  
索引的弊端   
1.当数据量很大的时候，索引也会很大(当然相比于源表来说，还是相当小的)，也需要存放在内存/硬盘中(通常存放在硬盘中)，占据一定的内存空间/物理空间。  

2.索引并不适用于所有情况：a.少量数据；b.频繁进行改动的字段，不适合做索引；c.很少使用的字段，不需要加索引；

3.索引会提高数据查询效率，但是会降低“增、删、改”的效率。当不使用索引的时候，我们进行数据的增删改，只需要操作源表即可，但是当我们添加索引后，不仅需要修改源表，也需要再次修改索引，
很麻烦。尽管是这样，添加索引还是很划算的，因为我们大多数使用的就是查询，“查询”对于程序的性能影响是很大的。

5）索引的优势
1.提高查询效率(降低了IO使用率)。当创建了索引后，查询次数减少了。

2.降低CPU使用率。比如说【…order by age desc】这样一个操作，当不加索引，会把源表加载到内存中做一个排序操作，极大的消耗了资源。但是使用了索引以后，第一索引本身就小一些，
第二索引本身就是排好序的，左边数据最小，右边数据最大。

避免索引失效的一些原则

① 复合索引需要注意的点   
复合索引，不要跨列或无序使用(最佳左前缀)   
复合索引，尽量使用全索引匹配，也就是说，你建立几个索引，就使用几个索引  
② 不要在索引上进行任何操作(计算、函数、类型转换)，否则索引失效  
③ 索引不能使用不等于（!= <>）或is null (is not null)，否则自身以及右侧所有全部失效(针对大多数情况)。复合索引中如果有>，则自身和右侧索引全部失效。  

针对不是复合索引的情况
```
explain select * from book where authorid != 1 and typeid =2 ;
explain select * from book where authorid != 1 and typeid !=2 ;
```
我们学习索引优化 ，是一个大部分情况适用的结论，但由于SQL优化器等原因 该结论不是100%正确。一般而言， 范围查询（> < in），之后的索引失效。

④ SQL优化，是一种概率层面的优化。至于是否实际使用了我们的优化，需要通过explain进行推测。  
⑤ 索引覆盖，百分之百没问题  
⑥ like尽量以“常量”开头，不要以’%'开头，否则索引失效  
```
explain select * from teacher where tname like "%x%" ;
explain select * from teacher  where tname like 'x%';
explain select tname from teacher  where tname like '%x%';
```
结论如下： like尽量不要使用类似"%x%"情况，但是可以使用"x%"情况。如果非使用 "%x%"情况，需要使用索引覆盖。

⑦ 尽量不要使用类型转换（显示、隐式），否则索引失效   
⑧ 尽量不要使用or，否则索引失效  

exists和in的优化  
如果主查询的数据集大，则使用in关键字，效率高。   
如果子查询的数据集大，则使用exist关键字,效率高。   

### 7，MERGE引擎
参考：https://www.cnblogs.com/manmanblogs/p/16354381.html   
建立MERGE表

```
CREATE TABLE `t` (
`id` int(10) unsigned NOT NULL AUTO_INCREMENT,
`log` varchar(45) NOT NULL,
PRIMARY KEY (`id`)
) ENGINE=MERGE UNION=(t1, t2) INSERT_METHOD=LAST;
```
3）直接删除一个子表会出现什么情况，正确删除的方式是怎样的？    
MERGE表会被破坏，正确方式是用alter table方式先将子表从MERGE表中去除，再删除子表。   
以第三节中的例子为例，执行如下操作  

```
alter table t ENGINE=MRG_MyISAM UNION=(t1) INSERT_METHOD=LAST;
```

MySQL中merge表存储引擎用法  
在Mysql数据库中，Merge表有点类似于视图。mysql的merge引擎类型允许你把许多结构相同的表合并为一个表。之后，你可以执行查询，从多个表返回的结果就像从一个表返回的结果一样。每一个合并的表必须有完全相同表的定义和结构。  

Mysql Merge表的优点：   
A. 分离静态的和动态的数据  
B. 利用结构接近的的数据来优化查询   
C. 查询时可以访问更少的数据  
D. 更容易维护大数据集  
E. 可以通过修改.mrg文件来修改Merge表，当然也可以用alter进行修改，修改后要通过FLUSH TABLES刷新表缓存，此法可以动态增加减少子表   

如果需要把日志记录不停的录入MySQL数据库，并且每天、每周或者每个月都创建一个 单一的表，而且要制作来自多个表的合计查询，MERGE表这时会非常有效。然而，这项功能有局限性。你只能合并MyISAM表而且必须严格遵守相同的表定 义的限制。虽然这看起来好像是一个大问题，但是，如果你使用另外一种表类型(例如InnoDB)，这种合并可能就不需要.  
下面定义如下几个表:  

基本表:
```
CREATE TABLE TEST_MERGE_1(
ID INT(5) NOT NULL,
VALUE VARCHAR(100) NOT NULL,
PRIMARY KEY(ID)
)TYPE=MyISAM;

CREATE TABLE TEST_MERGE_2(
ID INT(5) NOT NULL,
VALUE VARCHAR(100) NOT NULL,
PRIMARY KEY(ID))TYPE=MyISAM;

CREATE TABLE TEST_MERGE(
ID INT(5) NOT NULL,
VALUE VARCHAR(100) NOT NULL,
PRIMARY KEY(ID)
) TYPE=MRG_MyISAM INSERT_METHOD=LAST AUTO_INCREMENT=1 UNION=(TEST_MERGE_1,TEST_MERGE_2);
```
说明:
1. 此表结构必须与基本表完全一致，包括列名、顺序。UNION表必须同属一个DATABASE。
2. 此表类似于SQL中的union机制。
3. 基本表类型必须是MyISAM的。
4. 可以通过修改.mrg文件来修改MERGE表，每个基本表的名字占一行。注意：修改后要通过FLUSH TABLES刷新表缓存。
5. 对基本表的更改可以直接反映在此表上。
6. INSERT_METHOD的取值可以是： 0 不允许插入 FIRST 插入到UNION中的第一个表 LAST 插入到UNION中的最后一个表。(4.0之后可用)
7. 定义在它上面的约束没有任何作用，约束是由基本表控制的，例如两个基本表中存在着同样的一个Key值，那么在MERGE表中会有两个一样的Key值。

注意:
1.如果是通过修改.mrg文件的方式来修改MERGE表，那么一定要修改后要通过FLUSH TABLES刷新表缓存，否则修改不会生效。最近犯过一次这样的错误。
2.在数据量、查询量较大的情况下，不要试图使用Merge表来达到类似于Oracle的表分区的功能，会很影响性能。我的感觉是和union几乎等价。
3.查询结果及顺序与创建Merge表时联合表的顺序有关。
假设有这样两条个语句：
```
INSERT INTO TEST_MERGE_1(ID,VALUE) VALUES(1,'ciray');
INSERT INTO TEST_MERGE_2(ID,VALUE) VALUES(1,'blog.csdn.net/ciray');
```
然后，这个查询：
```
SELECT * FROM TEST_MERGE WHERE ID=1;
```
将 只会得到一条记录(1,'ciray')，并不是两条记录，也不会是(1,'blog.csdn.net/ciray')。
这是因为ID是 PRIMARY KEY，如果在第一个表中查询到记录，则不在后面的表中记录查。如果ID并没有定义唯一性约束，则这个查询会得到两条记录

### 8，多版本并发控制mvcc
基于mvcc（多版本并发控制）实现：可重复读、已提交读的事务控制，

mvcc 基于当前记录和undolog 获取数据事务链快照readview。

记录并维护系统当前活跃事务的ID(trx_id)(没有commit，当每个事务开启时，都会被分配一个ID, 这个ID是递增的，所以越新的事务，ID值越大)，
是系统中当前不应该被本事务看到的其他事务id列表。

Read View主要是用来做可见性判断的, 即当我们某个事务执行快照读的时候，对该记录创建一个Read View读视图，
把它比作条件用来判断当前事务能够看到哪个版本的数据，既可能是当前最新的数据，也有可能是该行记录的undo log里面的某个版本的数据。

redo log是InnoDB存储引擎层的日志，又称重做日志文件，用于记录事务操作的变化，记录的是数据修改之后的值，不管事务是否提交都会记录下来。
在实例和介质失败（media failure）时，redo log文件就能派上用场，如数据库掉电，InnoDB存储引擎会使用redo log恢复到掉电前的时刻，
以此来保证数据的完整性（持久性）。

binlog是属于MySQL Server层面的，又称为归档日志，属于逻辑日志，是以二进制的形式记录的是这个语句的原始逻辑，
依靠binlog是没有crash-safe能力的，可以通过binlog进行数据恢复、主从复制。

undo log主要用于记录数据被修改之前的日志，在表信息修改之前先会把数据拷贝到undo log里。当事务进行回滚时可以通过undo log
里的日志进行数据还原（原子性）。

Undo log 的用途
保证事务进行rollback时的原子性和一致性，当事务进行回滚的时候可以用undo log的数据进行恢复。
用于MVCC（Multi-Version Concurrency Control，即多版本并发控制，保障隔离性）快照读的数据，在MVCC多版本控制中，
通过读取undo log的历史版本数据可以实现不同事务版本号都拥有自己独立的快照数据版本。
mysql一致性有：undolog/redolog/mvcc共同来保证

设置隔离级别：
```
mysql> set session transaction isolation level read uncommitted;
```
查看隔离级别：
```
mysql> select @@tx_isolation;
```
已提交读：只会对查询出来的记录加锁。所以会产生幻读
重复读：会对索引范围记录加锁（不走索引时，会对表加锁）。所以禁止了幻读产生

### 9，查看执行计划 explain
语法：explain + SQL语句
eg：explain select * from tb;

explain中需要知道的几个“关键字”
id ：编号
select_type ：查询类型
table ：表
type ：类型
possible_keys ：预测用到的索引
key ：实际使用的索引
key_len ：实际使用索引的长度
ref ：表之间的引用
rows ：通过索引查询到的数据量
Extra ：额外的信息


### 10, mysql日志类型
MySQL中有以下日志文件，分别是：

　　1：重做日志（redo log）
　　2：回滚日志（undo log）
　　3：二进制日志（binlog）
　　4：错误日志（errorlog）
　　5：慢查询日志（slow query log）
　　6：一般查询日志（general log）
　　7：中继日志（relay log）。

其中重做日志和回滚日志与事务操作息息相关，二进制日志也与事务操作有一定的关系，这三种日志，对理解MySQL中的事务操作有着重要的意义。

### 11，mysql的锁相关问题
参考：https://blog.csdn.net/weixin_56738054/article/details/128790366
https://blog.csdn.net/universsky2015/article/details/127594646

①全局锁 
    全局锁的使用：
    如果想使用全局锁，那么需要用到下面这一条指令：
```
flush tables with read lock
```
执行之后，整个数据库就处于只读状态了，无论是执行对于数据的操作:insert、delete、update还是对于表结构的增删改查，都会被阻塞。
如果想要释放全局锁，就需要使用如下的语句:
```
unlock tables
```
   全局锁的应用场景：
    全局锁主要用于做全库逻辑备份。
    全局锁的缺点
       加上全局锁，意味着整个数据库处于只读状态了，如果此时仍然有许多的客户端对于这个数据库进行读取操作，那么会产生很大的业务停滞。
		要知道，在大厂的一些网络产品当中，每一秒都有数以百万甚至千万的访问量。这个时候，哪怕是服务器卡顿了短短的一两秒，都有可能造成非常大的损失的。

   比较高效的备份方式
       在可重复读的隔离级别下面，数据库的存储引擎是支持可重复读的隔离级别的，那么在备份数据库的时候，会先创建Read View，然后再Read View以及mvcc的支持下，数据的备

份期间，其他事物仍然可以对数据进行更新操作。

关于mvcc和Read View，都已经在这一篇文章当中提及到了。

MySQL事物以及事物的四大特性，隔离级别的简单介绍_mysql中指定事物的特征的语句是_革凡成圣211的博客-CSDN博客
https://blog.csdn.net/weixin_56738054/article/details/127857770?spm=1001.2014.3001.5501

但是，对于MyISAM这一种存储引擎，它不支持事物，因此，在备份数据的时候就一定要受用全局锁来处理了。

②表级锁
    在MySQL当中，里面的表级锁有下面这几种:表锁、元数据锁（MDL）、意向锁、AUTO-INC锁。
   接下来将分别介绍这几种锁
   (Ⅰ)表锁  
        如果想对于某一张表加锁，假如是t_student表加锁。
        可以使用到下面这两行命令（一种是读锁，另外一种是写锁）
        大致就是:lock table +表的名称 +read/write

//表级别的共享锁，也就是读锁；
```
lock tables t_student read;
```
//表级别的独占锁，也就是写锁；
```
lock tables t_stuent write;
```
  当某一个线程使用了两条指令之后，也就是lock tables t_student read之后，所有的线程
（包括执行第一条sql语句的线程）如果想要对这一个表当中的数据进行修改操作（包括增删改）都会阻塞等待。但是，如果单纯的select语句，不会进行阻塞等待。

   (Ⅱ)元数据锁（MDL）
       我们其实不需要显示地使用MDL，因为当我们对于数据库表进行操作的时候，会自动给这个表加上MDL:
       对一张表进行数据变更，也就是CRUD操作的时候，加的是MDL读锁；
		对一张表做结构变更的时候，加的是MDL写锁。

   MDL锁的设计初衷：
        为了防止在有线程对表的结构作修改的时候，其他线程对于这个表内容进行增删改查造成的影响。同时，也防止一个线程对于表的内容进行增删改查的时候，其他线程对于表的结构进行修改。

   MDL锁的工作场景:
        当有线程（假设是线程A）执行crud操作的时候，会对这一张表施加一个MDL读锁。
        如果此时其他线程（假设是线程B）想要更改表的结构，那么，它会申请MDL写锁，它将会被阻塞，直到线程A执行完毕，释放锁。
		当有线程对这个表的结构进行修改的时候，会对这个表加一个MDL写锁。此时如果有其他线程执行crud操作，那么它会申请一个MDL读锁，然后申请失败被阻塞，直到表的结构变更完成。

   MDL锁，是在什么时候进行释放的
   MDL锁，是在事物提交之后，才会释放的。这也就意味着，事物执行期间，MDL锁将会一直被占有，直到事物执行结束。

   如果有以下的场景:
        1.线程A启动了一个事物，执行过程当中，使用了一条查询的sql语句(select...)，当执行这个语句的时候，就先对这一个表加上了MDL读锁。但是，事物A一直没有提交
        2.线程B也执行相同的查询语句(select...),也会对这个表加一个MDL读锁。此时并不会发生阻塞，因为"读与读"之间不会发生冲突。
        3.接着，线程C执行了修改表的字段的任务，那么它就会加一个MDL写锁。由于MDL锁此时被占用着，因此，线程C无法获取到MDL写锁
        但是由于事物A一直不提交，就存在另外一个问题：此时如果这个表后面有更多的请求过来，那这个时候，对于这张表后续的select语句，都会被阻塞了，这个时候，数据库的线程很快就会饱满了。
       为什么写锁不释放，后续的读操作都会被阻塞
        因为，默认写锁的等级是比读锁高的，因此，如果写锁不释放，其他线程也无法获取到读锁。
        因此，在表创建好之后，并且有大量数据的时候，千万不要随随便便改动数据。
     (Ⅲ)Auto-INC锁
        我们在实际的开发当中，一般都会把表里面的主键字段设置为单调递增的。
        AUTO-INC是一种特殊的表机制，在执行一条新增的sql语句的时候，会加一个表级别的AUTO-INC锁。等插入完毕之后，这个Auto-INC锁会被释放掉。
        这样，当多个事物共同插入的时候，就会产生比较大的阻塞。
        因此，MySQL又提供了一种轻量级的锁来实现自增。
       innodb_autoinc_lock_mode（用来控制选用AUTO-INC锁还是轻量级锁）
        自5.1.2.22版本开始
innodb_autoinc_lock_mode对应的值	说明
0	采用Auto-INC锁，语句执行结束之后才释放
1（0与2的中间态）	
①对于普通insert语句，在申请一个自增过后的值就释放;
②对于insert...selectt这样的语句，需要等语句执行结束之后，整行数据插入完之后再释放

2	采用轻量级锁：给被修饰为单调递增的字段赋值一个自增过后的值，就释放锁
  (IV)意向锁
 ③行级锁(所有的锁，都是锁住索引)
   MySQL支持行级锁，MyIsm不支持行级别的锁。
   首先，需要了解一下共享锁（S锁）和独占锁（X锁）
   共享锁：读读共享，读写互斥
   独占锁：写写互斥，读写互斥
 以下是两种不同的select语句 
//对读取的记录加共享锁
```
select ... lock in share mode;
```
//对读取的记录加独占锁
```
select ... for update;
```
 以下是两种不同的锁之间的的互斥情况：
       需要注意的是:在同一个事物当中，即使两个sql语句各自持有不同类型的锁，也不会产生阻塞等待的情况。
       见不兼容的情况，一定是在不同的事物当中的。
  例如：
  ![image](../images/chapter_2/4.png)

 对于这一行数据:
 carId为2的这一行数据，a为2
但是在同一个事物当中:

执行第二次的时候，可以看到，输出了两个结果:

 说明此时第二个sql语句没有阻塞等待。

(Ⅰ)Record Lock：记录锁：针对某一条记录读取时候加的锁。
      记录锁也是有X锁和S锁的区别之分的。
      可以对某一条记录加上共享锁，也可以对某一条记录加上记录锁。
      当一个事物对一条记录加上S型记录锁之后，其他事物可以继续对这一行记录加S型记录锁。
      当一个事物对一条记录加上X型记录锁之后，其他事物不可以继续对这一行记录加上任何X型或者S型的任何记录锁。
      对于一张表，如果执行如下sql语句：
```
select * form table where id=1 for update
```
   事物会对表当中主键id为1的数据加上X型记录锁，如果其他事物对于这一条记录进行删除或者修改操作，就会被阻塞。
   如果其他事物执行insert，就会抛出一个异常：主键冲突异常。
   但是，当前事物，如果对于这一行记录进行crud操作，是允许的!!!!

select...for update是什么时候释放的:
select...for update是在事物开启的时候，加锁的。是在事物提交之后释放的。

(Ⅱ)Gap Lock：只存在于可重复读的隔离界别的间隙锁
假如一张表当中，有一个id范围为(3,5)的间隙锁，那么其他事物就无法插入4这一行数据。

此处使用的间隙，是属于当前读的方式来避免幻读的。

间隙锁之间是互相兼容的。即使一个X，另外一个也是X，不会发生锁冲突。 间隙锁是兼容的，它是为了防止幻读现象发生而特意设定的。

(Ⅲ)Next-key Lock：也被称为临建锁
是记录所+间隙锁的组合，锁定一个范围，并且包括记录本身。

在间隙锁当中，可以理解为范围都是开区间的。

在下图当中，临建锁的范围为(3,5]，那么也就意味着，如果一个事物持有范围为(3,5]的临建锁，那么其他的事物无法插入id为4的这一条记录，也无法修改id为5的这一条记录。

 对于临建锁来说，X型锁和X型锁是冲突的。

 比如一个事物持有了范围为(3,5]的临建锁，那么就需要考虑需要使用X型还是S型的锁。

 这个时候，相当于加了一个临建锁
```
select * from table where id>3 and id<=5 for update
```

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





































