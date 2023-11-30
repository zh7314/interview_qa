
###  http 三次握手
第一次握手：   
Client将标志位SYN置为1，随机产生一个值seq=J，并将该数据包发送给Server，Client进入SYN_SENT状态，等待Server确认。

第二次握手：   
Server收到数据包后由标志位SYN=1知道Client请求建立连接，Server将标志位SYN和ACK都置为1，ack=J+1，随机产生一个值seq=K，并将该数据包发送给Client以确认连接请求，Server进入SYN_RCVD状态。

第三次握手：   
Client收到确认后，检查ack是否为J+1，ACK是否为1，如果正确则将标志位ACK置为1，ack=K+1，并将该数据包发送给Server，Server检查ack是否为K+1，ACK是否为1，如果正确则连接建立成功，Client和Server进入ESTABLISHED状态，完成三次握手，随后Client与Server之间可以开始传输数据了。

实例:   
```
IP 192.168.1.116.3337 > 192.168.1.123.7788: S 3626544836:3626544836   
IP 192.168.1.123.7788 > 192.168.1.116.3337: S 1739326486:1739326486 ack 3626544837   
IP 192.168.1.116.3337 > 192.168.1.123.7788: ack 1739326487,ack 1   
```
第一次握手：192.168.1.116发送位码syn＝1，随机产生seq number=3626544836的数据包到192.168.1.123，192.168.1.123由SYN=1知道192.168.1.116要求建立联机;

第二次握手：192.168.1.123收到请求后要确认联机信息，向192.168.1.116发送ack number=3626544837，syn=1，ack=1，随机产生seq=1739326486的包;

第三次握手：192.168.1.116收到后检查ack number是否正确，即第一次发送的seq number(3626544826)+1,以及位码ack是否为1，若正确，192.168.1.116会再发送ack number=1739326487,ack=1，192.168.1.123收到后确认seq=seq+1,ack=1则连接建立成功。

### SYN攻击

在三次握手过程中，Server发送SYN-ACK之后，收到Client的ACK之前的TCP连接称为半连接（half-open connect），此时Server处于SYN_RCVD状态，当收到ACK后，Server转入ESTABLISHED状态。

SYN攻击就是Client在短时间内伪造大量不存在的IP地址，并向Server不断地发送SYN包，Server回复确认包，并等待Client的确认，由于源地址是不存在的，因此，Server需要不断重发直至超时，这些伪造的SYN包将产时间占用未连接队列，导致正常的SYN请求因为队列满而被丢弃，从而引起网络堵塞甚至系统瘫痪。SYN攻击时一种典型的DDOS攻击，检测SYN攻击的方式非常简单，即当Server上有大量半连接状态且源IP地址是随机的，则可以断定遭到SYN攻击了，使用如下命令可以让之现行：
```
#netstat -nap | grep SYN_RECV
```

###  http 四次挥手
第一次挥手    
Client发送一个FIN，用来关闭Client到Server的数据传送，Client进入FIN_WAIT_1状态。

第二次挥手   
Server收到FIN后，发送一个ACK给Client，确认序号为收到序号+1（与SYN相同，一个FIN占用一个序号），Server进入CLOSE_WAIT状态。

第三次挥手   
Server发送一个FIN，用来关闭Server到Client的数据传送，Server进入LAST_ACK状态。

第四次挥手   
Client收到FIN后，Client进入TIME_WAIT状态，接着发送一个ACK给Server，确认序号为收到序号+1，Server进入CLOSED状态，完成四次挥手。


### x,y,z是一个整数数组的三个不同的元素，找到所有符合 x=y+z 的组合。并简述算法。在实现题目要求的基础上尽可能地使用更优的算法。

```php
$all = arrray();
$mark = []; //先查找所有元素是不是有x,,2三个基本元素，然后标记位置，然后找出所有标记数组，最后组合标记数组

foreach ($all as $k => $x) {
    foreach ($all as $kk => $y) {
        foreach ($all as $kkk => $z) {
            if ($x = $y + $z) {
                $mark[] = $k . "_" . $kk . "_" . $kkk;
            }
        }
    }
}
```

###  一个php脚本的执行过程?  
![image](../images/chapter_1/1.png)

词法分析（Lexical Analysis）：   
PHP 代码首先会被解析器读入，并进行词法分析。在此阶段，解析器将代码分割成一个个标记（tokens），例如变量名、关键字、运算符等。  

语法分析（Syntax Analysis）：   
在语法分析阶段，解析器将标记转化为语法树（Syntax Tree）。语法树反映了代码结构，并确保代码的语法正确性。

编译成字节码（Compilation to bytecode）：   
PHP 是一种解释性语言，但在执行过程中会将代码编译成中间代码（字节码）。字节码是一种中间形式，通常比源代码更接近计算机的指令集。PHP 的编译器将语法树转化为字节码，以提高代码执行效率。

执行字节码（Execution）：  
在这一阶段，PHP 虚拟机（Zend Engine）会解释执行生成的字节码。虚拟机逐条执行字节码指令，并进行相应的操作，例如变量赋值、函数调用、条件判断等。

输出结果（Output）：  
根据代码的执行结果，PHP 可以将结果输出到浏览器或其他输出设备。   

底层原理： PHP 的底层原理主要是由 Zend Engine 负责实现。Zend Engine 是 PHP 的官方执行引擎，负责解析和执行 PHP 代码。

Zend Engine 的核心组件包括词法分析器、语法分析器、编译器和虚拟机。词法分析器将源代码分解为一个个标记，语法分析器构建语法树，并进行语法检查，编译器将语法树编译成字节码，虚拟机执行字节码并输出结果。

Zend Engine 还包括一些优化机制，例如动态类型系统、垃圾回收、函数缓存等，以提高 PHP 代码的执行效率和性能。

需要注意的是，PHP 是一种脚本语言，每次执行都需要解析和执行代码，相对于编译型语言，PHP 的执行速度可能会慢一些。不过，通过使用适当的缓存机制和优化代码结构，可以提高 PHP 应用程序的性能。

###  php加速器 一般加速php有哪些?
  
APC（Alternative PHP Cache）   
APC是最流行的PHP加速器之一，它由于其高性能和易于部署而备受欢迎。APC通过内存缓存来提高PHP代码的运行速度，它还可以缓存用户定义的函数和变量，从而加速PHP应用程序的执行。

APC的主要优点是速度快，且易于安装和使用。它可以轻松地与各种PHP框架集成，如Zend Framework和Symfony等。

Zend OPCache   
Zend OPCache是由PHP官方推出的一种加速器，它可以提高PHP代码的运行速度，并减少服务器负载。Zend OPCache通过缓存已编译好的PHP文件来实现性能提升，从而避免了重复编译的过程。

Zend OPCache的主要优点是稳定性高，且支持最新版本的PHP。它可以作为PHP的默认扩展来使用，也可以通过PECL库手动安装。

Xcache   
Xcache是一种PHP缓存加速器，它可以将PHP代码缓存在内存中，从而提高PHP应用程序的执行速度。Xcache支持将缓存文件存储到硬盘中，从而避免因内存不足导致的性能下降。

Xcache的主要优点是支持大型应用程序和高并发访问。它还提供了一些高级功能，如内存监控和分布式锁等。

APCu   
APCu是APC的升级版，它不再支持PHP代码的缓存，而是专注于缓存用户定义的函数和变量。APCu可以提高单个请求的处理速度，并减少服务器负载。它还支持分布式缓存，可以缓存多个服务器之间共享的数据。

eAccelerator   
源于Turck MMCache，早期的版本包含了一个PHP encoder和PHP loader，目前encoder已经不在支持。项目地址 ：http://eaccelerator.net/

XCache    
快速而且稳定的PHP opcode缓存，经过严格测试且被大量用于生产环境。项目地址：http://xcache.lighttpd.net/,收录EPEL源

Zend Optimizer和Zend Guard Loader   
Zend Optimizer并非一个opcode加速器，它是由Zend Technologies为PHP5.2及以前的版本提供的一个免费、闭源的PHP扩展，其能够运行由Zend Guard生成的加密的PHP代码或模糊代码。 而Zend Guard Loader则是专为PHP5.3提供的类似于Zend Optimizer功能的扩展。项目地址http://www.zend.com/en/products/guard/runtime-decoders

NuSphere PhpExpress   
NuSphere的一款开源PHP加速器，它支持装载通过NuSphere PHP Encoder编码的PHP程序文件，并能够实现对常规PHP文件的执行加速。项目地址，http://www.nusphere.com/products/phpexpress.htm

现在主要使用Zend OPCache 也是官方推荐的加速器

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

### 一般企业是否需要考虑上云
关于中小公司服务器上云还是不上云，个人就现在的阿里云，腾讯云的状况来说，建议上云。  
大公司有钱，不在以下讨论范围

1，减少用人成本  
比如使用云服务器比如rds数据库，可以直接使用，应用服务器比如要上nginx，php，java 就需要自己编译可能会麻烦一点，实在不会就docker就行了   
一般中小公司，一个运维+技术经理，技术经理确定具体技术方案，运维执行就基本OK了

2，减少上服务，维护时间  
rds数据库mysql可以基本直接使用，oss存储基本也是直接使用，短信接口也是，很多服务器基本调用api就可以直接使用，不需要太多时间去自己处理，做mysql一主多从，只需要配置一下

3，减少一些选择技术选型造成的尝试成本，包括时间成本和金钱成本  
技术选型其实是一件复杂的事情，特别是java生态，一个简单应用搞N套技术方案，不断尝试，结果项目还没稳定成型，公司就玩完，时间对于很多公司就是命，就是金钱，

java生态丰富，可选方案很多，导致一个有点病态的现状，因为生态丰富，具备更好的技术，工资就越高，java的技术完善的开发，工资很高的一个原因，

使用阿里云相关的一些服务，比如队列服务，直接上api即可，不用管具体阿里云底层具体使用的mq，还是active q，或者是什么，还有比如网关等一些服务

当然对于需要特殊服务，云服务可能无法满足，就需要自己建，这样的情况也是有一些的，但是基本现在重用的服务，现在云都会提供对应的产品。

4，云服务的应用可用性，稳定性，比自建机房要高   
可能前几年阿里云，腾讯云的稳定还差一些，但是这几年的发展，稳定性有了很大的提升，除非大面积的机房断电，dns挂了，基本不会出现应用不可用，但是说不挂机，那是不可能的，  
不管这么说，阿里云一个这么大的体系做的云服务，肯定要比中小公司做的完善和成熟

5，费用成本其实差不多  
自建机房的，完善一点的机房，成本至少几十万，一般现在一个应用服务器 4核8g+一个数据库2核4g也就1W5左右，如果遇到活动会在便宜一点，5年大概8-10W，前期如果机房建好，添加服务器一台

2U的戴尔机器也就2W上下，5年基本如果硬件损坏，也就3W上下，确实要便宜些，但是加上人力成本，算便宜点`8K*12*5`，机房稳定性带来的成本是要比服务器贵的.

6，交接，迁移，升级，扩展成本  
自建机房，还有一个很大的麻烦就是运维人员交接之后，如果交接不顺利，就会出现很多遗留问题，这些问题会越积越大，最后成为技术债，当然上云也有类似问题，但是解决方案简单很多

比如因为公司搬家，机房就需要搬迁，这就变得非常麻烦，如果做过机房迁移的肯定会有体会

在由比如需要升级机房，那就蛋疼了，如果前期机房搭建的人不服责任，没有标签，基本要升级，扩展十分艰难，或者基本不可能

7，优化成本，相关服务  
阿里云会在各种服务都提供很多对应服务，不需要你花很多时间去写脚本，搭建日志分析系统，等等，云服务都提供相对应的服务，基本都是免费，大大减少你的去检查的成本

特别是对业务复杂性项目里面各种复杂的sql的分析，真的很消耗时间和精力，

如果你习惯了使用云服务的话，就会相对应的降低你自己使用工具，包括第三方和应用自带的工具，日志分析的能力，但是依然是云服务方便

#### 提高php整体性能会用到哪些技术?
高性能web服务构建原则或者设计远着，基本都是同一个意思，只是针对构建高性能服务的某个部分具体问题

系统组件设计层面的基本规则：  
1，能尽量查缓存的就提供缓存查询，比如redis      
2，并发请求最好都转换成队列服务，去消费，避免超时，超卖等   
3，一般应用性能瓶颈多处在数据库层面，能把压力转换走的，减少数据库压力   
4，能把请求打在waf，cdn上，尽量上waf，cdn，oss   
5，分布式应用和分布式数据库技术难度和维护难度差距比较大，而且分布式数据库通常需要分布式事务支持，尽量使用分布式应用，这样cpu密集型，io密集型应用都可以支持，尽量使用多种类型数据库，比如mysql，es，clickhouse，redis等，用其最擅长的部分，不要过于执着于尽其所能，物尽其用，导致某些明显支持不好的部分拖垮应用或者核心数据库   
6，尽量考虑应用多活，一是因为多活可以减少系统挡掉的概率，二是因为在高峰值请求的时候，随时分流给多活的应用  
7，数据库例如mysql，业务量大一点尽量做好主从 ，多主多从需要经验更丰富的运维，多主可能会出现数据不一致的问题，建议使用数据库中间件，mycat等   
8，好好优化数据库语句
9，尽量使用c，c++的扩展提高，比如xlswriter高性能excel扩展， 等

语言层面：   
php在7.x，8.x性能已经有很大提升了，但是脚本语言和编译语言确实有些差距，所有php就诞生了workerman，swoole，ReactPHP，Amp，还有Swow等

workerman，swoole其实性能已经和编译语言不相上下了，而且还不太破坏在fpm模式下写代码的习惯，是个很好的高性能框架，Swow这个应该是一个更加完整的高性能c扩展框架，还能支持windows的kqueue

如果还需要更高的性能go也是一个很好的选择，因为go也是有点php设计之初的感觉，快，粗  
如果要上手go推荐一下gin+gorm 或者goravel，异步协程非常成熟  

fps游戏如果还需要更低延迟，go的延迟已经很低了，在十几u秒，在进一步就是c/c++了，c确实不太适合写业务系统，如果需要上手c++走web方向，推荐一下drogon框架，属于并发第一梯队   

#### web开发方面会遇到哪些缓存? 分别如何优化?
web缓存  
web缓存的产生和原理跟上面一样一样的：客户端浏览器在显示一个完整网页前，需要去服务器获取一些必要的数据（js,css,image等），因为浏览器的数据处理和渲染速度很快，而通过网络传输的方式去服务器取数据的过程却很慢（虽然现在网速还算比较快，下载1M的文件都用不了1s，但相较于处理器，这就非常慢了），所以页面显示出来前都有一段时间的白屏，如果每次打开相同的页面，获取相同的资源都要等待一段时间的白屏，作为用户，岂能忍。如果把已经获取过的资源存在本地，下次用的时候就不用从服务器去取了，这样速度就要快很多了。这种机制便是web缓存。  

其实web缓存的优点还有很多： - 减轻服务器压力 - 减少数据传输，节省网络带宽和流量 - 缩短页面加载时间，提升用户体验    
参考：https://www.kancloud.cn/maryong/maryong/1770546

一、使用缓存好处
缓存广泛存在于日常上网过程中。使用缓存主要有几个好处：
减少网络带宽消耗  
减轻服务器端的访问压力；   
减少网络延迟，使用本地缓存能够加快页面的载入速度，提升用户体验。  
存储频繁访问的数据   
内存缓存减少磁盘I/O  
保存耗时的操作，以便再次使用   

给网络资源设定有效期之后，可以重复使用本地的缓存，减少对源服务器的请求，间接降低服务器的压力。同搜索引擎的爬虫机器人也能根据过期机制降低爬取的频率，也能有效降低服务器的压力。

二、web缓存分类   
浏览器缓存（客户端缓存）  
浏览器缓存   
代理服务器缓存  
网关缓存   

浏览器可以将一些比较消耗带宽而且几乎不会变更的静态资源缓存在本地，当用户需要再次使用这部分资源（如点击浏览器中的页面前进或后退按钮等）时，就可以直接从浏览器缓存中加载，而不需要再向服务器发起请求。 

服务器端缓存（服务端缓存）  
页面缓存   
数据缓存     
数据库缓存   

典型代表就是反向代理服务器缓存，反向代理服务器大多数时候就是在分担服务器端的访问压力，能尽量减少向源服务器发送请求就尽量减少，能尽可能地利用缓存下来的资源就尽可能地利用。使用CDN目的是为了让用户就近访问，加快页面的载入速度，在每个CDN节点也会缓存用户访问过的资源，因此也属于服务器端缓存的范畴。

三、客户端缓存  
客户端缓存，就是把缓存保存在除Web服务器之外的地方，加速同一客户端访问相同资源时的速度。

3.1 浏览器缓存   
当浏览器访问一个站点时，网络连接是主要瓶颈，可以通过设置浏览器缓存来避免发起请求，或者仅进行极低流量的HTTP请求。

设置浏览器缓存，通常有两个主要作用：  
对用户来说，减少请求可以更快地加载页面，节省流量。   
对网站来说，减少带宽压力和费用。   
服务器通过设置请求返回的HTTP头，来通知浏览器按照服务器的要求进行响应的缓存。   

主要使用的HTTP头：
Expires: 过期时间。这种缓存最快，因为没有任何HTTP请求的发生。当用户需要这个资源时，浏览器就直接从缓存（在硬盘中）读取，不再需要询问服务器端的意见。   
Last-Modified: 最后修改时间。通过这种缓存方式，无论资源是否发生了更新，仍然至少会发生HTTPS头的传输和接收，速度比不上Expires。   
ETag: 实体标签。类似Last-Modified，WEB服务器和客户端用于确认缓存组件的有效性的一种机制。当资源被修改，其ETag也发生改变。ETag相对Last- Modified更精确，但在多服务器可能造成混乱。   
Cache-Control: 缓存控制。 用于指定所有缓存机制在整个请求/响应链中必须服从的指令。这些指令指定用于阻止缓存对请求或响应造成不利干扰的行为。   

3.2 代理服务器缓存   
代理服务器是一种处在客户端和服务端中间的服务器，代理服务器缓存以共享缓存的方式保存着报文副本，可以减少客户端到原始服务器的长距离请求。代理服务器缓存是一种共享缓存，往往有大量的访问者使用，每个副本被大量重用，其在降低延时和网络流量上很有用。  

代理服务器是浏览器和源服务器之间的中间服务器，浏览器先向这个中间服务器发起Web请求，经过处理后（比如权限验证，缓存匹配等），再将请求转发到源服务器。  

3.3 网关缓存(CDN缓存)
CDN（Content delivery networks）缓存，网关缓存也被称为“反向代理缓存”或“替代缓存”，起着中介的作用。网关缓存一般是网站管理员自己部署，让网站更容易扩展并获得更好的性能。  

网关缓存是浏览器先向CDN网关发起Web请求，网关服务器后面对应着一台或多台负载均衡源服务器，会根据它们的负载请求，动态将请求转发到合适的源服务器上。虽然这种架构负载均衡源服务器之间的缓存没法共享，但却拥有更好的处扩展性。从浏览器角度来看，整个CDN就是一个源服务器。

四、服务端缓存
如果一个web服务是计算密集型的，服务器内存或者CPU等性能不好，或者使用与他人共享的虚拟服务器，只能得到部分内存和CPU时，服务器的计算时间可能占整个页面响应时间的很大一部分。这种情况下，优化服务器端的缓存是一件非常重要的事情。

4.1 网页缓存
页面缓存是将动态页面直接生成静态的页面放在服务器端，用户调取相同页面时，静态页面将直接下载到客户端，不再需要通过程序的运行和数据库的访问，大大节约了服务器的负载。

早期的网站很多使用发布系统来完成这个功能，在后台发布时将数据和页面模板整合成静态页面，存放在硬盘中。但这样的缺陷很明显，一是后台的程序的编写很复杂，二是缓存的控制只能通过人为的方式来控制，这对一些更新十分频繁的网站就是一个噩梦，网站可能在不停的做缓存的删除和重建。后来出现了一些自动更新这些缓存的框架，比如PHP的Smarty模板，可以定义缓存过期的时间，自动去更新这些缓存。

页面片段缓存，将页面的部分而不是全部进行缓存。代表作有ESI Cache。

4.2 数据缓存  
将从数据库查询的结果或是需要多服务器共享的数据缓存到内存或者文件中，以便再次访问同一资源时无需再次对数据库进行访问，提高请求数据的响应速度以及降低数据库的负载。  
目前缓存的做法分为两种模式：  

内存缓存：缓存数据存放在服务器的内存空间中，常用的内存缓存有Redis以及Memcached。  
优点：速度快  
缺点：资源有限  

文件缓存：缓存数据存放在服务器的硬盘空间中。
优点：容量大   
缺点：速度偏慢，尤其在缓存数量巨大时  

4.3 数据库缓存  
数据库的缓存一般由数据库提供，如Oracle，可以对表建立高速缓存，提高对经常访问的数据的访问速度。  
对于查询操作远远多于修改操作的数据库，开启数据库查询缓存是很有益的；  
对于修改操作很多的数据库，由于缓存经常失效，就起不到加速的效果。  

五、缓存手段  
要实现浏览器和服务器对用户重复访问的资源进行缓存控制，主要有两种途径：

一种是通过设置 标签来控制  
```html
<meta http-equiv="Pragma" content="no-cache">
<meta http-equiv="Expires" content="-1">
```
【指令解析】不允许浏览器缓存当前页面以及页面上引用的资源，强制浏览器每次请求当前页面时都需要从服务器端获取最新版本。仅对部分浏览器有效，且不影响代理服务器对该页面的缓存控制，原因是代理服务器并不会去解析页面上的内容。

一种是通过 http 协议的头部字段进行缓存的控制（应用更广泛）   
通过 http 头部字段进行控制可以从两个角度来控制缓存：新鲜度（对应 Cache-Control 和 Expires）和校验值(对应 Last-Modified 和 Etag)。  

缓存控制就是在关注这样两个问题：一方面是可以缓存多长时间（新鲜度），另一方面是如何判断缓存失效（校验）。  

Cache-Control/Expires
Cache-Control/ Expires 这一组头部字段都可以用来指定缓存的有效期。

区别   
Cache-Control 可以指定缓存有效期（通过设置max-age参数，该参数值和Expires具体含义不相同），还可以实现更加精细的缓存控制功能；  
Expires 只能单一地设置缓存的有效期。  
Cache-Control 指定缓存时长  
Expires 指定缓存过期的时间点  

Cache-Control是一个通用首部，并且在请求头和响应头使用的参数略微有些差异。Cache-Control 首部的值可以由多个参数组合而成，参数之间使用逗号隔开。

Cache-Control 可以设置的参数以及所代表的含义（仅介绍出现在服务器端响应中的 Cache-Control可能会用到的参数）。  
max-age=<num>: 指定缓存时长。单位：秒  
s-max-age=<num>: 类似max-age ，区别在于该参数仅对提供共享缓存的公共代理服务器起作用。  
no-store：不允许客户端和缓存服务器对响应进行缓存，意味着每次都会重新向源服务器发起请求（不是条件请求）。   
no-cache：应用这个值时，客户端和缓存服务器在使用缓存资源之前需要向源服务器发起条件请求确认，类似于max-age=0，注意此时浏览器和缓存服务器是可以缓存响应的。  
public：此参数是对缓存服务器起作用的，表示允许向多个不同的用户提供同一份缓存（共享缓存）。
private：与public相反，表示当前缓存的内容仅能对当前用户提供。  

Expires 首部用于指定缓存失效的时刻，时间是以服务器上的时间为准。

Last-Modified/Etag  
服务器可以通过Last-Modified响应首部来指明当前访问资源最近一次修改是在什么时候，客户端在发送请求校验资源是否发生修改时，可以通过If-Modified-Since请求首部向服务器端确认资源在给定时间点之后是否发生更改，服务器可以根据比对资源的最近一次修改时间和If-Modified-Since首部指定的时间来决定返回304状态码还是返回新资源。

使用Last-Modified/If-Modified-Since比对文件修改时间的这套机制存在的问题：  

因为Last-Modified指定的修改时间是精确到秒级的，如果服务器上的文件在一秒内发生多次更改，单纯依靠文件修改时间就检测不到文件已经发生变化。  
如果文件在某个时间段内发生多次更改，但是前后文件内容并没有发生变化，这时依靠文件修改时间去判断文件已经发生修改也不合适。  
通过Etag响应首部就能够解决上面的问题。通过对当前文件内容计算生成一个唯一标识，通过比对标识是否相同来判断文件内容是否发生变化。相比于比较文件修改时间，这种方式更加有效。客户端在发送条件请求时，会包含If-None-Match 请求首部，来判断文件内容是否发生变化。  

Pragma  
一个古老的响应首部Pragma。Pragma 首部的值只有一个可选值 no-cache ，含义和 Cache-Control: no-cache 一样。  
Pragma 优先级要高于 Cache-Control，Cache-Control 比Expires首部具有更高的优先级。

通过 http 首部来控制浏览器端缓存，可以概括为几点：  
Cache-Control 可以精细地控制缓存，在 HTTP/1.1 中才出现，如果需要兼容旧版本，在指定缓存时长时可以和 Expires 首部一起搭配使用，如果要指定为 no-cache 可以和 Pragma 首部一起使用。  
不同的浏览器操作行为会影响浏览器是否使用本地缓存，有些行为（如前进后退按钮）会直接从浏览器缓存中返回内容，有些行为（如刷新按）则会导致浏览器发送条件请求确认资源是否更新。  
优先使用Etag/If-None-Match来校验资源是否有效   
浏览器行为   
在浏览器中不同的操作行为也会影响浏览器是否使用缓存。  

当用户点击前进或后退按钮，无论服务器响应的Cache-Control是什么值（no-store除外），浏览器都会直接使用硬盘中缓存的内容。  

在Cache-Control/Expires指定的有效期内，如果用户输入URL地址之后回车（刷新或 F5），浏览器会直接使用硬盘中的缓存内容，而不会向服务器发起请求。  
如果缓存期限已过，之前服务器响应中包含 Last-Modified/Etag 首部（一般服务器返回的响应都会包含这两个首部，不需额外配置），则会向服务器发起条件请求，如果服务器端内容没有发生更改，会响应 304 状态码，提示浏览器缓存有效。  
当 Ctrl+F5 时，即使缓存的资源依然有效（在Cache-Control 首部包含的 max-age 参数指定的期限之内），浏览器也会向服务器发起请求（强制从服务器获取最新的内容）

#### 如何解决或者降低缓存服务的单点故障导致数据库的流量井喷。
解决单点故障，缓存数据库集群，同时作好主从备份保证数据完整性，以及适当数据冗余，当一台缓存服务出现故障，从服务器通过检测心跳可以快速提供服务，保证服务的不间断；

#### 假如有1亿用户的访问量,你的服务器架构是怎样的? 用户信息的存储方案如何设计?（粗大上的问题）
1，压缩和合并资源文件  
通过压缩和合并JavaScript和CSS文件，可以减少网络传输的数据量，并加快页面加载速度。压缩文件可以通过消除空格、注释、无用代码和变量重命名等方式来减小文件大小。合并文件可以减少HTTP请求的数量，提高加载效率。使用工具如Webpack或Gulp可以自动化这个过程。  
2，图片优化  
优化图片是前端性能优化中的重要一环。通过对图片进行压缩和格式转换，可以显著减少文件大小，从而减少下载时间并提高页面加载速度。使用工具如ImageOptim、TinyPNG或Squoosh可以自动化这个过程。  
3，使用缓存和CDN    
缓存和内容分发网络（CDN）是提高前端性能的重要手段。通过使用缓存技术，可以减少对服务器的请求，降低网络传输时间，并提高页面的响应速度。同时，通过使用CDN，可以将静态资源部署到全球各地的服务器，使用户能够从离他们更近的服务器获取资源，提高加载速度。  
4，数据库索引     
数据库索引是提高数据库查询性能的关键因素之一。通过在数据库表的列上创建索引，可以加快查询操作的速度。根据查询需求和数据模型，合理选择并创建索引  
5，异步处理和并发控制
后端应用程序的并发能力和响应速度对于高性能Web应用至关重要。通过使用异步处理和非阻塞的IO操作，可以提高后端应用程序的并发能力和吞吐量。例如，使用Node.js的事件驱动模型或Java的线程池可以处理并发请求，从而提高应用程序的性能  
6，缓存  
使用缓存技术是提高后端应用程序性能的有效手段。通过将经常使用的数据或计算结果缓存起来，可以减少对数据库或其他外部资源的访问次数，从而提高响应速度。根据数据的访问模式和业务需求，可以选择适当的缓存策略和缓存失效机制。
7，使用性能监控工具   
使用性能监控工具可以帮助开发人员了解应用程序的性能瓶颈和潜在问题。这些工具提供了对页面加载时间、服务器响应时间、数据库查询时间等关键指标的监控和分析   
8，进行性能测试和负载测试  
为了评估系统的性能指标并发现潜在的性能瓶颈，进行性能测试和负载测试是必要的。通过模拟多用户同时访问系统的情况，可以观察系统在高负载下的行为和性能表现。  

性能测试工具如Apache JMeter、LoadRunner和Locust等可以模拟大量并发用户对系统进行压力测试。这些工具可以模拟不同类型的请求、并发用户数和负载模式，帮助开发人员评估系统的性能和稳定性
9，定期优化和调整   
性能优化和调整是一个持续的过程。通过监控数据和测试结果，开发人员可以识别性能瓶颈，并针对性地优化代码、配置和架构  
10，定期进行代码审查是发现潜在性能问题的重要手段之一。通过仔细审查代码，可以发现潜在的性能瓶颈、低效的算法或重复的操作。代码审查还可以帮助发现不规范的代码和潜在的安全隐患

11，监控和分析系统指标   
定期监控系统的关键指标是及时发现性能问题的重要手段。通过监控系统的响应时间、吞吐量、CPU和内存使用率等指标，可以了解系统的健康状况并发现潜在的性能瓶颈。

使用监控工具和日志分析工具可以帮助开发人员收集和分析系统指标数据。例如，使用Prometheus和Grafana可以搭建监控系统，实时监测系统的性能指标，并通过可视化仪表板进行分析和报警   

12，应用程序级别的优化
除了以上策略外，还可以进行一些应用程序级别的优化来提高性能。   
例如：  
使用缓存技术减少对数据库或外部服务的访问。  
合理设置请求超时时间，避免长时间的等待和阻塞。  
使用异步处理和非阻塞的IO操作提高并发能力。   
使用分布式缓存和分布式计算技术扩展系统的处理能力。   
合理设计数据库和数据模型，避免数据冗余和复杂的关联查询。   
通过应用程序级别的优化，可以进一步提高系统的性能和响应速度。   


### 什么是缓存穿透？击穿？雪崩？如何解决
缓存穿透  
缓存穿透问题在一定程度上与缓存命中率有关。如果我们的缓存设计的不合理，缓存的命中率非常低，那么，数据访问的绝大部分压力都会集中在后端数据库层面。  

什么是缓存穿透  
如果在请求数据时，在缓存层和数据库层都没有找到符合条件的数据，也就是说，在缓存层和数据库层都没有命中数据，那么，这种情况就叫作缓存穿透。  

造成缓存穿透的主要原因就是：查询某个 Key 对应的数据，Redis 缓存中没有相应的数据，则直接到数据库中查询。数据库中也不存在要查询的数据，则数据库会返回空，而 Redis 也不会缓存这个空结果。这就造成每次通过这样的 Key 去查询数据都会直接到数据库中查询，Redis 不会缓存空结果。这就造成了缓存穿透的问题。  

解决方案  
既然我们知道了造成缓存穿透的主要原因就是缓存中不存在相应的数据，直接到数据库查询，数据库返回空结果，缓存中不存储空结果。  

那我们就自然而然的想到了第一种解决方案：就是把空对象缓存起来。当第一次从数据库中查询出来的结果为空时，我们就将这个空对象加载到缓存，并设置合理的过期时间，这样，就能够在一定程度上保障后端数据库的安全。  

第二种解决缓存穿透问题的解决方案：就是使用布隆过滤器，布隆过滤器可以针对大数据量的、有规律的键值进行处理。一条记录是不是存在，本质上是一个 Bool 值，只需要使用 1bit 就可以存储。  
我们可以使用布隆过滤器将这种表示是、否等操作，压缩到一个数据结构中。通过在server端存储一个布隆过滤器，将DB中包含的key放入布隆过滤器中，布隆过滤器能过滤掉那些一定不存在的数据请求。

缓存击穿
如果我们为缓存中的大部分数据设置了相同的过期时间，则到了某一时刻，缓存中的数据就会批量过期。

什么是缓存击穿
如果缓存中的数据在某个时刻批量过期，导致大部分用户的请求都会直接落在数据库上，这种现象就叫作缓存击穿。

可以使用下图来表示缓存击穿的线程。   
![image](../images/chapter_1/3.png)

造成缓存击穿的主要原因就是：我们为缓存中的数据设置了过期时间。如果在某个时刻从数据库获取了大量的数据，并设置了相同的过期时间，这些缓存的数据就会在同一时刻失效，造成缓存击穿问题。  

如何解决缓存击穿问题？  
对于比较热点的数据，我们可以在缓存中设置这些数据永不过期；也可以在访问数据的时候，在缓存中更新这些数据的过期时间；如果是批量入库的缓存项，我们可以为这些缓存项分配比较合理的过期时间，避免同一时刻失效。   

还有一种解决方案就是：使用分布式锁，保证对于每个 Key 同时只有一个线程去查询后端的服务，某个线程在查询后端服务的同时，其他线程没有获得分布式锁的权限，需要进行等待。不过在高并发场景下，这种解决方案对于分布式锁的访问压力比较大。  

缓存雪崩   
如果缓存系统出现故障，所有的并发流量就会直接到达数据库。

什么是缓存雪崩？  
如果在某一时刻缓存集中失效，或者缓存系统出现故障，所有的并发流量就会直接到达数据库。数据存储层的调用量就会暴增，用不了多长时间，数据库就会被大流量压垮，这种级联式的服务故障，就叫作缓存雪崩。

我们可以用下图来表示缓存雪崩的现象。   
![image](../images/chapter_1/4.png)

造成缓存雪崩的主要原因就是缓存集中失效，或者缓存服务发生故障，瞬间的大并发流量压垮了数据库。

如何解决缓存雪崩问题？   
解决缓存雪崩问题最常用的一种方案就是保证 Redis 的高可用，将 Redis 缓存部署成高可用集群（必要时候做成异地多活），可以有效的防止缓存雪崩问题的发生。

为了缓解大并发流量，我们也可以使用限流降级的方式防止缓存雪崩。例如，在缓存失效后，通过加锁或者使用队列来控制读数据库写缓存的线程数量。具体点就是设置某些 Key 只允许一个线程查询数据和写缓存，其他线程等待。则能够有效的缓解大并发流量对数据库打来的巨大冲击。

另外，我们也可以通过数据预热的方式将可能大量访问的数据加载到缓存，在即将发生大并发访问的时候，提前手动触发加载不同的数据到缓存中，并为数据设置不同的过期时间，让缓存失效的时间点尽量均匀，不至于在同一时刻全部失效。

#### 对于大流量的网站,您采用什么样的方法来解决各页面访问量统计问题
1、使用日志分析工具   
日志分析工具可以记录每一个用户访问网站的请求，并根据相应的日志信息生成报告。这种方法可以帮助网站管理员了解哪些页面被访问非常多、哪些页面被访问时长最长等关键指标。

2、使用计数器   
计数器是一种简单的工具，可以记录一个页面被访问的次数。但是，计数器的数据可能不够精确，因为有些用户可能使用不同的设备或者浏览器访问同一个页面。

3、使用JavaScript统计代码  
使用JavaScript统计代码：通过添加JavaScript统计代码到网站上，可以记录每一次页面被访问的信息。这种方法可以识别不同的用户和设备，并提供更准确的数据统计。

###  如果你是技术组长,所带团队任务进度无法完成你该如何解决?
如果在进度排满的前提下插入任务,你该如何保证总进度不延期?
如果有的工程师今天预定任务没有完成,你该如何解决?

首先，需要分析任务进度无法完成的原因，找到原因后，根据具体原因解决问题   
其实最重要的是要做好前期任务分配和计划，根据具体开发人员水平，对业务系统的了解程度，任务的难度，去分配任务，要避免随便插入任务，通常任务延期是因为上述的原因，但是更重要的需求的分析，充分预估任务时间

如果真因为意外延期，就需要合理调配人员去补完未完成的任务，前期的合理规划才能避免最大的问题

### 美图App上有上亿用户使用，为了深刻挖掘用户需求，需要设计一个日志手机系统，用于手机用户日常使用情况，请用知道的只是设计一套这样的日志手机系统。
假设，用户每次操作，点击美图App都将发起请求。   
请给出系统架构设计图，数据库存储方式，需要的机器量，以及能承载的QPS，尽可能详细的描述此系统的难点，解决方案。

这个是考察海量日志系统的搭建  
日志分为三部分  

1，接口请求日志   
使用nginx集群网关，写入nginx access.log，按小时，或者每10分钟分割日志，采用EFK（elasticsearch，filebeat，kibana）支持后端使用

2，用户画像日志   
设计好用户画像的字段，访问一个1像素的图片URL，采用get方式带参写入nginx access.log  
采用EFK（elasticsearch，filebeat，kibana）支持后端使用

3，客户端上传日志   
客户端上传日志需要支持断点上传，建议使用openresty来做客户端日志上传，其他还是EFK来做

总结：nginx是顶级的高性能网关，openresty也是基于nginx+luajit，保持高性能，只需要根据业务扩展不断增加机器即可，也可以采用美团开源的Logan的来做，客户端和后端服务器都有

### 简述一下PHP-FPM，如何确定一台机器应该开启多少个PHP进程？进程管理工具
```
ps -ef|grep php

或者查看php-fpm.ini的配置
```

###  给你256M的内存,对10G的文件进行排序(文件每行1个数字),如何实现？
将大文件分割成小块：读取大文件的一部分到内存中，并对这部分数据进行排序，然后将排序后的结果写入临时文件。

对每个小块进行排序：可以使用PHP的sort函数或者自定义排序算法对每个小块进行排序。

合并排序后的结果：使用归并排序（Merge Sort）算法来合并所有排序后的小块，最终得到整个文件的排序结果。

```php
// 读取大文件，分割成小块并排序
function sortChunks($inputFile, $chunkSize, $outputFile)
{
    $file = new SplFileObject($inputFile);
    $file->seek(PHP_INT_MAX); // 移动到文件末尾
    $totalLines = $file->key() + 1; // 获取文件的总行数
    $fileSize = $file->ftell(); // 获取文件大小
    $chunkLines = $chunkSize / $fileSize * $totalLines; // 计算每个小块的行数

    $chunks = [];
    $file = new SplFileObject($inputFile);
    while (!$file->eof()) {
        $chunk = [];
        for ($i = 0; $i < $chunkLines && !$file->eof(); $i++) {
            $chunk[] = $file->current();
            $file->next();
        }
        sort($chunk); // 对小块进行排序
        $chunks[] = $chunk;
    }

    // 合并排序后的结果
    $result = new SplFileObject($outputFile, 'w');
    $minHeap = new SplMinHeap();
    foreach ($chunks as $chunk) {
        foreach ($chunk as $line) {
            $minHeap->insert($line);
        }
    }
    foreach ($minHeap as $line) {
        $result->fwrite($line);
    }
}

// 对10G文件进行排序
$inputFile = 'input.txt';
$outputFile = 'output.txt';
$chunkSize = 256 * 1024 * 1024; // 256M

sortChunks($inputFile, $chunkSize, $outputFile);
//大差不差，有时间在测试
?>
```

###  一个10G的表,你用php程序统计某个字段出现的次数,思路是?
```php
//方法一 当处理大型文件时，PHP的SPL（Standard PHP Library）中的SplFileObject类非常有用，因为它允许我们以流式方式处理文件，而不必一次性将整个文件加载到内存中。以下是一个使用SPL编写的示例代码，用于统计某个字段出现的次数：
$filename = 'large_file.csv'; // 假设表格文件名为large_file.csv
$fieldIndex = 2; // 假设要统计的字段在表格中的索引，这里假设为第3列

$counts = [];
$file = new SplFileObject($filename);
$file->setFlags(SplFileObject::READ_CSV);
foreach ($file as $row) {
    $fieldValue = $row[$fieldIndex];
    if (!isset($counts[$fieldValue])) {
        $counts[$fieldValue] = 1;
    } else {
        $counts[$fieldValue]++;
    }
}

// 输出统计结果
foreach ($counts as $value => $count) {
    echo "Value: $value, Count: $count\n";
}

//方法二 处理10G大小的表格需要谨慎处理，因为一次性加载整个表格到内存中是不现实的。为了处理这么大的数据集，我们需要使用流式处理（streaming processing）的方法，逐行读取文件并逐行处理数据。
$filename = 'large_file.csv'; // 假设表格文件名为large_file.csv
$fieldIndex = 2; // 假设要统计的字段在表格中的索引，这里假设为第3列

$counts = [];
if (($handle = fopen($filename, "r")) !== FALSE) {
    while (($data = fgetcsv($handle)) !== FALSE) {
        $fieldValue = $data[$fieldIndex];
        if (!isset($counts[$fieldValue])) {
            $counts[$fieldValue] = 1;
        } else {
            $counts[$fieldValue]++;
        }
    }
    fclose($handle);
}

// 输出统计结果
foreach ($counts as $value => $count) {
    echo "Value: $value, Count: $count\n";
}

```
###  给你一个mysql配置文件,用你认为最佳的编程语言解析该文件?
用什么语言无所谓，这里用php演示
```php
$config = parse_ini_file('D:\phpstudy_pro\Extensions\MySQL8.0.12\my.ini');
print_r($config);
Array
(
    [default-character-set] => utf8
    [port] => 3306
    [default_authentication_plugin] => mysql_native_password
    [basedir] => D:/phpstudy_pro/Extensions/MySQL8.0.12/
    [datadir] => D:/phpstudy_pro/Extensions/MySQL8.0.12/data/
    [character-set-server] => utf8
    [default-storage-engine] => MyIsam
    [collation-server] => utf8_unicode_ci
    [init_connect] => SET NAMES utf8
    [innodb_buffer_pool_size] => 64M
    [innodb_flush_log_at_trx_commit] => 1
    [innodb_lock_wait_timeout] => 120
    [innodb_log_buffer_size] => 4M
    [innodb_log_file_size] => 256M
    [interactive_timeout] => 120
    [join_buffer_size] => 2M
    [key_buffer_size] => 32M
    [log-error] => D:/phpstudy_pro/Extensions/MySQL8.0.12/data
    [log_error_verbosity] => 1
    [max_allowed_packet] => 16M
    [max_connections] => 100
    [max_heap_table_size] => 64M
    [myisam_max_sort_file_size] => 64G
    [myisam_sort_buffer_size] => 32M
    [read_buffer_size] => 512kb
    [read_rnd_buffer_size] => 4M
    [server_id] => 1
    [skip-external-locking] => 1
    [sort_buffer_size] => 256kb
    [table_open_cache] => 256
    [thread_cache_size] => 16
    [tmp_table_size] => 64M
    [wait_timeout] => 120
    [sql_mode] => STRICT_TRANS_TABLES,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION
)
```

### 简述如何实现单点登录
单点登录 SSO，核心概念就是单一凭证，多点登录，被登录就干掉原来的凭证

方案一：使用session_id
登录的时候吧session_id存到数据库，redis等映射一下用户user_id，如果有其他登录就更新session_id，原来的登录的就失效了，用户状态认证可以挂在路由中间件，或者aop上

方案二：使用token
和方案一几乎一样，多用于前后分离的接口权限token验证，原理一样

###   写一个函数生成订单号。
要求:订最可以动态支持以指定字将事开头的订单号、订单可以动态支持以指定字符申结尾的订单号，每次生成的订单必须是唯一《重复的概率小于100万分之一，订单号的长度在 1025 位之间。为了保证订单的难一性，可以增加其他参数参与生成订单号，比如用户刘D。


设计思路的话有几种：  
1，有意义的位数的订单号   
日期+订单来源+支付类型+业务标记+用户ID+自递增数   
这样就比较一目了然，也是很常见的 设计方案  

2，可以反解的订单号，本身一眼是看不出你订单的意义
可以通过反解订单知道此订单的情况，这不是和方案1一样吗？方案一会暴露系统的订单设计意义，方案可能会涉及到加密等问题，为了数据安全考虑   

3，无意义的订单号为了处理并发，有些情况下，为了巨大的并发量会设计一个算法来生产订单号的接口，直接使用

4，使用redis，mysql锁机制做自增数，一个内部调用的一个服务这样然后可以配合任意的前缀

```php
namespace App\Services\Admin;
use DateTime;
class GeneratorService
{
    //订单key前缀
    const ORDER = 'Z_';
    //支付key前缀
    const DOPAY = 'PAY_';
    const KEY_LENGTH = 27;
    // 返回数据固定长度 29
    public static function getRandKey()
    {
        list($usec, $sec) = explode(" ", microtime());
        list($zero, $u) = explode('.', $usec);
        $time = date('YmdHis', $sec) . $u;
        //随机数
        $randval = rand(100, 999) . rand(100, 999);
        return $time . $randval;
    }
    //算法明发性能一般，线上建议优化
    public static function getNewRandKey()
    {
        $dateTime = new DateTime();
        $time = $dateTime->format('YmdHisu');
        //随机数
        $randval = rand(100, 999) . rand(100, 999);
        return $time . $randval;
    }
    public static function getUniqKey(string $format = 'YmdHisu', string $prefix = '')
    {
        $dateTime = new DateTime();
        $time = $dateTime->format($format);
        $randval = uniqid();

        return empty($prefix) ? $time . $randval : $prefix . $time . $randval;
    }
    //通用订单号生产
    public static function getOrderKey()
    {
        return self::ORDER . self::getNewRandKey();
    }
    //通用支付订单号生产
    public static function getPayKey()
    {
        return self::DOPAY . self::getNewRandKey();
    }
    public static function getShortKey()
    {
        return strtoupper(uniqid() . rand(100, 999));
    }
}

唯一订单就使用 getShortKey生产订单号
```

###  写一个函数计算某一笔订单的计息天数。
说明:开始计息日期一天到期日期不，比如一笔订单的计息日期是2016-04-19 23:59:59到期日期是2016-05-20 23:59:59.  
那2016-04-19算一天面2016-05-20不算  
要求。支持时间数，支持从今天到指定日期的计息天数的计算
```php
function calculateInterestDays($startDate, $endDate) {
    $startDateTime = strtotime($startDate);
    $endDateTime = strtotime($endDate);

    // 计算两个日期之间的秒数差
    $diffInSeconds = $endDateTime - $startDateTime;
    // 转换为天数
    $days = $diffInSeconds / (60 * 60 * 24);
    // 如果开始日期是今天，则不算一天
    if ($startDateTime == strtotime(date('Y-m-d'))) {
        $days -= 1;
    }
    // 返回计息天数
    return ceil($days);
}
```

###  给你两个路径a和b,写一个算法或思路计算a和b差距几层并显示a和b的交集?
```php
function diffLevelAndIntersection($pathA, $pathB) {
    $arrA = explode('/', $pathA);
    $arrB = explode('/', $pathB);
    $lenA = count($arrA);
    $lenB = count($arrB);
    $diffLevel = 0;
    // 比较两个路径数组的每个元素
    for ($i = 0; $i < $lenA && $i < $lenB; $i++) {
        if ($arrA[$i] != $arrB[$i]) {
            $diffLevel = $lenA - $i;
            break;
        }
    }
    // 获取a和b的交集
    $intersection = array_slice($arrA, 0, $lenA - $diffLevel);

    return array('diffLevel' => $diffLevel, 'intersection' => implode('/', $intersection));
}

$pathA = '/a/b/c/d/e/f/g';
$pathB = '/a/b/c/x/y/z';
$result = diffLevelAndIntersection($pathA, $pathB);
echo '差距层数：' . $result['diffLevel'] . '<br>';
echo '交集：' . $result['intersection'];
// 输出：差距层数：4 交集：/a/b/c
```

###  给你一个url,在nginx配置一下rewrite指定到某个具体路径?
```php
server {
    listen 80;
    server_name example.com;

    location /old/path {
        rewrite ^/old/path/(.*)$ /new/path/$1 permanent;
    }
    # 其它配置...
}

在上面的示例中，当用户访问 http://example.com/old/path 时，Nginx 服务器会将请求重定向到 http://example.com/new/path。
这里的 rewrite 指令使用了正则表达式来匹配 URL，并将匹配到的部分替换为新的路径。

请注意，permanent 关键字表示将执行永久重定向（HTTP 301），如果你需要临时重定向（HTTP 302），可以使用 redirect 关键字。
```

###  php在2011年底出现hash碰撞,hash碰撞原理为? 如何进行修复?（古老的问题）
2011年底，PHP的哈希函数md5和sha1出现了碰撞漏洞。哈希碰撞是指两个不同的输入值经过哈希函数计算后得到相同的哈希值。这种情况可能会导致安全问题，比如在密码哈希存储中，攻击者可以通过构造特定的输入来绕过密码验证。

修复哈希碰撞漏洞的方法主要有两种：

使用更安全的哈希算法：对于md5和sha1这样已经出现碰撞漏洞的哈希算法，可以选择更安全的哈希算法，如sha256、sha512或者bcrypt等。这些算法具有更高的抗碰撞能力和更强的安全性。

添加盐值：在哈希存储密码时，可以为每个密码添加一个随机的盐值，然后再进行哈希计算。这样即使相同的密码输入，由于盐值不同，也会得到不同的哈希值，增加了碰撞的难度。

在PHP中，可以使用password_hash()函数来进行密码哈希，并且该函数已经内置了盐值的处理。建议使用该函数来代替md5和sha1等容易发生碰撞的哈希函数。

示例代码：
```php
$password = 'password123';
$hashedPassword = password_hash($password, PASSWORD_DEFAULT);
```
在使用哈希函数时，务必注意选择合适的算法，并结合盐值来提高安全性。

在 PHP >= 5.3.9, >= 5.4.0RC4 中
```php
<?php
$size = pow(2, 16);
$startTime = microtime(true);
$array = array();
for ($key = 0, $maxKey = ($size - 1) * $size; $key <= $maxKey; $key += $size) {
    $array[$key] = 0;
}
$endTime = microtime(true);
echo '插入 ', $size, ' 个恶意的元素需要 ', $endTime - $startTime, ' 秒', "\n";
$startTime = microtime(true);
$array = array();
for ($key = 0, $maxKey = $size - 1; $key <= $maxKey; ++$key) {
    $array[$key] = 0;
}
$endTime = microtime(true);

echo '插入 ', $size, ' 个普通元素需要 ', $endTime - $startTime, ' 秒', "\n";
上面的例子, 在我的机器上的执行结果如下:

插入 65536 个恶意的元素需要 43.1438360214 秒
插入 65536 个普通元素需要 0.0210378170013 秒
```
这个差别是不是很夸张?!
我在上一篇文章中介绍过, 经过特殊构造的键值, 使得PHP每一次插入都会造成Hash冲突, 从而使得PHP中array的底层Hash表退化成链表:

这样在每次插入的时候PHP都需要遍历一遍这个链表, 大家可以想象, 第一次插入, 需要遍历0个元素, 第二次是1个, 第三次是3个, 第65536个是65535个, 那么总共就需要65534*65535/2=2147385345次遍历....      
那么, 这个键值是怎么构造的呢?
在PHP中,如果键值是数字, 那么Hash的时候就是数字本身, 一般的时候都是, index & tableMask. 而tableMask是用来保证数字索引不会超出数组可容纳的元素个数值, 也就是数组个数-1.   
PHP的Hashtable的大小都是2的指数, 比如如果你存入10个元素的数组, 那么数组实际大小是16, 如果存入20个, 则实际大小为32, 而63个话, 实际大小为64. 当你的存入的元素个数大于了数组目前的最多元素个数的时候, PHP会对这个数组进行扩容, 并且从新Hash.  
现在, 我们假设要存入64个元素(中间可能会经过扩容, 但是我们只需要知道, 最后的数组大小是64, 并且对应的tableMask为63:0111111), 那么如果第一次我们存入的元素的键值为0, 则hash后的值为0, 第二次我们存入64, hash(1000000 & 0111111)的值也为0, 第三次我们用128, 第四次用192... 就可以使得底层的PHP数组把所有的元素都Hash到0号bucket上, 从而使得Hash表退化成链表了.   
当然, 如果键值是字符串的话, 就稍微比较麻烦一些了, 但是PHP的Hash算法是开源的, 已知的, 所以有心人也可以做到  
解决办法是： 给哈希函数加上随机值  
```
rand_number = rand();
H(x) = (rand_number + x) % 10
```

### 如何提高缓存命中率? 如何对缓存进行颗粒化?
提高缓存命中率的方法   
将高频读取且时效性不高的的数据缓存到Redis，读取次数越多，命中率越高；  
设置合适的key过期策略，在相同Key和相同请求的情况下，缓存时间越长，命中率越高；   
设置合适的缓存更新策略，更新数据缓存值比数据清理后再插入新的值命中率更高；   
设置合适的缓存粒度大小，粒度越小，命中率会越高，同时也能降低bigkey的风险，但也会增加系统复杂度；  

颗粒化规划建议：按业务创建key，但是注意不要搞大key   
```
item:hot:id value   
item:all:id value    
order:all:id value   
user:token value  
```
### 假如两个单链表相交,写一个最优算法计算交点位置,说思路也可以?
```php
class ListNode {
    public $val;
    public $next;
    function __construct($val) {
        $this->val = $val;
        $this->next = null;
    }
}

function getIntersectionNode($headA, $headB) {
    $p1 = $headA;
    $p2 = $headB;

    while ($p1 !== $p2) {
        $p1 = $p1 == null ? $headB : $p1->next;
        $p2 = $p2 == null ? $headA : $p2->next;
    }
    return $p1;
}
我们使用了双指针的方法来遍历两个链表。我们分别初始化两个指针 p1和p2 分别指向链表 list1和list2 的头部。然后，我们开始遍历链表，当其中一个指针到达链表的末尾时，我们将其重定向到另一个链表的头部。
这样，当两个指针相遇时，它们所指向的节点就是它们的交点。 这个算法的时间复杂度是 O(m+n)，其中 m 和 n 分别是两个链表的长度。这是一个非常高效的算法，可以快速找到两个单链表的交点位置。
```


### 类静态方法和实例化类方法比较及优缺点
![image](../images/chapter_1/5.png)

静态方法  
静态的内存空间是固定的，相对来说更省资源。  
创实例的创一个实例就要开辟一个新内存，耗费资源 静态方法属于类所有，类实例化前即可使用；  
静态方法只能访问类中的静态成员；  
static内部只能出现static变量和其他static方法!而且static方法中还不能使用this等关键字，因为它是属于整个类；  
静态方法和静态变量创建后始终使用同一块内存，而使用实例的方式会创建多个内存。   

普通方法  
可以访问类中的任何成员， 因为静态方法在类实例化前就可以使用，而类中的非静态变量必须在实例化之后才能分配内存；   
静态方法效率上要比实例化高，静态方法的缺点是不自动进行销毁，而实例化的则可以做销毁；   

主要区别   
静态方法在创建对象前就可以使用了，非静态方法必须通过new出来的对象调用。 

静态方法可以通过 类名::方法名直接调用。普通方法需要创建一个实例，也就是new一个对象，然后通过 对象名->方法名的方式来调用 静态类只能包含静态成员，否则会抛出编译错误；

非静态类既可以包含非静态成员也可以包含静态成员 静态类是不能实例化,之所以不能实例化,并且编译器不会在类型中 生成一个实例的构造函数，从而导致静态类不能实例化；   

非静态类可以，并且静态成员的访问只能通过类来进行访问，因为静态成员是属于类的。   
 
###  用php实现一个双向队列
使用 PHP 的 SPL（Standard PHP Library）中的 SplDoublyLinkedList 类可以实现双向队列。
```php
$deque = new SplDoublyLinkedList();
// 添加元素到队列前端
$deque->unshift(1);
$deque->unshift(2);
// 添加元素到队列后端
$deque->push(3);
$deque->push(4);
// 从队列前端移除元素
echo $deque->shift(); // 2
// 从队列后端移除元素
echo $deque->pop(); // 4
// 获取队列前端元素
echo $deque->bottom(); // 1
// 获取队列后端元素
echo $deque->top(); // 3
// 获取队列长度
echo $deque->count(); // 1
// 判断队列是否为空
echo $deque->isEmpty() ? 'Empty' : 'Not Empty'; // Not Empty
```
在以上示例中，我们使用了 `SplDoublyLinkedList` 类来实现双向队列。  
我们可以使用 unshift 方法向队列前端添加元素，使用 push 方法向队列后端添加元素，使用 shift 方法从队列前端移除元素，使用 pop 方法从队列后端移除元素，使用 bottom 方法获取队列前端元素，使用 top 方法获取队列后端元素，使用 count 方法获取队列长度，使用 isEmpty 方法判断队列是否为空。
```php
class Deque {
    private $queue;
    public function __construct() {
        $this->queue = array();
    }
    public function addFront($item) {
        array_unshift($this->queue, $item);
    }
    public function addRear($item) {
        array_push($this->queue, $item);
    }
    public function removeFront() {
        if ($this->isEmpty()) {
            return null;
        }
        return array_shift($this->queue);
    }
    public function removeRear() {
        if ($this->isEmpty()) {
            return null;
        }
        return array_pop($this->queue);
    }
    public function peekFront() {
        return $this->isEmpty() ? null : $this->queue[0];
    }
    public function peekRear() {
        return $this->isEmpty() ? null : $this->queue[count($this->queue) - 1];
    }
    public function size() {
        return count($this->queue);
    }
    public function isEmpty() {
        return empty($this->queue);
    }
}
```

###  curl中如何伪造浏览器信息及登录cookies信息？
使用 cURL 发送 GET 请求，并设置了 User-Agent 和 Cookie 请求头信息：  
```php
$url = 'http://example.com';
$ch = curl_init($url);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);

// 设置 User-Agent 请求头信息
curl_setopt($ch, CURLOPT_USERAGENT, 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.36');

// 设置 Cookie 请求头信息
$cookies = 'sessionid=1234567890abc';
curl_setopt($ch, CURLOPT_COOKIE, $cookies);

$response = curl_exec($ch);
curl_close($ch);

echo $response;
```
我们使用 curl_setopt 函数设置了 CURLOPT_USERAGENT 和 CURLOPT_COOKIE 选项，分别用于设置 User-Agent 和 Cookie 请求头信息。   
这里我们设置了一个假的 User-Agent 和一个假的 Cookie，以模拟浏览器信息和登录状态。

### 如何防止SQL注入
1， 使用预处理语句：使用PDO或mysqli扩展来创建预处理语句，这样可以将SQL查询和参数分开，从而避免注入攻击。

2， 使用参数化查询：通过将用户输入的数据作为参数传递给SQL查询，而不是将其直接拼接到查询语句中，可以有效地防止SQL注入。

3， 过滤输入数据：对用户输入的数据进行过滤和验证，确保只有合法的数据才能被用于构造SQL查询。

4， 使用ORM框架：使用ORM框架（如Doctrine、Eloquent等）可以帮助开发人员更容易地避免SQL注入攻击，因为这些框架通常会自动处理输入数据的安全性。

5， 限制数据库权限：确保数据库用户只有必要的权限，避免使用具有过高权限的数据库用户来执行查询操作。

###  web不安全因素有哪些? 分别如何防范? 
Web应用程序可能面临多种安全威胁和风险，以下是一些常见的Web不安全因素以及相应的防范方法：

1，跨站脚本攻击（XSS）：
   - 防范方法：对用户输入进行严格的过滤和验证，使用htmlspecialchars()等函数对输出的内容进行编码，使用CSP（内容安全策略）来限制页面中可执行的脚本，对Cookie设置HttpOnly属性以防止脚本访问。

2， 跨站请求伪造（CSRF）：
   - 防范方法：使用CSRF令牌（Token）来验证请求的合法性，验证请求来源是否合法，对于敏感操作需要进行双重确认或使用验证码，限制敏感操作的访问权限。

3， SQL注入攻击：
   - 防范方法：使用参数化查询或预编译语句来构建SQL查询，对用户输入进行严格的验证和过滤，避免拼接SQL语句。

4，会话劫持：
   - 防范方法：使用HTTPS来加密会话数据传输，使用安全的会话管理机制，如会话标识的定时更新和验证。

5， 不安全的文件上传：
   - 防范方法：对上传的文件进行严格的验证和过滤，限制文件类型和大小，将上传的文件存储在安全的位置，不允许直接执行上传的文件。

6， 不安全的身份验证和授权：
   - 防范方法：使用多因素身份验证，强密码策略，加密凭证传输，正确配置角色授权和权限管理。

7， 信息泄露：
   - 防范方法：对敏感信息进行加密存储和传输，限制对敏感信息的访问权限，定期进行安全审计和漏洞扫描。

8， 不安全的第三方组件：
   - 防范方法：定期更新和维护第三方组件，及时应用第三方组件的安全补丁和更新，审查第三方组件的安全性和可靠性。

9， 不安全的跨域资源共享（CORS）：
   - 防范方法：正确配置CORS策略，限制跨域请求的来源和访问权限。

10， 不安全的数据传输：
   - 防范方法：使用HTTPS加密协议来保护数据传输的安全性和完整性。

这些是一些常见的Web不安全因素以及相应的防范方法，Web开发人员和安全专家需要根据具体情况采取相应的安全措施和防护措施，以保护Web应用程序的安全。

### XSS、CSRF的原理和应对方案
XSS（跨站脚本攻击）原理和应对方案：   
原理：XSS攻击是指攻击者通过在网页中注入恶意脚本代码，使用户在浏览网页时执行这些恶意代码，从而获取用户的敏感信息或利用用户的身份进行恶意操作。攻击者通常会利用网页中的输入框、URL参数等来注入恶意脚本。

应对方案：防范XSS攻击的方法包括对用户输入进行过滤和转义、使用htmlspecialchars()等函数对输出的内容进行编码、使用CSP（内容安全策略）来限制页面中可执行的脚本、对Cookie设置HttpOnly属性以防止脚本访问、对用户输入进行严格的验证和白名单过滤等。

CSRF（跨站请求伪造）原理和应对方案：  
原理：CSRF攻击是指攻击者利用用户已登录的身份，在用户不知情的情况下发送恶意请求，以执行某些操作（如转账、更改密码等）。攻击者通常会通过诱导用户访问恶意网页或点击恶意链接来实施攻击。

应对方案：防范CSRF攻击的方法包括使用CSRF令牌（Token）来验证请求的合法性，验证请求来源是否合法，对于敏感操作需要进行双重确认或使用验证码，限制敏感操作的访问权限等。

总的来说，防范XSS和CSRF攻击的关键在于对用户输入进行严格的过滤和验证，并采取相应的安全措施来限制恶意操作的发生。


### 列出你所知道的5种设计模式并用单例模式(Singleton)创建一个demo
1， 单例模式(Singleton Pattern)   
单例模式主要用于确保一个类只有一个实例化对象，并且全局可以访问这个对象。在PHP中，可以通过使用私有静态变量和静态方法实现单例模式。

2， 工厂模式(Factory Pattern)   
工厂模式用于创建对象的过程，将对象的实例化过程封装在一个工厂类中。在PHP中，可以通过定义一个工厂类来实现工厂模式。

3， 抽象工厂模式(Abstract Factory Pattern)   
抽象工厂模式是一种类似于工厂模式的创建对象的模式，但它的对象是一组相关的对象，而不是单个对象。在PHP中，可以通过定义一个抽象工厂类和一组具体的工厂类来实现抽象工厂模式。

4， 观察者模式(Observer Pattern)   
观察者模式用于实现对象之间的一对多依赖关系。当一个对象的状态改变时，它的所有依赖对象都会收到通知并自动更新。在PHP中，可以通过使用SplObserver和SplSubject接口来实现观察者模式。

5， 适配器模式(Adapter Pattern)   
适配器模式用于将一个类的接口转换成另一个类的接口，使得两个类可以相互兼容工作。在PHP中，可以通过定义一个适配器类来实现适配器模式。

6， 装饰器模式(Decorator Pattern)   
装饰器模式用于动态地给一个对象添加一些额外的功能。在PHP中，可以通过定义一个基础类和一组装饰器类来实现装饰器模式。

7， 迭代器模式(Iterator Pattern)   
迭代器模式用于提供一种顺序访问一个聚合对象中各个元素的方法，而不暴露其内部实现。在PHP中，可以通过实现Iterator接口来实现迭代器模式。

8， 策略模式(Strategy Pattern)   
策略模式用于将一组算法封装起来，并使它们可以互相替换。在PHP中，可以通过定义一组策略类和一个上下文类来实现策略模式。

9， 模板方法模式(Template Method Pattern)  
模板方法模式用于在一个方法中定义一个算法的骨架，而将一些步骤的具体实现延迟到子类中。在PHP中，可以通过定义一个抽象类和一组具体子类来实现模板方法模式。
```php
class Singleton {
    private static $instance;
    private function __construct() {
        // 私有构造函数，防止外部实例化
    }
    public static function getInstance() {
        if (self::$instance === null) {
            self::$instance = new Singleton();
        }
        return self::$instance;
    }
    public function someBusinessLogic() {
        // 一些业务逻辑
    }
}
// 使用示例
$singleton1 = Singleton::getInstance();
$singleton2 = Singleton::getInstance();

var_dump($singleton1 === $singleton2); // 输出 true，说明两个变量指向同一个实例
```

### 请用php写出一个冒泡排序，要求大数在前，小数在后(1,3,5,67,2,88,9,4,97,32,45,56,18,7,53)
```php
$arr = array(1,3,5,67,2,88,9,4,97,32,45,56,18,7,53);

function bubbleSort($arr)
{
    for ($len = count($arr), $n = 0; $n < $len - 1; $n++) {
        for ($m = 0; $m < $len - $n - 1; $m++) {
            if ($arr[$m] < $arr[$m + 1]) {
                $temp = $arr[$m + 1];
                $arr[$m + 1] = $arr[$m];
                $arr[$m] = $temp;
            }
        }
    }
    return $arr;
}
print_r(bubbleSort($arr));
```

### 请简单描述一下nosql技术，和sql比有什么优势、劣势?
关系数据库的优点    
1数据结构清晰：关系数据库使用表格来存储数据，具有明确的数据结构，易于理解和管理。  
2数据一致性：关系数据库使用事务管理，可以确保数据的一致性和完整性。  
3SQL语言：关系数据库使用SQL语言，可以方便地查询和操作数据。  
4成熟的生态系统：关系数据库有成熟的生态系统和广泛的支持，包括各种工具、框架和技术。  

NoSQL数据库的优点    
1高可扩展性：NoSQL数据库可以轻松地扩展到数百台服务器，以应对大规模数据存储和管理的需求。
2高性能：NoSQL数据库采用分布式存储和查询，可以实现高性能的数据访问和处理。  
3灵活的数据模型：NoSQL数据库可以使用各种数据模型，如文档、键值对、图形等，以满足不同的数据存储和管理需求。  
4低成本：NoSQL数据库通常是开源的，可以免费使用，降低了数据存储和管理的成本。

关系数据库的缺点
1不适合大规模数据存储：关系数据库通常不适合存储大规模、高并发的数据，因为它们的性能和可扩展性有限。   
2高成本：关系数据库通常需要高昂的许可证费用和硬件成本，增加了数据存储和管理的成本。  
3难以处理非结构化数据：关系数据库通常只适合处理结构化数据，难以处理非结构化数据，如图像、视频和音频等。  

NoSQL数据库的缺点   
1数据一致性难以保证：NoSQL数据库通常采用最终一致性模型，难以保证数据的一致性。    
2缺乏标准化：NoSQL数据库缺乏标准化，不同的数据库之间可能存在不兼容的问题。   
3学习成本高：NoSQL数据库通常使用不同的查询语言和数据模型，需要学习新的技术和工具。    

### 一些PHP编译时的configure参数。
```php
一些编译php时的configure 参数  
./configure  
–prefix=/usr/local/php                      php 安装目录  
–with-apxs2=/usr/local/apache/bin/apxs  
–with-config-file-path=/usr/local/php/etc      指定php.ini位置  
–with-mysql=/usr/local/mysql           mysql安装目录，对mysql的支持  
–with-mysqli=/usr/local/mysql/bin/mysql_config    mysqli文件目录,优化支持  
–enable-safe-mode                              打开安全模式  
–enable-ftp                                 打开ftp的支持  
–enable-zip                                 打开对zip的支持  
–with-bz2                    打开对bz2文件的支持  
–with-jpeg-dir                                 打开对jpeg图片的支持  
–with-png-dir                                 打开对png图片的支持  
–with-freetype-dir              打开对freetype字体库的支持  
–without-iconv                关闭iconv函数，种字符集间的转换  
–with-libxml-dir                 打开libxml2库的支持  
–with-xmlrpc              打开xml-rpc的c语言  
–with-zlib-dir                                 打开zlib库的支持  
–with-gd                                    打开gd库的支持  
–enable-gd-native-ttf               支持TrueType字符串函数库  
–with-curl                      打开curl浏览工具的支持  
–with-curlwrappers                 运用curl工具打开url流  
–with-ttf                      打开freetype1.*的支持，可以不加了  
–with-xsl            打开XSLT 文件支持，扩展了libxml2库 ，需要libxslt软件  
–with-gettext                      打开gnu 的gettext 支持，编码库用到  
–with-pear            打开pear命令的支持，php扩展用的  
–enable-calendar             打开日历扩展功能  
–enable-mbstring                  多字节，字符串的支持  
–enable-bcmath                  打开图片大小调整,用到zabbix监控的时候用到了这个模块  
–enable-sockets                  打开 sockets 支持  
–enable-exif                      图片的元数据支持  
–enable-magic-quotes               魔术引用的支持  
–disable-rpath                     关闭额外的运行库文件  
–disable-debug                  关闭调试模式  
–with-mime-magic=/usr/share/file/magic.mime      魔术头文件位置  
cgi方式安装才用的参数  
–enable-fpm                     打上php-fpm 补丁后才有这个参数，cgi方式安装的启动程序  
–enable-fastcgi                  支持fastcgi方式启动php  
–enable-force-cgi-redirect             同上 ,帮助里没有解释  
–with-ncurses                     支持ncurses 屏幕绘制以及基于文本终端的图形互动功能的动态库  
–enable-pcntl           freeTDS需要用到的，可能是链接mssql 才用到  
mhash和mcrypt算法的扩展  
–with-mcrypt                     算法  
–with-mhash                     算法  
–with-gmp  
–enable-inline-optimization  
–with-openssl           openssl的支持，加密传输时用到的  
–enable-dbase  
–with-pcre-dir=/usr/local/bin/pcre-config    perl的正则库案安装位置  
–disable-dmalloc  
–with-gdbm                    dba的gdbm支持  
–enable-sigchild  
–enable-sysvsem  
–enable-sysvshm  
–enable-zend-multibyte              支持zend的多字节  
–enable-mbregex  
–enable-wddx  
–enable-shmop  
–enable-soap  
```

### 使用7行内代码判断一个字符串是否是合法的日期模式:2018-01-115:15:55。
```php
<?php
$time = "2022-01-01 12:00:00";
$format = "Y-m-d H:i:s";
 
$date = date_create_from_format($format, $time);
if ($date && date_format($date, $format) === $time) {
    echo "时间格式合法";
} else {
    echo "时间格式不合法";
}
?>
```

### 您写过的 PHP 框架的特点，主要解决什么问题，与其他框架的不同点。
### 请写出你常用的PHP框架，并且描述其功能、性能和先进性
thinkphp,laravel,webman，hyperf等现在基本大同小异都是使用的Symfony和laravel的orm组件
没什么大的区别了  
但是webman基于workerman，hyperf基于swoole在网络编程上区别还是比较大，两个高性能  

workerman和swoole都是php socket 服务器框架，都支撑长衔接、tcp和udp、websocket、异步、分布式布置等    
workerman纯php写的，swoole是 php的c扩大，机能一定更高，百度、腾讯不少产物的server就是基于swoole的  
workerman上手更快，文档更雄厚，社区活泼，社区基础做到有问必答。 (引荐进修： workerman教程)
机能上Swoole毕竟是C言语开发的，在某些处所如内存治理、数据结构、通信协议剖析上一定要比PHP开发的workerman高，对入门的要求相对也高一点   