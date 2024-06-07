### mysql timestamp类型字段的CURRENT_TIMESTAMP与ON UPDATE CURRENT_TIMESTAMP属性
timestamp有两个属性，分别是CURRENT_TIMESTAMP 和ON UPDATE CURRENT_TIMESTAMP两种，使用情况分别如下：  
1.CURRENT_TIMESTAMP   
当要向数据库执行insert操作时，如果有个timestamp字段属性设为   
CURRENT_TIMESTAMP，则无论这个字段有木有set值都插入当前系统时间 

2.ON UPDATE CURRENT_TIMESTAMP   
当执行update操作是，并且字段有ON UPDATE CURRENT_TIMESTAMP属性。则字段无论值有没有变化，他的值也会跟着更新为当前UPDATE操作时的时间。

TIMESTAMP的变体  
1.TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP    
在创建新记录和修改现有记录的时候都对这个数据列刷新

2.TIMESTAMP DEFAULT CURRENT_TIMESTAMP   
在创建新记录的时候把这个字段设置为当前时间，但以后修改时，不再刷新它

3.TIMESTAMP ON UPDATE CURRENT_TIMESTAMP   
在创建新记录的时候把这个字段设置为0，以后修改时刷新它 

4.TIMESTAMP DEFAULT ‘yyyy-mm-dd hh:mm:ss’ ON UPDATE CURRENT_TIMESTAMP    
在创建新记录的时候把这个字段设置为给定值，以后修改时刷新它

### 什么是索引? 索引是个什么样的数据结构呢?
索引是一种数据结构，可以帮助我们快速的进行数据的查找。

索引的数据结构和具体存储引擎的实现有关，在 MySQL 中使用较多的索引有 Hash 索引，B+ 树索引等，而我们经常使用的 InnoDB 存储引擎的默认索引实现为：B+ 树索引。

### 为什么使用索引？
通过创建唯一性索引，可以保证数据库表中每一行数据的唯一性。  
可以大大加快数据的检索速度，这也是创建索引的最主要的原因。   
帮助服务器避免排序和临时表。   
将随机IO变为顺序IO。   
可以加速表和表之间的连接，特别是在实现数据的参考完整性方面特别有意义。   

### Innodb为什么要用自增id作为主键？
如果表使用自增主键，那么每次插入新的记录，记录就会顺序添加到当前索引节点的后续位置，当一页写满，就会自动开辟一个新的页。

如果使用非自增主键（如果身份证号或学号等），由于每次插入主键的值近似于随机，因此每次新纪录都要被插到现有索引页得中间某个位置， 频繁的移动、分页操作造成了大量的碎片，得到了不够紧凑的索引结构，后续不得不通过OPTIMIZE TABLE（optimize table）来重建表并优化填充页面。

### Hash 索引和 B+ 树索引有什么区别或者说优劣呢?
首先要知道 Hash 索引和 B+ 树索引的底层实现原理：

hash 索引底层就是 hash 表，进行查找时，调用一次 hash 函数就可以获取到相应的键值，之后进行回表查询获得实际数据。B+ 树底层实现是多路平衡查找树。对于每一次的查询都是从根节点出发，查找到叶子节点方可以获得所查键值，然后根据查询判断是否需要回表查询数据。

那么可以看出他们有以下的不同：

hash 索引进行等值查询更快(一般情况下)，但是却无法进行范围查询。   
因为在 hash 索引中经过 hash 函数建立索引之后，索引的顺序与原顺序无法保持一致，不能支持范围查询。而 B+ 树的的所有节点皆遵循(左节点小于父节点，右节点大于父节点，多叉树也类似)，天然支持范围。

hash 索引不支持使用索引进行排序，原理同上。   

hash 索引不支持模糊查询以及多列索引的最左前缀匹配。原理也是因为 hash 函数的不可预测。

hash索引任何时候都避免不了回表查询数据,而B+树在符合某些条件(聚簇索引,覆盖索引等)的时候可以只通过索引完成查询    

hash 索引虽然在等值查询上较快，但是不稳定。性能不可预测，当某个键值存在大量重复的时候，发生 hash 碰撞，此时效率可能极差。而 B+ 树的查询效率比较稳定，对于所有的查询都是从根节点到叶子节点，且树的高度较低。

因此，在大多数情况下，直接选择 B+ 树索引可以获得稳定且较好的查询速度。而不需要使用 hash 索引。

### 什么是聚簇索引
聚簇索引就是按照每张表的 主键 构造一棵B+树，同时叶子节点中存放的就是整张表的行记录数据。

在 InnoDB 中，只有主键索引是聚簇索引，如果没有主键，则挑选一个唯一键建立聚簇索引。如果没有唯一键，则MySQL自动为InnoDB表生成一个隐含字段来建立聚簇索引，这个字段长度为6个字节，类型为长整形。

当查询使用聚簇索引时，在对应的叶子节点，可以获取到整行数据，因此不用再次进行回表查询。

### 索引有哪些优缺点？
索引的优点  
可以大大加快数据的检索速度，这也是创建索引的最主要的原因。  
通过使用索引，可以在查询的过程中，使用优化隐藏器，提高系统的性能。  

索引的缺点  
时间方面：创建索引和维护索引要耗费时间，具体地，当对表中的数据进行增加、删除和修改的时候，索引也要动态的维护，会降低增/改/删的执行效率；  
空间方面：索引需要占物理空间。

### MyISAM和InnoDB实现B+树索引方式的区别是什么？
MyISAM，B+Tree叶节点的data域存放的是数据记录的地址，在索引检索的时候，首先按照B+Tree搜索算法搜索索引，如果指定的key存在，则取出其data域的值，然后以data域的值为地址读取相应的数据记录，这被称为“非聚簇索引”

InnoDB，其数据文件本身就是索引文件，相比MyISAM，索引文件和数据文件是分离的，其表数据文件本身就是按B+Tree组织的一个索引结构，树的节点data域保存了完整的数据记录，这个索引的key是数据表的主键，因此InnoDB表数据文件本身就是主索引，这被称为“聚簇索引”或者聚集索引，而其余的索引都作为辅助索引，辅助索引的data域存储相应记录主键的值而不是地址，这也是和MyISAM不同的地方。

在根据主键索引搜索时，直接找到key所在的节点即可取出数据；根据辅助索引查找时，则需要先取出主键的值，再走一遍主索引。 因此，在设计表的时候，不建议使用过长的字段为主键，也不建议使用非单调的字段作为主键，这样会造成主索引频繁分裂。

总结：InnoDB 主键索引使用的是聚簇索引，MyISAM 不管是主键索引，还是二级索引使用的都是非聚簇索引。

### 覆盖索引是什么？
如果一个索引包含（或者说覆盖）所有需要查询的字段的值，我们就称 之为“覆盖索引”。

我们知道在InnoDB存储引 擎中，如果不是主键索引，叶子节点存储的是主键值。最终还是要“回表”，也就是要通过主键再查找一次,这样就 会比较慢。覆盖索引就是把要查询出的列和索引是对应的，不做回表操作！

### 非聚簇索引一定会回表查询吗?
不一定，这涉及到查询语句所要求的字段是否全部命中了索引，如果全部命中了索引，那么就不必再进行回表查询。

举个简单的例子，假设我们在员工表的年龄上建立了索引，那么当进行   
```select age from employee where age < 20```   
的查询时，在索引的叶子节点上，已经包含了age信息，不会再次进行回表查询。

### 联合索引是什么?为什么需要注意联合索引中的顺序?
MySQL 可以使用多个字段同时建立一个索引，叫做联合索引。在联合索引中，如果想要命中索引，需要按照建立索引时的字段顺序挨个使用，否则无法命中索引。

具体原因为：

MySQL 使用索引时需要索引有序，假设现在建立了"name,age,school"的联合索引，那么索引的排序为：先按照name排序，如果 name 相同，则按照 age 排序，如果 age 的值也相等，则按照 school 进行排序。

当进行查询时，此时索引仅仅按照 name 严格有序，因此必须首先使用 name 字段进行等值查询，之后对于匹配到的列而言，其按照 age 字段严格有序，此时可以使用 age 字段用做索引查找，以此类推。因此在建立联合索引的时候应该注意索引列的顺序，一般情况下，将查询需求频繁或者字段选择性高的列放在前面。此外可以根据特例的查询或者表结构进行单独的调整。

### 为什么Mysql用B+树做索引而不用B-树或红黑树、二叉树
主要原因：B+树只要遍历叶子节点就可以实现整棵树的遍历，而且在数据库中基于范围的查询是非常频繁的，而B树只能中序遍历所有节点，效率太低。

B-tree：  
B+树的磁盘读写代价更低：B+树的内部节点并没有指向关键字具体信息的指针，因此其内部节点相对B(B-)树更小，如果把所有同一内部节点的关键字存放在同一盘块中，那么盘块所能容纳的关键字数量也越多，一次性读入内存的需要查找的关键字也就越多，相对IO读写次数就降低了。  

由于B+树的数据都存储在叶子结点中，分支结点均为索引，方便扫库，只需要扫一遍叶子结点即可，但是B树因为其分支结点同样存储着数据，我们要找到具体的数据，需要进行一次中序遍历按序来扫，所以B+树更加适合在区间查询的情况，所以通常B+树用于数据库索引。

Hash：  
虽然可以快速定位，但是没有顺序，IO复杂度高；  
基于Hash表实现，只有Memory存储引擎显式支持哈希索引 ；  
适合等值查询，如=、in()、<=>，不支持范围查询 ；  
因为不是按照索引值顺序存储的，就不能像B+Tree索引一样利用索引完成排序 ；  
Hash索引在查询等值时非常快 ；  
因为Hash索引始终索引的所有列的全部内容，所以不支持部分索引列的匹配查找 ；   
如果有大量重复键值得情况下，哈希索引的效率会很低，因为存在哈希碰撞问题 。  
二叉树： 树的高度不均匀，不能自平衡，查找效率跟数据有关（树的高度），并且IO代价高。  

红黑树： 树的高度随着数据量增加而增加，IO代价高。


### 什么是事务?
事务是一系列的数据库操作，他们要符合 ACID 特性，事务是数据库应用的基本单位。MySQL 事务主要用于处理操作量大，复杂度高的数据。

### ACID是什么?可以详细说一下吗?
A=Atomicity：原子性，就是要么全部成功，要么全部失败。不可能只执行一部分操作。

C=Consistency：一致性，系统(数据库)总是从一个一致性的状态转移到另一个一致性的状态，不会存在中间状态。

I=Isolation：隔离性，通常来说：一个事务在完全提交之前，对其他事务是不可见的.注意前面的通常来说加了红色，意味着有例外情况。

D=Durability：持久性，一旦事务提交，那么就永远是这样子了，哪怕系统崩溃也不会影响到这个事务的结果。

### MySQL中为什么要有事务回滚机制？
而在 MySQL 中，恢复机制是通过回滚日志（undo log）实现的，所有事务进行的修改都会先记录到这个回滚日志中，然后在对数据库中的对应行进行写入。当事务已经被提交之后，就无法再次回滚了。

回滚日志作用：  
能够在发生错误或者用户执行 ROLLBACK 时提供回滚相关的信息
在整个系统发生崩溃、数据库进程直接被杀死后，当用户再次启动数据库进程时，还能够立刻通过查询回滚日志将之前未完成的事务进行回滚，这也就需要回滚日志必须先于数据持久化到磁盘上，是我们需要先写日志后写数据库的主要原因。

### 数据库并发事务会带来哪些问题？
数据库并发事务会带来 脏读、幻读、丢弃更改、不可重复读 这四个常见问题，其中：

脏读：A 事务读取到了 B 事务未提交的内容，但是之后B事务满足一致性等特性而做了回滚操作，那么读取事务得到的结果就是脏数据了。

幻读：A 事务读取了一个范围的内容，而同时 B 事务在此期间插入（删除）了一条数据。造成"幻觉"。

丢弃修改：两个写事务T1 T2同时对A=0进行递增操作，结果T2覆盖T1，导致最终结果是1 而不是2，事务被覆盖

不可重复读：当设置T2事务只能读取 T1 事务已经提交的部分，T2 读取一个数据，然后T1 对该数据做了修改。如果 T2 再次读取这个数据，此时读取的结果和第一次读取的结果不同。


### 怎么解决这些问题呢?MySQL 的事务隔离级别了解吗?
MySQL 的四种隔离级别如下：   
未提交读(READ UNCOMMITTED)：事务中发生了修改，即使没有提交，其他事务也是可见的，比如对于一个数A原来50修改为100，但是我还没有提交修改，另一个事务看到这个修改，而这个时候原事务发生了回滚，这时候A还是50，但是另一个事务看到的A是100.可能会导致脏读、幻读或不可重复读

已提交读(READ COMMITTED)：对于一个事务从开始直到提交之前，所做的任何修改是其他事务不可见的，举例就是对于一个数A原来是50，然后提交修改成100，这个时候另一个事务在A提交修改之前，读取的A是50，刚读取完，A就被修改成100，这个时候另一个事务再进行读取发现A就突然变成100了；可以阻止脏读，但是幻读或不可重复读仍有可能发生

可重复读(REPEATABLE READ)：就是对一个记录读取多次的记录是相同的，比如对于一个数A读取的话一直是A，前后两次读取的A是一致的；可以阻止脏读和不可重复读，但幻读仍有可能发生

可串行化(SERIALIZABLE)：在并发情况下，和串行化的读取的结果是一致的，没有什么不同，比如不会发生脏读和幻读；该级别可以防止脏读、不可重复读以及幻读

![image](../images/components/5.png)

### Innodb使用的是哪种隔离级别呢?
MySQL InnoDB 存储引擎的默认支持的隔离级别是 REPEATABLE-READ（可重复读）

原因：   
与 SQL 标准不同的地方在于InnoDB 存储引擎在 REPEATABLE-READ（可重读）事务隔离级别 下使用的是 Next-Key Lock 锁算法 ，因此可以避免幻读的产生，这与其他数据库系统(如 SQL Server)是不同的。

所以 说InnoDB 存储引擎的默认支持的隔离级别是 REPEATABLE-READ（可重读） 已经可以完全保证事务的隔离性要 求，即达到了 SQL标准的SERIALIZABLE(可串行化)隔离级别。

InnoDB 存储引擎在分布式事务 的情况下一般会用到SERIALIZABLE(可串行化)隔离级别。

### 不可重复读和幻读区别是什么？可以举个例子吗？
不可重复读的重点是修改，幻读的重点在于新增或者删除。

例1（同样的条件, 你读取过的数据, 再次读取出来发现值不一样了 ）：事务1中的A先生读取自己的工资为 1000的操作还没完成，事务2中的B先生就修改了A的工资为2000，导致A再读自己的工资时工资变为 2000；这就是不可重复读。

例2（同样的条件, 第1次和第2次读出来的记录数不一样 ）：假某工资单表中工资大于3000的有4人，事务1读取了所有工资大于3000的人，共查到4条记录，这时事务2 又插入了一条工资大于3000的记录，事务1再次读取时查到的记 录就变为了5条，这样就导致了幻读。

### MySQL 锁的分类
Mysql中锁的分类按照不同类型的划分可以分成不同的锁：

按照 锁的粒度 划分可以分成：  
行锁  
表锁  
页锁  

按照 使用的方式 划分可以分为：  
共享锁  
排它锁  

按照 思想 的划分：  
乐观锁  
悲观锁  

### 行级锁、表级锁、页级锁的描述与特点

行级锁：    
描述：行级锁是mysql中锁定粒度最细的一种锁。表示只针对当前操作的行进行加锁。行级锁能大大减少数据库操作的冲突，其加锁粒度最小，但加锁的开销也最大。行级锁分为共享锁和排他锁   

特点：开销大，加锁慢，会出现死锁。发生锁冲突的概率最低，并发度也最高。

表级锁：  
描述：表级锁是mysql中锁定粒度最大的一种锁，表示对当前操作的整张表加锁，它实现简单，资源消耗较少，被大部分mysql引擎支持。最常使用的MyISAM与InnoDB都支持表级锁定。表级锁定分为表共享读锁（共享锁）与表独占写锁（排他锁）  

特点： 开销小，加锁快，不会出现死锁。发生锁冲突的概率最高，并发度也最低。  
页级锁：  
描述：页级锁是 MySQL 中锁定粒度介于行级锁和表级锁中间的一种锁。表级锁速度快，但冲突多，行级冲突少，但速度慢。因此，采取了折衷的页级锁，一次锁定相邻的一组记录。BDB 支持页级锁。  

特点：开销和加锁时间界于表锁和行锁之间；会出现死锁；锁定粒度界于表锁和行锁之间，并发度一般。

### 共享锁 、 排他锁的描述
共享锁：   
描述：  
共享锁又称读锁，是读取操作创建的锁。其他用户可以并发读取数据，但任何事务都不能对数据进行修改（获取数据上的排他锁），直到已释放所有共享锁。  
如果事务T对数据A加上共享锁后，则其他事务只能对A再加共享锁，不能加排他锁。获准共享锁的事务只能读数据，不能修改数据。  

用法：  
`SELECT … LOCK IN SHARE MODE;`  
在查询语句后面增加LOCK IN SHARE MODE，MySQL 就会对查询结果中的每行都加共享锁，当没有其他线程对查询结果集中的任何一行使用排他锁时，可以成功申请共享锁，否则会被阻塞。其他线程也可以读取使用了共享锁的表，而且这些线程读取的是同一个版本的数据。  

排他锁：  
描述：  
排他锁又称写锁、独占锁，如果事务T对数据A加上排他锁后，则其他事务不能再对A加任何类型的封锁。获准排他锁的事务既能读数据，又能修改数据。  
用法：
`SELECT … FOR UPDATE;`
在查询语句后面增加FOR UPDATE，MySQL 就会对查询结果中的每行都加排他锁，当没有其他线程对查询结果集中的任何一行使用排他锁时，可以成功申请排他锁，否则会被阻塞。  
用上面的例子来说就是用户的行为有两种,一种是来看房,多个用户一起看房是可以接受的. 一种是真正的入住一晚,在这期间,无论是想入住的还是想看房的都不可以.  

### 悲观锁与乐观锁
乐观锁(Optimistic Lock)：假设不会发生并发冲突，只在提交操作时检查是否违反数据完整性。 乐观锁不能解决脏读的问题。  
乐观锁, 顾名思义，就是很乐观，每次去拿数据的时候都认为别人不会修改，所以不会上锁，但是在更新的时候会判断一下在此期间别人有没有去更新这个数据，可以使用版本号等机制。乐观锁适用于多读的应用类型，这样可以提高吞吐量，像数据库如果提供类似于write_condition机制的其实都是提供的乐观锁。

悲观锁(Pessimistic Lock)：假定会发生并发冲突，屏蔽一切可能违反数据完整性的操作。  
悲观锁，顾名思义，就是很悲观，每次去拿数据的时候都认为别人会修改，所以每次在拿数据的时候都会上锁，这样别人想拿这个数据就会block直到它拿到锁。传统的关系型数据库里边就用到了很多这种锁机制，比如行锁，表锁等，读锁，写锁等，都是在做操作之前先上锁。

### 数据库悲观锁和乐观锁的原理和应用场景分别有什么？
悲观锁，先获取锁，再进行业务操作，一般就是利用类似 `SELECT … FOR UPDATE` 这样的语句，对数据加锁，避免其他事务意外修改数据。  
当数据库执行`SELECT … FOR UPDATE`时会获取被select中的数据行的行锁，`select for update`获取的行锁会在当前事务结束时自动释放，因此必须在事务中使用。

乐观锁，先进行业务操作，只在最后实际更新数据时进行检查数据是否被更新过。Java 并发包中的 AtomicFieldUpdater 类似，也是利用 CAS 机制，并不会对数据加锁，而是通过对比数据的时间戳或者版本号，来实现乐观锁需要的版本判断。

### MySQL常用存储引擎的锁机制？
MyISAM和MEMORY采用表级锁(table-level locking)  
BDB采用页面锁(page-level locking)或表级锁，默认为页面锁  
InnoDB支持行级锁(row-level locking)和表级锁,默认为行级锁  

### InnoDB 存储引擎有几种锁算法？
Record Lock — 单个行记录上的锁；  
Gap Lock — 间隙锁，锁定一个范围，不包括记录本身；  
Next-Key Lock — 锁定一个范围，包括记录本身。  

### 什么是死锁？
是指二个或者二个以上的进程在执行时候，因为争夺资源造成相互等待的现象，进程一直处于等待中，无法得到释放，这种状态就叫做死锁。

### 死锁出现的案列？
批量入库，存在则更新，不存在则插入，
`insert into tab(xx,xx) on duplicate key update xx='xx'。`  

### 如何处理死锁？
通过innodblockwait_timeout来设置超时时间，一直等待直到超时
发起死锁检测，发现死锁之后，主动回滚死锁中的事务，不需要其他事务继续

### 如何避免死锁？
为了在单个innodb表上执行多个并发写入操作时避免死锁，可以在事务开始时，通过为预期要修改行，使用select …for update语句来获取必要的锁，即使这些行的更改语句是在之后才执行的

在事务中，如果要更新记录，应该直接申请足够级别的锁，即排他锁，而不应先申请共享锁，更新时在申请排他锁。因为这时候当用户在申请排他锁时，其他事务可能又已经获得了相同记录的共享锁

如果事务需要修改或锁定多个表，则应在每个事务中以相同的顺序使用加锁语句。在应用中，如果不同的程序会并发获取多个表，应尽量约定以相同的顺序来访问表，这样可以大大降低产生死锁的机会

通过 `select …lock in share mode `获取行的读锁后，如果当前事务在需要对该记录进行更新操作，则很有可能造成死锁改变事务隔离级别

### Innodb默认是如何对待死锁的？
innodb默认是使用设置死锁时间来让死锁超时的策略，默认innodblockwait_timeout设置的时长是50s

### 如何开启死锁检测？
设置innodbdeadlockdetect设置为on可以主动检测死锁，在innodb中这个值默认就是on开启的状态

### 什么是全局锁？它的应用场景有哪些？
全局锁就是对整个数据库实例加锁，它的典型使用场景就是做全库逻辑备份，这个命令可以使用整个库处于只读状态，使用该命令之后，数据更新语句，数据定义语句，更新类事务的提交语句等操作都会被阻塞。

### 使用全局锁会导致的问题？
如果在主库备份，在备份期间不能更新，业务停止，所以更新业务会处于等待状态  
如果在从库备份，在备份期间不能执行主库同步的binlog，导致主从延迟  

### 优化锁方面你有什么建议？
尽量使用较低的隔离级别。  
精心设计索引， 并尽量使用索引访问数据， 使加锁更精确， 从而减少锁冲突的机会。  
选择合理的事务大小，小事务发生锁冲突的几率也更小。  
给记录集显示加锁时，最好一次性请求足够级别的锁。比如要修改数据的话，最好直接申请排他锁，而不是先申请共享锁，修改时再请求排他锁，这样容易产生死锁。  
不同的程序访问一组表时，应尽量约定以相同的顺序访问各表，对一个表而言，尽可能以固定的顺序存取表中的行。这样可以大大减少死锁的机会。  
尽量用相等条件访问数据，这样可以避免间隙锁对并发插入的影响。  
不要申请超过实际需要的锁级别。  
除非必须，查询时不要显示加锁。 MySQL 的 MVCC 可以实现事务中的查询不用加锁，优化事务性能；MVCC 只在 COMMITTED READ（读提交）和 REPEATABLE READ（可重复读）两种隔离级别下工作。
对于一些特定的事务，可以使用表锁来提高处理速度或减少死锁的可能。


### InnoDB 和 MyISAM 有什么区别?
InnoDB  
是 MySQL 默认的事务型存储引擎，只有在需要它不支持的特性时，才考虑使用其它存储引擎。   
实现了四个标准的隔离级别，默认级别是可重复读(REPEATABLE READ)。在可重复读隔离级别下，通过多版本并发控制(MVCC)+ 间隙锁(Next-Key Locking)防止幻影读。  
主索引是聚簇索引，在索引中保存了数据，从而避免直接读取磁盘，因此对查询性能有很大的提升。  
内部做了很多优化，包括从磁盘读取数据时采用的可预测性读、能够加快读操作并且自动创建的自适应哈希索引、能够加速插入操作的插入缓冲区等。  
支持真正的在线热备份。其它存储引擎不支持在线热备份，要获取一致性视图需要停止对所有表的写入，而在读写混合场景中，停止写入可能也意味着停止读取。  

MyISAM  
设计简单，数据以紧密格式存储。对于只读数据，或者表比较小、可以容忍修复操作，则依然可以使用它。  
提供了大量的特性，包括压缩表、空间数据索引等。  
不支持事务。  
不支持行级锁，只能对整张表加锁，读取时会对需要读到的所有表加共享锁，写入时则对表加排它锁。但在表有读取操作的同时，也可以往表中插入新的记录，这被称为并发插入(CONCURRENT INSERT)。  

总结：
InnoDB 支持事物，而 MyISAM 不支持事物  
InnoDB 支持行级锁，表锁，而 MyISAM 支持表级锁  
InnoDB 支持 MVCC，而 MyISAM 不支持  
InnoDB 支持外键，而 MyISAM 不支持  
InnoDB5.7之前不支持全文索引，而 MyISAM 支持  
InnoDB必须有主键，没有指定会默认生成一个隐藏列作为主键，而MyISAM可以没有  

### 说一下MySQL是如何执行一条SQL的？具体步骤有哪些？
Server层按顺序执行sql的步骤为：
```
1.客户端请求->
2.连接器（验证用户身份，给予权限） ->
3.查询缓存（存在缓存则直接返回，不存在则执行后续操作）->
4.分析器（对SQL进行词法分析和语法分析操作） ->
5.优化器（主要对执行的sql优化选择最优的执行方案方法） ->
6.执行器（执行时会先看用户是否有执行权限，有才去使用这个引擎提供的接口）->
7.去引擎层获取数据返回（如果开启查询缓存则会缓存查询结果）

简单概括：

连接器：管理连接、权限验证；
查询缓存：命中缓存则直接返回结果；
分析器：对SQL进行词法分析、语法分析；（判断查询的SQL字段是否存在也是在这步）
优化器：执行计划生成、选择索引；
执行器：操作引擎、返回结果；
存储引擎：存储数据、提供读写接口。
```

### SQL 的执行顺序？
```
SELECT DISTINCT
    < select_list >
FROM
    < left_table > < join_type >
JOIN < right_table > ON < join_condition >
WHERE
    < where_condition >
GROUP BY
    < group_by_list >
HAVING
    < having_condition >
ORDER BY
    < order_by_condition >
LIMIT < limit_number >
```
它的执行顺序你知道吗？这道题就给你一个回答。
FROM 连接  
首先，对 SELECT 语句执行查询时，对FROM 关键字两边的表执行连接，会形成笛卡尔积，这时候会产生一个虚表VT1(virtual table)

ON 过滤   
然后对 FROM 连接的结果进行 ON 筛选，创建 VT2，把符合记录的条件存在 VT2 中。

JOIN 连接  
第三步，如果是 OUTER JOIN(left join、right join) ，那么这一步就将添加外部行，如果是 left join 就把 ON 过滤条件的左表添加进来，如果是 right join ，就把右表添加进来，从而生成新的虚拟表 VT3。

WHERE 过滤   
第四步，是执行 WHERE 过滤器，对上一步生产的虚拟表引用 WHERE 筛选，生成虚拟表 VT4。

GROUP BY  
根据 group by 字句中的列，会对 VT4 中的记录进行分组操作，产生虚拟机表 VT5。果应用了group by，那么后面的所有步骤都只能得到的 VT5 的列或者是聚合函数（count、sum、avg等）。

HAVING  
紧跟着 GROUP BY 字句后面的是 HAVING，使用 HAVING 过滤，会把符合条件的放在 VT6

SELECT  
第七步才会执行 SELECT 语句，将 VT6 中的结果按照 SELECT 进行刷选，生成 VT7

DISTINCT  
在第八步中，会对 TV7 生成的记录进行去重操作，生成 VT8。事实上如果应用了 group by 子句那么 distinct 是多余的，原因同样在于，分组的时候是将列中唯一的值分成一组，同时只为每一组返回一行记录，那么所以的记录都将是不相同的。

ORDER BY  
应用 order by 子句。按照 order_by_condition 排序 VT8，此时返回的一个游标，而不是虚拟表。sql 是基于集合的理论的，集合不会预先对他的行排序，它只是成员的逻辑集合，成员的顺序是无关紧要的。  

SQL 语句执行的过程如下：
![image](../images/components/6.png)


### 简述触发器、函数、视图、存储过程？
触发器：使用触发器可以定制用户对表进行【增、删、改】操作时前后的行为,触发器无法由用户直接调用，而知由于对表的【增/删/改】操作被动引发的  
函数：是MySQL数据库提供的内部函数(当然也可以自定义函数)。这些内部函数可以帮助用户更加方便-的处理表中的数据  
视图：视图是虚拟表或逻辑表，它被定义为具有连接的SQL SELECT查询语句。  
存储过程：存储过程是存储在数据库目录中的一坨的声明性SQL语句，数据库中的一个重要对象,有效提高了程序的性能  

### 听说过视图吗？那游标呢？
视图是一种虚拟的表，通常是有一个表或者多个表的行或列的子集，具有和物理表相同的功能 游标是对查询出来的结果集作为一个单元来有效的处理。

一般不使用游标，但是需要逐条处理数据的时候，游标显得十分重要。

### 视图的作用是什么？可以更改吗？
视图是虚拟的表，与包含数据的表不一样，视图只包含使用时动态检索数据的查询；不包含任何列或数据。使用视图可以简化复杂的 sql 操作，隐藏具体的细节，保护数据；视图创建后，可以使用与表相同的方式利用它们。

视图不能被索引，也不能有关联的触发器或默认值，如果视图本身内有order by 则对视图再次order by将被覆盖。

创建视图：
`create view xxx as xxxx`

对于某些视图比如未使用联结子查询分组聚集函数Distinct Union等，是可以对其更新的，对视图的更新将对基表进行更新；但是视图主要用于简化检索，保护数据，并不用于更新，而且大部分视图都不可以更新。

### 为什么要尽量设定一个主键?
主键是数据库确保数据行在整张表唯一性的保障,即使业务上本张表没有主键,也建议添加一个自增长的 ID 列作为主键.设定了主键之后,在后续的删改查的时候可能更加快速以及确保操作数据范围安全。

### 主键使用自增 ID 还是 UUID?
推荐使用自增ID，不要使用 UUID。

因为在 InnoDB存储引擎中,主键索引是作为聚簇索引存在的,也就是说,主键索引的B+树叶子节点上存储了主键索引以及全部的数据(按照顺序),如果主键索引是自增ID,那么只需要不断向后排列即可,如果是UUID,由于到来的ID与原来的大小不确定,会造成非常多的数据插入,数据移动,然后导致产生很多的内存碎片,进而造成插入性能的下降.

总之，在数据量大一些的情况下，用自增主键性能会好一些。  
图片来源于《高性能MySQL》: 其中默认后缀为使用自增ID,_uuid为使用 UUID为主键的测试，测试了插入 100w 行和 300w 行的性能。

### 字段为什么要求定义为not null?
null 值会占用更多的字节，且会在程序中造成很多与预期不符的情况。

### 如果要存储用户的密码散列,应该使用什么字段进行存储?
密码散列，用户身份证号等固定长度的字符串应该使用 char 而不是 varchar 来存储，这样可以节省空间且提高检索效率。

### 说一说Drop、Delete与Truncate的共同点和区别?
Drop直接删掉表;  
Truncate删除表中数据，再插入时自增长id又从1开始 ;  
Delete删除表中数据，可以加where字句。  

### 数据库中的主键、超键、候选键、外键是什么？
超键：在关系中能唯一标识元组的属性集称为关系模式的超键  
候选键：不含有多余属性的超键称为候选键。也就是在候选键中，若再删除属性，就不是键了！  
主键：用户选作元组标识的一个候选键程序主键  
外键：如果关系模式R中属性K是其它模式的主键，那么k在模式R中称为外键。   



### 如果让你做分库与分表的设计，简单说说你会怎么做？
分库分表方案:

水平分库：以字段为依据，按照一定策略（hash、range等），将一个库中的数据拆分到多个库中。  
水平分表：以字段为依据，按照一定策略（hash、range等），将一个表中的数据拆分到多个表中。  
垂直分库：以表为依据，按照业务归属不同，将不同的表拆分到不同的库中。  
垂直分表：以字段为依据，按照字段的活跃性，将表中字段拆到不同的表（主表和扩展表）中。   

常用的分库分表中间件：  
sharding-jdbc  
Mycat  

分库分表可能遇到的问题：

事务问题：需要用分布式事务  
跨节点Join的问题：解决这一问题可以分两次查询实现  
跨节点的count,order by,group by以及聚合函数问题：分别在各个节点上得到结果后在应用程序端进行合并。  
数据迁移，容量规划，扩容等问题  
ID问题：数据库被切分后，不能再依赖数据库自身的主键生成机制，最简单可以考虑UUID  
跨分片的排序分页问题  


### sql中null与空值的区别
1.占用空间区别：空值(’’)的长度是0，是不占用空间的；而的NULL长度是NULL，是占用空间的  
2.插入/查询方式区别：NULL值查询使用is null/is not null查询，而空值(’’)可以使用=或者!=、<、>等算术运算符。  
3.COUNT 和 IFNULL函数：使用 COUNT(字段) 统计会过滤掉 NULL 值，但是不会过滤掉空值。  
4.索引字段说明：在有NULL值的字段上使用常用的索引，如普通索引、复合索引、全文索引等不会使索引失效。在官网查看在空间索引的情况下，说明了 索引列必须为NOT NULL。  


### mysql横向和纵向合并sql数据用于展示
使用 UNION 纵向合并两个sql的结果
```
SELECT DISTINCT(departments) as departments,SUM(final_price) as
        finalPrice,count(*) as orderCount
        FROM phc_order
GROUP BY departments
UNION
SELECT '总计' ,SUM(final_price) as
        finalPrice,count(*) as orderCount
        FROM phc_order
```
！注意如果上下sql的结果列数要一致不然就会出错
```
departments	finalPrice	orderCount	 
儿科	0.53	69
妇科二	0.61	28
心外科	0.71	64
普外二科	0.43	34
泌尿外二科	0.23	10
烧伤科	0.19	23
科室1	14.06	17
肾血液科	0.07	8
脑血管中心	1.50	39
总计	18.33	292
```

使用 JOIN 横向合并两个sql的结果
```
SELECT A.*, B.*
FROM 
  (SELECT SUM(final_price) as finalPrice,count(*) as orderCount FROM phc_order) as A
  JOIN
  (SELECT SUM(final_price) as finalPrice5,count(*) as orderCount5 FROM phc_order
WHERE order_status = 5) as B
```
 
注意
```
finalPrice	orderCount	finalPrice5	orderCount5	 
18.33	292	2.21	22
```

### 快递导出导入海量数据
快速出sql
```
SELECT true_name,area_info,address,tel_phone,mob_phone FROM shopnc_address into outfile 'd:/zx.xls'
```
在配置文件加入，并重启
```
secure-file-priv=d:/
```

windows本地测试结果
```
SELECT * FROM data_international into outfile 'd:/zx.xls';
受影响的行: 436593
时间: 0.523s

TRUNCATE TABLE data_international;

LOAD DATA INFILE 'd:/zx.xls' INTO TABLE data_international;
受影响的行: 436593
时间: 2.453s

导出导入速度还挺快的

 
SELECT fields INTO OUTFILE 'file_name'
    [{FIELDS | COLUMNS}                     字段
        [TERMINATED BY 'string']                字段之间分隔符号
        [[OPTIONALLY] ENCLOSED BY 'char']       字段被包含在char中间
        [ESCAPED BY 'char']                     忽略字段里出现的char
    ]
    [LINES
        [STARTING BY 'string']              忽略开头是string的行
        [TERMINATED BY 'string']            行分隔符
    ]
FROM test_table;
　　

LOAD DATA [LOW_PRIORITY | CONCURRENT] [LOCAL] INFILE 'file_name'
    [REPLACE | IGNORE]                      遇到重复的时候处理方法，替换或者是忽略
    INTO TABLE tbl_name                     导入数据的目的表名
    [PARTITION (partition_name,...)]        分区选择
    [CHARACTER SET charset_name]            字符集
    [{FIELDS | COLUMNS}                     字段
        [TERMINATED BY 'string']                字段之间分隔符号
        [[OPTIONALLY] ENCLOSED BY 'char']       字段被包含在char中间
        [ESCAPED BY 'char']                     忽略字段里出现的char
    ]
    [LINES
        [STARTING BY 'string']              忽略开头是string的行
        [TERMINATED BY 'string']            行分隔符
    ]
    [IGNORE number {LINES | ROWS}]          忽略行/列
    [(col_name_or_user_var,...)]            目的表的表字段名或者用户变量名
    [SET col_name = expr,...]               设置表字段值
```


### xtrabackup实现原理
在InnoDB内部会维护一个redo日志文件，我们也可以叫做事务日志文件。事务日志会存储每一个InnoDB表数据的记录修改。当InnoDB启动时，InnoDB会检查数据文件和事务日志，并执行两个步骤：它应用（前滚）已经提交的事务日志到数据文件，并将修改过但没有提交的数据进行回滚操作


### 事务的隔离级别有哪些？MySQL的默认隔离级别是什么？

读未提交（Read Uncommitted）  
读已提交（Read Committed）  
可重复读（Repeatable Read）  
串行化（Serializable）  

Mysql默认的事务隔离级别是可重复读(Repeatable Read)

什么是幻读，脏读，不可重复读呢？   
事务A、B交替执行，事务A被事务B干扰到了，因为事务A读取到事务B未提交的数据，这就是脏读。  
在一个事务范围内，两个相同的查询，读取同一条记录，却返回了不同的数据，这就是不可重复读。  
事务A查询一个范围的结果集，另一个并发事务B往这个范围中插入/删除了数据，并静悄悄地提交，然后事务A再次查询相同的范围，两次读取得到的结果集不一样了，这就是幻读。

### MySQL数据库cpu飙升的话，要怎么处理呢？

排查过程：  
（1）使用top 命令观察，确定是mysqld导致还是其他原因。  
（2）如果是mysqld导致的，show processlist，查看session情况，确定是不是有消耗资源的sql在运行。  
（3）找出消耗高的 sql，看看执行计划是否准确， 索引是否缺失，数据量是否太大。

处理：  
（1）kill 掉这些线程(同时观察 cpu 使用率是否下降)
（2）进行相应的调整(比如说加索引、改 sql、改内存参数) 
（3）重新跑这些 SQL。

其他情况：  
也有可能是每个 sql 消耗资源并不多，但是突然之间，有大量的 session 连进来导致 cpu 飙升，这种情况就需要跟应用一起来分析为何连接数会激增，再做出相应的调整，比如说限制连接数等

### MySQL常见的函数？
```
聚合函数：avg,min,max,count,sum,
字符串处理函数：
合并字符串函数：concat(str1,str2,str3…)
比较字符串大小函数：strcmp(str1,str2)
获取字符串字节数函数：length(str)
获取字符串字符数函数：char_length(str)
字母大小写转换函数：大写：upper(x),ucase(x)；小写lower(x),lcase(x)
处理数值的函数:
绝对值函数：abs(x)
向上取整函数：ceil(x)
向下取整函数:floor(x)
取模函数：mod(x,y)
随机数函数：rand()
四舍五入函数：round(x,y)
数值截取函数：truncate(x,y)
用于处理时间日期的函数:
获取当前日期：curdate()，current_date()
获取当前时间：curtime()，current_time()
获取当前日期时间：now()
从日期中选择出月份数：month(date),monthname(date)
从日期中选择出周数：week(date)
从日期中选择出周数：year(date)
从时间中选择出小时数：hour(time)
从时间中选择出分钟数：minute(time)
从时间中选择出今天是周几：weekday(date),dayname(date)
```

### 列举创建索引但是无法命中索引的8种情况。
1、查询条件中有or、not in、not exist等  
2、小表查询  
3、like查询是以%开头  
4、如果列类型是字符串，那一定要在条件中将数据使用引号引用起来,否则不使用索引  
5、没有使用索引字段查询  
6、对索引列进行运算，需要建立函数索引  
7、单独引用联合索引中的非第一位置的索引  
8、没有查询条件  

### 如何开启慢日志查询？
参数说明：
slow_query_log： 慢查询开启状态  
slow_query_log_file：慢查询日志存放的位置（这个目录需要MySQL的运行帐号的可写权限，一般设置为MySQL的数据存放目录）  
long_query_time：查询超过多少秒才记录  

开启慢日志查询方法一：全局变量设置    
1、将 slow_query_log 全局变量设置为“ON”状态。   
指令示例：mysql> set global   slow_query_log='ON';    
2、设置慢查询日志存放的位置：  
mysql> set global slow_query_log_file='/usr/local/mysql/data/slow.log';    
3、查询超过1秒就记录：  
mysql> set global long_query_time=1;

开启慢日志查询方法二： 配置文件设置
```
修改配置文件my.cnf，在[mysqld]下的下方加入：
[mysqld]
slow_query_log = ON
slow_query_log_file = /usr/local/mysql/data/slow.log
long_query_time = 1    
```
修改完参数后重启数据库服务就可以了

### left join、right join以及inner join的区别
left join 左关联，主表在左边，右边为从表。如果左侧的主表中没有关联字段，会用null 填满  
right join 右关联 主表在右边和letf join相反  
inner join 内关联只会显示主表和从表相关联的字段，不会出现null  

### 说一说Drop、Delete与Truncate的共同点和区别
第一种回答  
Drop、Delete、Truncate都表示删除，但是三者有一些差别：

Delete用来删除表的全部或者一部分数据行，执行Delete之后，用户需要提交(commmit)或者回滚(rollback)来执行删除或者撤销删除，会触发这个表上所有的delete触发器。

Truncate删除表中的所有数据，这个操作不能回滚，也不会触发这个表上的触发器，TRUNCATE比Delete更快，占用的空间更小。

Drop命令从数据库中删除表，所有的数据行，索引和权限也会被删除，所有的DML触发器也不会被触发，这个命令也不能回滚。

因此，在不再需要一张表的时候，用Drop；在想删除部分数据行时候，用Delete；在保留表而删除所有数据的时候用Truncate。

第二种回答  

Drop直接删掉表;  
Truncate删除表中数据，再插入时自增长id又从1开始 ;  
Delete删除表中数据，可以加where字句。  

具体解析
```
DELETE语句执行删除的过程是每次从表中删除一行，并且同时将该行的删除操作作为事务记录在日志中保存以便进行进行回滚操作。   
TRUNCATE TABLE 则一次性地从表中删除所有的数据并不把单独的删除操作记录记入日志保存，删除行是不能恢复的。并且在删除的过程中不会激活与表有关的删除触发器。  
执行速度快。  

表和索引所占空间。当表被TRUNCATE 后，这个表和索引所占用的空间会恢复到初始大小，而DELETE操作不会减少表或索引所占用的空间。  
drop语句将表所占用的空间全释放掉。 

一般而言，drop > truncate > delete  

应用范围。TRUNCATE 只能对TABLE；
DELETE可以是table和view
TRUNCATE 和DELETE只删除数据，而DROP则删除整个表（结构和数据）。

truncate与不带where的delete ：只删除数据，而不删除表的结构（定义）drop语句将删除表的结构被依赖的约束（constrain),触发器（trigger)索引（index);  
依赖于该表的存储过程/函数将被保留，但其状态会变为：invalid。

delete语句为DML（Data Manipulation Language),这个操作会被放到 rollback segment中,事务提交后才生效。如果有相应的 tigger,执行的时候将被触发。  
truncate、drop是DDL（Data Define Language),操作立即生效，原数据不放到 rollback segment中，不能回滚

在没有备份情况下，谨慎使用 drop 与 truncate。要删除部分数据行采用delete且注意结合where来约束影响范围。  
回滚段要足够大。要删除表用drop;若想保留表而将表中数据删除，如果与事务无关，用truncate即可实现。如果和事务有关，或老是想触发trigger,还是用delete。

Truncate table 表名 速度快,而且效率高,因为: truncate table 在功能上与不带 WHERE 子句的 DELETE 语句相同：二者均删除表中的全部行。  
但 TRUNCATE TABLE 比 DELETE 速度快，且使用的系统和事务日志资源少。DELETE 语句每次删除一行，并在事务日志中为所删除的每行记录一项。  
TRUNCATE TABLE 通过释放存储表数据所用的数据页来删除数据，并且只在事务日志中记录页的释放。  

TRUNCATE TABLE 删除表中的所有行，但表结构及其列、约束、索引等保持不变。新行标识所用的计数值重置为该列的种子。  
如果想保留标识计数值，请改用 DELETE。如果要删除表定义及其数据，请使用 DROP TABLE 语句。

对于由 FOREIGN KEY 约束引用的表，不能使用 TRUNCATE TABLE，而应使用不带 WHERE 子句的 DELETE 语句。由于 TRUNCATE TABLE 不记录在日志中，所以它不能激活触发器。
```

### MySQL索引主要使用的两种数据结构是什么？
哈希索引，对于哈希索引来说，底层的数据结构肯定是哈希表，因此在绝大多数需求为单条记录查询的时候，可以选择哈希索引，查询性能最快；其余大部分场景，建议选择BTree索引

BTree索引，Mysql的BTree索引使用的是B树中的B+Tree，BTREE索引就是一种将索引值按一定的算法，存入一个树形的数据结构中（二叉树），每次查询都是从树的入口root开始，依次遍历node，获取leaf。

但对于主要的两种存储引擎（MyISAM和InnoDB）的实现方式是不同的。

### MySQL中exists和in的区别
1. EXISTS:
- EXISTS是一个谓词，用于检查子查询中是否存在结果。
- 当子查询返回至少一行时，EXISTS返回TRUE，否则返回FALSE。
- 通常与子查询结合使用，用于在主查询中检查子查询的结果是否存在。

示例：
```sql
SELECT column1
FROM table1
WHERE EXISTS (SELECT column2 FROM table2 WHERE table1.id = table2.id);
```

2. IN:
- IN操作符用于比较一个表达式与一组值中的任何一个值是否相等。
- 当表达式与给定的值列表中的任何一个值相等时，IN操作符返回TRUE，否则返回FALSE。
- 通常用于筛选满足特定条件的行。

示例：
```sql
SELECT column1
FROM table1
WHERE column2 IN (value1, value2, value3);
```

总的来说，EXISTS用于检查子查询的结果是否存在，而IN用于比较表达式与一组值中的任何一个值是否相等。两者在用途和语法上略有不同。

如果主查询的数据集大，则使用in关键字，效率高。   
如果子查询的数据集大，则使用exist关键字,效率高。  

### 你是否做过主从一致性校验，如果有，怎么做的，如果没有，你打算怎么做？
主从一致性校验有多种工具 例如checksum、mysqldiff、pt-table-checksum等

### 开放性问题：大表深度分页
一个6亿的表a，一个3亿的表b，通过外间tid关联，你如何最快的查询出满足条件的第50000到第50200中的这200条数据记录。

1、如果A表TID是自增长,并且是连续的,B表的ID为索引
`select * from a,b where a.tid = b.id and a.tid>500000 limit 200;`

2、如果A表的TID不是连续的,那么就需要使用覆盖索引.TID要么是主键,要么是辅助索引,B表ID也需要有索引。
`select * from b , (select tid from a limit 50000,200) a where b.id = a .tid;`


### 什么是存储过程？有哪些优缺点？
存储过程是一些预编译的SQL语句。

1、更加直白的理解：存储过程可以说是一个记录集，它是由一些T-SQL语句组成的代码块，这些T-SQL语句代码像一个方法一样实现一些功能（对单表或多表的增删改查），然后再给这个代码块取一个名字，在用到这个功能的时候调用他就行了。

2、存储过程是一个预编译的代码块，执行效率比较高,一个存储过程替代大量T_SQL语句 ，可以降低网络通信量，提高通信速率,可以一定程度上确保数据安全


### 使用索引查询一定能提高查询的性能吗？为什么
通常,通过索引查询数据比全表扫描要快.但是我们也必须注意到它的代价.

1、索引需要空间来存储,也需要定期维护, 每当有记录在表中增减或索引列被修改时,索引本身也会被修改. 这意味着每条记录的INSERT,DELETE,UPDATE将为此多付出4,5 次的磁盘I/O. 因为索引需要额外的存储空间和处理,那些不必要的索引反而会使查询反应时间变慢.使用索引查询不一定能提高查询性能,索引范围查询(INDEX RANGE SCAN)适用于两种情况:

2、基于一个范围的检索,一般查询返回结果集小于表中记录数的30%

3、基于非唯一性索引的检索

### select …lock in share mode  select …for update的区别，推荐用谁？
LOCK IN SHARE MODE  
SELECT ... LOCK IN SHARE MODE走的是IS锁(意向共享锁)，即在符合条件的rows上都加了共享锁，这样的话，其他session可以读取这些记录，也可以继续添加IS锁，但是无法修改这些记录直到你这个加锁的session执行完成(否则直接锁等待超时)。

SELECT ... FOR UPDATE  
SELECT ... FOR UPDATE 走的是IX锁(意向排它锁)，即在符合条件的rows上都加了排它锁，其他session也就无法在这些记录上添加任何的S锁或X锁。如果不存在一致性非锁定读的话(读取快照)，那么其他session是无法读取和修改这些记录的，但是innodb有非锁定读(快照读并不需要加锁)

for update锁表  
InnoDB默认是行级别的锁，当有明确指定的主键时候，是行级锁。否则是表级别。

for update的注意点  
for update 仅适用于InnoDB，并且必须开启事务，在begin与commit之间才生效。  

for update的加锁方式无非是比lock in share mode的方式多阻塞了select...lock in share mode的查询方式，并不会阻塞快照读(常规的select)  

for update 和 for update nowait区别
（前者阻塞其他事务，后者拒绝其他事务）

for update锁住表或者锁住行，只允许当前事务进行操作（读写），其他事务被阻塞，直到当前事务提交或者回滚，被阻塞的事务自动执行

for update nowait 锁住表或者锁住行，只允许当前事务进行操作（读写），其他事务被拒绝，事务占据的statement连接也会被断开

总结:  
LOCK IN SHARE MODE是共享锁，多个事务允许同时持有一行的读锁。  
FOR UPDATE 是独占锁，事务用FOR UPDATE锁定行后，会阻塞其他事务对该行的写锁和读锁的获取，反之亦然。  
任何行锁都不影响普通SELECT查询的快照读，保证了MySQL的并发能力。  
LOCK IN SHARE MODE适合用于两张表存在业务关系上的一致性要求时的操作场景。  
FOR UPDATE适用于操作同一张表时保证业务的一致性要求  

共享锁在业务中使用，如果多次或者多个用户同时对某个数据加锁，就会出现死锁，独享所对于大多数业务场景更好，保障数据一致性

### mysql分库分表
MySQL的分库分表是指将一个数据库中的表按照一定的规则拆分到多个库或表中，以减少单库单表数据量过大而导致的性能问题。分库分表可以根据数据的某些特性进行拆分，比如按照时间、地域、业务类型等进行拆分。

分库分表的好处包括：
1. 提高查询性能：减少单库单表数据量，可以加快查询速度。
2. 提高并发性能：减少单库的并发访问，减少锁竞争，提高并发性能。
3. 方便数据维护：对于大数据库的数据维护和管理更加方便。
4. 提高数据安全性：将敏感数据分散存储在不同的库中，提高数据安全性。

分库分表的常见方式包括：  
1， 水平分表：按照某个字段的取值范围进行拆分，比如按照时间范围进行拆分，将不同时间段的数据存储在不同的表中。  

水平分区按照数据量，日期来建表，比如user_1000w,user_2000w,user_3000w
日期 log_202310，log_202311，log_202312，log_202401等，这样对开发者是有一定要求的，建议在模型里面封装好工具类，不然会增大开发难度

2， 垂直分表：按照字段的列进行拆分，将不同的列存储在不同的表中，比如将经常使用的列存储在一个表中，将不经常使用的列存储在另一个表中。

根据具体也将部分大表，吧大表拆为，主表，主表业务1从表，主表业务2从表，主表业务3从表，主表业务N从表，这种拆分需要一定经验，不然sql查询变得很复杂，导致每次都是查一大堆表，如果业务表没建立好，索引没建立好，很容易造成数据库压力

3， 水平垂直混合分表：结合水平和垂直分表的方式进行拆分，根据业务需求进行灵活的拆分。

放弃建议：使用中间件


### mysql分区
分区表是由多个相关的底层表实现，这些底层表也是由句柄对象表示，所以我们也可以直接访问各个分区，存储引擎管理分区和一个普通表没有任何不同，存储引擎也无须知道这是一个普通表是分区表的一部分。
MySQL的分区实现依赖于存储引擎，不同的存储引擎对分区的支持程度不同。在MySQL 5.1版本之前，只有MyISAM和MERGE存储引擎支持分区。在MySQL 5.1版本之后，InnoDB存储引擎也开始支持分区。

在分区表上的操作是按照下面的操作逻辑进行：   
select 查询：   
当查询一份分区表的时候，分区层先打开并锁住所有的 底层表，优化器判断是否可以过滤部分分区，然后再调 用对应的存储接口访问各个分区。 

insert操作  
当写入一条记录时，分区层打开并锁住所有底层表，然后确定那个分区接受这条记录，再将这条记录写入对应的底层表 

delete操作   
当删除一条记录是，分区层先打开并锁住所有底层表，mysql先确定对象分区，最后对相应的底层表进行删除操作。

update操作  
当更新一条数据时，分区层先打开并锁住所有的底层表，mysql先确定更新的记录再哪个分区，然后取出数据并更新，在判断更新后的数据应该放在哪个分区，然后对底层表进行写入操作，并对原数据的底层表进行删除操作

限制：  
在mysql5.6.7之前的版本，一个表最多有1024个分区；从5.6.7开始，一个表最多可以有8192个分区。  
分区表无法使用外键约束。  
NULL值会使分区过滤无效。  
所有分区必须使用相同的存储引擎。  

分区方式
分区有2种方式，水平切分和垂直切分。MySQL 数据库支持的分区类型为水平分区，它不支持垂直分区。

此外，MySQL数据库的分区是局部分区索引，一个分区中既存放了数据又存放了索引。而全局分区是指，数据存放在各个分区中，但是所有数据的索引放在一个对象中。目前，MySQL数据库还不支持全局分区。

分区策略

RANGE分区  
RANGE分区是MySQL中的一种分区策略，根据某一列的范围值将数据分布到不同的分区。每个分区包含特定的范围。下面是RANGE分区的定义方式、特点以及代码示例。

定义方式：  
指定分区键：选择作为分区依据的列作为分区键，通常是日期、数值等具有范围特性的列。  
分区函数：通过PARTITION BY RANGE指定使用RANGE分区策略。  
定义分区范围：使用VALUES LESS THAN子句定义每个分区的范围。  

RANGE分区的特点：
范围划分：根据指定列的范围进行分区，适用于需要按范围进行查询和管理的情况。  
灵活的范围定义：可以定义任意数量的分区，并且每个分区可以具有不同的范围。  
高效查询：根据查询条件的范围，MySQL能够快速定位到特定的分区，提高查询效率。  
动态管理：可以根据业务需求轻松添加或删除分区，适应数据增长或变更的需求。  
以下是一个使用RANGE分区的代码示例：  
```
CREATE TABLE sales (
    id INT,
    sales_date DATE,
    amount DECIMAL(10, 2)
)
PARTITION BY RANGE (YEAR(sales_date)) (
    PARTITION p1 VALUES LESS THAN (2020),
    PARTITION p2 VALUES LESS THAN (2021),
    PARTITION p3 VALUES LESS THAN (2022),
    PARTITION p4 VALUES LESS THAN MAXVALUE
);
```
在上述示例中，我们创建了名为sales的表，使用RANGE分区策略。根据sales_date列的年份范围将数据分布到不同的分区。
```
PARTITION BY RANGE (YEAR(sales_date))：指定使用RANGE分区，基于sales_date列的年份进行分区。
PARTITION p1 VALUES LESS THAN (2020)：定义名为p1的分区，包含年份小于2020的数据。
PARTITION p2 VALUES LESS THAN (2021)：定义名为p2的分区，包含年份小于2021的数据。
PARTITION p3 VALUES LESS THAN (2022)：定义名为p3的分区，包含年份小于2022的数据。
PARTITION p4 VALUES LESS THAN MAXVALUE：定义名为p4的分区，包含超出定义范围的数据。
```
RANGE分区允许根据列值的范围将数据分散到不同的分区中，适用于按范围进行查询和管理的情况。它提供了更灵活的数据管理和查询效率的提升。

LIST分区  

LIST分区是根据某一列的离散值将数据分布到不同的分区。每个分区包含特定的列值列表。下面是LIST分区的定义方式、特点以及代码示例。  

定义方式：  
指定分区键：选择作为分区依据的列作为分区键，通常是具有离散值的列，如地区、类别等。  
分区函数：通过PARTITION BY LIST指定使用LIST分区策略。  
定义分区列表：使用VALUES IN子句定义每个分区包含的列值列表。  

LIST分区的特点：  
列值离散：根据指定列的具体取值进行分区，适用于具有离散值的列。  
灵活的分区定义：可以定义任意数量的分区，并且每个分区可以具有不同的列值列表。  
高效查询：根据查询条件的列值直接定位到特定分区，提高查询效率。  
动态管理：可以根据业务需求轻松添加或删除分区，适应数据增长或变更的需求。   
以下是一个使用LIST分区的代码示例：
```
CREATE TABLE users (
id INT,
username VARCHAR(50),
region VARCHAR(50)
)
PARTITION BY LIST (region) (
PARTITION p_east VALUES IN ('New York', 'Boston'),
PARTITION p_west VALUES IN ('Los Angeles', 'San Francisco'),
PARTITION p_other VALUES IN (DEFAULT)
);
```

在上述示例中，我们创建了名为users的表，使用LIST分区策略。根据region列的具体取值将数据分布到不同的分区。
```
PARTITION BY LIST (region)：指定使用LIST分区，基于region列的值进行分区。  

PARTITION p_east VALUES IN ('New York', 'Boston')：定义名为p_east的分区，包含值为'New York'和'Boston'的region列的数据。  

PARTITION p_west VALUES IN ('Los Angeles', 'San Francisco')：定义名为p_west的分区，包含值为'Los Angeles'和'San Francisco'的region列的数据。  

PARTITION p_other VALUES IN (DEFAULT)：定义名为p_other的分区，包含其他region列值的数据。
```
HASH分区

HASH分区是使用哈希算法将数据均匀地分布到多个分区中。下面是HASH分区的定义方式、特点以及代码示例。  

定义方式：  
指定分区键：选择作为分区依据的列作为分区键。  
分区函数：通过PARTITION BY HASH指定使用HASH分区策略。  
定义分区数量：使用PARTITIONS关键字指定分区的数量。  

HASH分区的特点：
数据均匀分布：HASH分区使用哈希算法将数据均匀地分布到不同的分区中，确保数据在各个分区之间平衡。  
并行查询性能：通过将数据分散到多个分区，HASH分区可以提高并行查询的性能，多个查询可以同时在不同分区上执行。  
简化管理：HASH分区使得数据管理更加灵活，可以轻松地添加或删除分区，以适应数据增长或变更的需求。  
以下是一个使用HASH分区的代码示例：  
```
CREATE TABLE sensor_data (
id INT,
sensor_name VARCHAR(50),
value INT
)
PARTITION BY HASH (id)
PARTITIONS 4;
```
在上述示例中，我们创建了名为sensor_data的表，使用HASH分区策略。根据id列的哈希值将数据分布到4个分区中。  
```
PARTITION BY HASH (id)：指定使用HASH分区，基于id列的哈希值进行分区。
PARTITIONS 4：指定创建4个分区。
```

KEY分区  
KEY分区是根据某一列的哈希值将数据分布到不同的分区。不同于HASH分区，KEY分区使用的是列值的哈希值而不是哈希函数。下面是KEY分区的定义方式、特点以及代码示例。

定义方式：

指定分区键：选择作为分区依据的列作为分区键。  
分区函数：通过PARTITION BY KEY指定使用KEY分区策略。  
定义分区数量：使用PARTITIONS关键字指定分区的数量。  

KEY分区的特点：

哈希分布：KEY分区使用列值的哈希值将数据分布到不同的分区中，与哈希函数不同，它使用的是列值的哈希值。  
高度自定义：KEY分区允许根据业务需求自定义分区逻辑，可以灵活地选择分区键和分区数量。  
并行查询性能：通过将数据分散到多个分区，KEY分区可以提高并行查询的性能，多个查询可以同时在不同分区上执行。  
简化管理：KEY分区使得数据管理更加灵活，可以轻松地添加或删除分区，以适应数据增长或变更的需求。  
以下是一个使用KEY分区的代码示例：
```
CREATE TABLE orders (
    order_id INT,
    customer_id INT,
    order_date DATE
)
PARTITION BY KEY (customer_id)
PARTITIONS 5;
```
在上述示例中，我们创建了名为orders的表，使用KEY分区策略。根据customer_id列的哈希值将数据分布到5个分区中。

PARTITION BY KEY (customer_id)：指定使用KEY分区，基于customer_id列的哈希值进行分区。  
PARTITIONS 5：指定创建5个分区。  

COLUMNS 分区
MySQL在5.5版本引入了COLUMNS分区类型，其中包括RANGE COLUMNS分区和LIST COLUMNS分区。以下是对这两种COLUMNS分区的详细说明：

RANGE COLUMNS分区： RANGE COLUMNS分区是根据列的范围值将数据分布到不同的分区的分区策略。它类似于RANGE分区，但是根据多个列的范围值进行分区，而不是只根据一个列。  
这使得范围的定义更加灵活，可以基于多个列的组合来进行分区。  
下面是一个RANGE COLUMNS分区的代码示例：
```
CREATE TABLE sales (
id INT,
sales_date DATE,
region VARCHAR(50),
amount DECIMAL(10,2)
)
PARTITION BY RANGE COLUMNS(region, sales_date) (
PARTITION p1 VALUES LESS THAN ('East', '2022-01-01'),
PARTITION p2 VALUES LESS THAN ('West', '2022-01-01'),
PARTITION p3 VALUES LESS THAN ('East', MAXVALUE),
PARTITION p4 VALUES LESS THAN ('West', MAXVALUE)
);
```
在上述示例中，我们创建了一个名为sales的表，并使用RANGE COLUMNS分区策略。根据region和sales_date两列的范围将数据分布到不同的分区。每个分区根据这两列的范围值进行划分。  
LIST COLUMNS分区： LIST COLUMNS分区是根据列的离散值将数据分布到不同的分区的分区策略。  
它类似于LIST分区，但是根据多个列的离散值进行分区，而不是只根据一个列。这使得离散值的定义更加灵活，可以基于多个列的组合来进行分区。
下面是一个LIST COLUMNS分区的代码示例：
```
CREATE TABLE users (
id INT,
username VARCHAR(50),
region VARCHAR(50),
category VARCHAR(50)
)
PARTITION BY LIST COLUMNS(region, category) (
PARTITION p_east VALUES IN (('New York', 'A'), ('Boston', 'B')),
PARTITION p_west VALUES IN (('Los Angeles', 'C'), ('San Francisco', 'D')),
PARTITION p_other VALUES IN (DEFAULT)
);
```
在上述示例中，我们创建了一个名为users的表，并使用LIST COLUMNS分区策略。根据region和category两列的离散值将数据分布到不同的分区。每个分区根据这两列的离散值进行划分

常见分区命令  

一、确认你是用的MySQL支持分区
```
SHOW PLUGINS  
-- 查看 partition 的 status = ACTIVE
```

二、由于需要按照日期创建分期，使用字段 created_at 按照指定日期创建分区:

创建分区命令：
```
-- 添加分区
ALTER TABLE partition_test
PARTITION BY RANGE(TO_DAYS(created_at)) (
    PARTITION p20230809 VALUES LESS THAN (TO_DAYS('2023-08-10'))
);
```
遇到如下报错：

1486 - Constant, random or timezone-dependent expressions in (sub)partitioning function are not allowed, Time: 0.042000s
原因：

created_at 是一个时间戳列，而 TO_DAYS() 函数不起作用，需要使用 UNIX_TIMESTAMP() 函数来获得时间戳的秒数，然后以秒数为基准进行分区。

以下是一个示例代码，展示如何使用 UNIX_TIMESTAMP() 函数进行分区：

-- 添加分区
```
ALTER TABLE partition_test
PARTITION BY RANGE(UNIX_TIMESTAMP(created_at)) (
    PARTITION p20230101 VALUES LESS THAN (UNIX_TIMESTAMP('2023-01-02')),
    PARTITION p20230102 VALUES LESS THAN (UNIX_TIMESTAMP('2023-01-03'))
);
```
三、使用UNIX_TIMESTAMP，仍然报错，具体如下：

1171 - All parts of a PRIMARY KEY must be NOT NULL; if you need NULL in a key, use UNIQUE instead, Time: 0.003000s
原因：

created_at作为分区列，需要是非空。

解决方案： 调整created_at为 Not null，同时设置default值
```
ALTER TABLE partition_test_new
MODIFY COLUMN `created_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP AFTER `sex`;
```
四、继续执行，还是报错：

1503 - A PRIMARY KEY must include all columns in the table's partitioning function, Time: 0.025000s
原因：

这个错误表示，在使用分区函数进行分区时，主键必须包含所有参与分区的列。

解决方案：

需要先添加 created_at 为联合主键。
```
ALTER TABLE `partition_test` 
DROP PRIMARY KEY,
ADD PRIMARY KEY (`id`, `created_at`) USING BTREE;
```

五、完成上述调整后，继续执行，仍出现报错：

1526 - Table has no partition for value 1691597196, Time: 0.045000s
原因：

对应的数据无法找到分区，需要创建对应分区。由于创建分区时，包括了如下分区：
```
PARTITION p20230101 VALUES LESS THAN (UNIX_TIMESTAMP('2023-01-02')),
PARTITION p20230102 VALUES LESS THAN (UNIX_TIMESTAMP('2023-01-03'))
```
实际数据中， 存在 created_at > 2023-01-03 的数据，导致该部分数据无法找到分区。因此需要创建包括所有数据的分区

六、想要新增一个partition

新增命令如下：
```
ALTER TABLE partition_test
ADD PARTITION (
    PARTITION p20220101 VALUES LESS THAN (UNIX_TIMESTAMP('2022-01-02'))
);
```
报错：

1493 - VALUES LESS THAN value must be strictly increasing for each partition, Time: 0.003000s
原因：

在重新组织分区时，新分区的划分值必须严格大于旧分区的划分值。

需要确保在创建新分区时，新分区的划分值（VALUES LESS THAN）是严格大于原始分区划分值的。例如，如果原始分区的划分值是 '2023-01-03'，那么新分区的划分值应该是更大的日期，比如 '2023-01-04'。这是保证分区按顺序排列的关键。

七、对于没有创建分区的表，需要创建分区时

不能使用命令：
```
ALTER TABLE table_name
ADD PARTITION (
    PARTITION partition_name VALUES LESS THAN (UNIX_TIMESTAMP('YYYY-MM-DD'))
);
```
会报错如下：

1505 - Partition management on a not partitioned table is not possible, Time: 0.001000s
此时要求至少存在一个分区，否则使用alter table add partition 添加分区的时候就会报错。

需要使用命令：
```
-- 添加分区
ALTER TABLE partition_test
PARTITION BY RANGE(UNIX_TIMESTAMP(created_at)) (
    PARTITION p20230809 VALUES LESS THAN (UNIX_TIMESTAMP('2023-08-10'))
);
```

创建分区表
```
CREATE TABLE sales (
    id INT,
    sales_date DATE,
    amount DECIMAL(10,2)
)
PARTITION BY RANGE (YEAR(sales_date)) (
    PARTITION p1 VALUES LESS THAN (2020),
    PARTITION p2 VALUES LESS THAN (2021),
    PARTITION p3 VALUES LESS THAN (2022),
    PARTITION p4 VALUES LESS THAN MAXVALUE
);
```
向分区表添加新的分区
```
ALTER TABLE sales ADD PARTITION (
    PARTITION p5 VALUES LESS THAN (2023)
);
```
删除指定的分区
```
ALTER TABLE sales DROP PARTITION p3;
```
重新组织分区
```
ALTER TABLE sales REORGANIZE PARTITION p1, p2, p5 INTO (
    PARTITION p1 VALUES LESS THAN (2020),
    PARTITION p2 VALUES LESS THAN (2022),
    PARTITION p3 VALUES LESS THAN MAXVALUE
);
```
合并相邻的分区：
```
ALTER TABLE sales COALESCE PARTITION p1, p2;
```
分析指定分区的统计信息：
```
ALTER TABLE sales ANALYZE PARTITION p1;
```

### 使用分区能立马提升性能吗？  
MySQL分区可以在某些情况下提升性能，但并不是所有情况下都会立即提升性能。分区的主要作用是将表按照一定的规则分割成多个子表，这样可以减少单个表的数据量，从而在某些特定的查询场景下提升性能。例如，如果查询的条件与分区键匹配，那么MySQL可以只扫描特定分区，而不是整个表，从而提升查询性能。

然而，并不是所有查询都会从分区中获益。如果查询涉及多个分区，或者涉及分区键之外的条件，那么分区可能并不会提升性能。此外，分区还会增加数据库的复杂性和维护成本，因此在设计和实现分区时需要权衡利弊。

总的来说，MySQL分区可以在特定的查询场景下提升性能，但并不是一定能够立即提升性能，需要根据具体的业务需求和查询模式来评估。