### 常见的MySQL中间件有哪些

![image](../images/components/7.png)

ProxySQL
* ProxySQL是用C++开发的一款轻量级产品，但性能很好(据测试，能处理千亿级的数据)，功能也足够，能满足中间件所需的绝大多数功能
* 官网：http://www.proxysql.com/
* Github：https://github.com/sysown/proxysql/

MaxScale
* MaxScale是MariaDB开发的一个数据库智能代理服务，允许根据数据库SQL语句将请求转向目标一个到多个服务器，可设定各种复杂程度的转向规则
* 官网：https://mariadb.com/
* Github：https://github.com/mariadb-corporation/MaxScale/


Atlas
* Atlas是由360Web平台部基础架构团队开发维护的一个基于MySQL协议的数据中间层项目。它是在mysql-proxy0.8.2版本的基础上，对其进行了优化，增加了一些新的功能特性
* Github：https://github.com/Qihoo360/Atlas

DBProxy
* DBProxy是由美团点评公司技术工程部DBA团队（北京）开发维护的一个基于MySQL协议的数据中间层。它在奇虎360公司开源的Atlas基础上，修改了部分bug，并且添加了很多特性
* Github：https://github.com/Meituan-Dianping/DBProxy/

OneProxy
* 数据库界大牛，前支付宝数据库团队领导楼总开发，基于mysql官方的proxy思想利用c进行开发的，OneProxy是一款商业收费的中间件，楼总舍去了一些功能点，专注在性能和稳定性上
* 官网：http://www.onexsoft.com/
* Github：https://github.com/onexsoft


Oceanus
* Oceanus致力于打造一个功能简单、可依赖、易于上手、易于扩展、易于集成的解决方案，甚至是平台化系统。拥抱开源，提供各类插件机制集成其他开源项目，新手可以在几分钟内上手编程，分库分表逻辑不再与业务紧密耦合，扩容有标准模式，减少意外错误的发生
* Github：https://github.com/58code/Oceanus

KingShard
* Kingshard是前360Atlas中间件开发团队的陈菲利用业务时间用go语言开发的，目前参与开发的人员有3个左右， 目前来看还不是成熟可以使用的产品，需要在不断完善。
* Github：https://github.com/flike/kingshard

MyCat
* 社区爱好者在阿里cobar基础上进行二次开发，解决了cobar当时存在的一些问题，并且加入了许多新的功能在其中。目前MyCAT社区活跃度很高，目前已经有一些公司在使用MyCAT。总体来说支持度比较高，也会一直维护下去
* 官网：http://www.mycat.io/
* Github：https://github.com/MyCATApache

TDDL
* 淘宝根据自己的业务特点开发了TDDL框架，主要解决了分库分表对应用的透明化以及异构数据库之间的数据复制，它是一个基于集中式配置的jdbc datasource实现，具有主备，读写分离，动态数据库配置等功能。
* Github：https://github.com/alibaba/tb_tddl

Cobar
* 阿里巴巴B2B开发的关系型分布式系统，管理将近3000个MySQL实例。 在阿里经受住了考验，后面由于作者的走开的原因cobar没有人维护了，阿里也开发了tddl替代cobar
* Github：https://github.com/alibaba/cobar


Fabric
* Fabric是Oracle公司开发的既有分片又有读写分离的MySQL集群管理工具。帮我们做了很多运维相关动作，方便了使用
* 官网：http://www.fabfile.org/ 
* Github：https://github.com/fabric/fabric

Heisenberg
* 分库分表与应用脱离，分库表如同使用单库表一样减少db连接数压力，热重启配置，可水平扩容，遵守Mysql原生协议，读写分离，无语言限制，mysqlclient,c,java等都可以使用 Heisenberg服务器通过管理命令可以查看
* Github：https://github.com/brucexx/heisenberg

Vitess 
* Vitess是 Youtube开源的数据库扩展及高可用方案，已经用于生产环境，功能强大，但是构架复杂，部署及运维成本较高
* 官网：https://vitess.io/
* Github：https://github.com/vitessio/vitess

现在国内用的较多是Atlas ，MyCAT，ShardingSphere










### mysql集群
MySQL Replication、MySQL Cluster、Galera Cluster




























