### 您写过的 PHP 框架的特点，主要解决什么问题，与其他框架的不同点。
thinkphp,laravel,webman，hyperf等现在基本大同小异都是使用的Symfony和laravel的orm组件
没什么大的区别了  
但是webman基于workerman，hyperf基于swoole在网络编程上区别还是比较大，两个高性能 


|   | laravel  | webman  | hyperf  | thinkphp  |
| ------------ | ------------ | ------------ | ------------ |------------ |
|流行程度 | 国内流行，欧洲特别是法国，美国，日本很多使用  | 主要在国内流行，少量国外使用  | 主要国内流行，少量国外使用  | 国内流行，国外俄罗斯有使用 |
|性能   | fpm多进程模式，性能一般，偏差  | 同步阻塞多进程模式，性能很好web第一梯队  |  协成支持异步并发，性能很好web第一梯队 |fpm多进程模式，性能一般 |
|安全性   | 安全性较好，有laravel和symfony社区即时修复，漏洞较少  | 安全性一般，使用laravel组件较多，漏洞较少  |安全性一般，使用laravel组件较多，漏洞较少 | 漏洞较多 |
|第三方插件扩展   | 非常丰富  | 目前社区在积极发展，常用组件都有  | 目前社区在积极发展，常用组件都有  | 组件较为 丰富，但是兼容性较差 |
|上手难度(满分十星)| 六颗星  | 七颗星  | 八颗星  | 四颗星 |
|社区活跃度  | 国内外社区活跃  | 国内社区活跃  | 国内社区活跃  | 国内社区活跃 |
|文档完善程度（官方文档）|  中英文均有很完善  |  中英文均有很完善  |  中英文均有很完善  |中文文档 |
|社区支持  | qq群，微信群，论坛  | qq群，微信群，论坛  | qq群，微信群，论坛  | qq群，微信群，论坛 |
|向下兼容性和升级   | 破坏性升级较少，兼容性较好  | 破坏性升级一般，兼容性一般  | 破坏性升级一般，兼容性一般 | 破坏性升级多，兼容性较差   |
|开发体验(10分满分)| 9分  | 8.5分  | 8分  |  6.5分  |
|框架基础架构  | 纯PHP开发  |使用php扩展上workerman扩展框架  |基于c++和汇编（boost Coroutine库）开发的swoole的扩展框架  | 纯PHP开发   |
|框架成熟度   | 非常成熟的企业级框架  | 较为成熟的企业级框架  | 成熟度一般的企业级框架  | 很流行的开发框架 |
|框架维护与升级   | 较为容易  | 较为容易  | 一般  |  一般  |


开发体验小结：
如果不习惯异步开发习惯，那么laravel是首选，需要性能的话，那么推荐webman
如果需要很多异步任务的话，比如发批量邮件，批量推送，批量短信，批量消息等，阻塞会大大延迟任务时间，推荐hyperf
swoole和go很像，会swoole写go会很大帮助，hyper就像使用laravel组件封装而成的一个版本
webman也是基于workerman使用很多laravel组件的版本

如果对laravel理解较好，那么laravel，webman，hyperf三者差不多，差异在于底层webman是多进程的阻塞模式，laravel是传统fpm多进程模式，hyperf是协成异步模式。

企业开发推荐优先laravel，快速上手thinkphp。

c++20加入了原生协程，不知道swoole官方会继续使用boost的库，还是使用c++原生协程，大概率不会迁移不然成本过高。

一点参考项目代码规范：   
laravel cms https://gitee.com/open-php/zx-laravel-cms   
webman cms https://gitee.com/open-php/zx-webman-cms   
hyperf cms https://gitee.com/open-php/zx-hyperf-cms   
Goravel cms https://gitee.com/open-php/zx-goravel-cms   

### 请写出你常用的PHP框架，并且描述其功能、性能和先进性
Workerman是一款纯PHP开发的开源高性能的PHP 应用容器。  
Workerman不是重复造轮子，它不是一个MVC框架，而是一个更底层更通用的服务框架，你可以用它开发tcp代理、梯子代理、做游戏服务器、邮件服务器、ftp服务器、甚至开发一个php版本的redis、php版本的数据库、php版本的nginx、php版本的php-fpm等等。Workerman可以说是PHP领域的一次创新，让开发者彻底摆脱了PHP只能做WEB的束缚。

实际上Workerman类似一个PHP版本的nginx，核心也是多进程+Epoll+非阻塞IO。Workerman每个进程能维持上万并发连接。由于本身常驻内存，不依赖Apache、nginx、php-fpm这些容器，拥有超高的性能。同时支持TCP、UDP、UNIXSOCKET，支持长连接，支持Websocket、HTTP、WSS、HTTPS等通讯协议以及各种自定义协议。拥有定时器、异步socket客户端、异步Redis、异步Http、异步消息队列等众多高性能组件。  

Swoole 是一个使用 C++ 语言编写的基于异步事件驱动和协程的并行网络通信引擎，为 PHP 提供协程、高性能网络编程支持。提供了多种通信协议的网络服务器和客户端模块，可以方便快速的实现 TCP/UDP服务、高性能Web、WebSocket服务、物联网、实时通讯、游戏、微服务等，使 PHP 不再局限于传统的 Web 领域。

workerman纯php写的，swoole是 php的c扩大，机能一定更高，百度、腾讯不少产物的server就是基于swoole的  
workerman上手更快，文档更雄厚，社区活泼，社区基础做到有问必答。 (引荐进修： workerman教程)
机能上Swoole毕竟是C言语开发的，在某些处所如内存治理、数据结构、通信协议剖析上一定要比PHP开发的workerman高，对入门的要求相对也高一点   

### 设计一个缓存系统。写出思路。画出图。考虑命中，生存期等多种要素
思路：

1. 确定缓存系统的应用场景和需求，包括数据访问模式、数据量大小、访问频率等。
2. 确定缓存系统的设计目标，包括命中率、存储容量、生存期等。
3. 选择合适的缓存系统设计方法，如直接映射缓存、全相联缓存或组相联缓存。
4. 设计缓存系统的数据结构，包括缓存行、缓存块、缓存组等。
5. 设计缓存系统的替换策略，包括最近最少使用（LRU）、最不常用（LFU）等。
6. 设计缓存系统的存储策略，包括写回（write-back）和写直达（write-through）。
7. 实现缓存系统的管理和维护功能，包括缓存的加载、存储和替换等。
8. 测试和优化缓存系统的性能，包括命中率、响应时间等指标。

缓存系统的图示：

```
+-------------------+
|    应用程序       |
+--------+----------+
         |
         | 数据请求
         |
+--------v----------+       +-------------------+
|    缓存系统       |------>|    缓存存储        |
+--------+----------+       +-------------------+
         |
         | 数据响应
         |
+--------v----------+
|    数据源         |
+-------------------+
```
在图中，应用程序通过缓存系统来访问数据源。当应用程序发起数据请求时，缓存系统首先检查缓存存储中是否存在对应的数据。如果存在，则返回数据给应用程序；  
如果不存在，则从数据源中获取数据，并存储到缓存中，以便下次访问时可以命中缓存。同时，缓存系统需要根据设计的替换策略和存储策略来管理和维护缓存存储中的数据。

### 出现性能瓶颈如何定位解决?
出现性能瓶颈时，可以采取以下步骤进行定位和解决：

1. 确认性能瓶颈的具体表现，包括响应时间、吞吐量、并发数等指标。可以使用性能测试工具进行测试，并记录测试结果。
2. 分析性能瓶颈的原因，包括系统设计、代码实现、硬件设备等多个方面。可以使用性能分析工具进行分析，并找出具体的瓶颈点。
3. 根据分析结果，制定解决方案。可以采取优化代码、增加硬件资源、调整系统参数等多种方式来解决性能瓶颈。
4. 实施解决方案，并进行性能测试，确认是否解决了性能瓶颈。
5. 如果解决方案没有取得预期效果，可以重新进行分析，并尝试其他解决方案，直到解决性能瓶颈。

在定位和解决性能瓶颈时，需要注意以下几点：  
1. 确认性能瓶颈的具体表现和影响范围，以便有针对性地进行分析和解决。
2. 需要进行全面的性能测试和分析，包括系统的各个组成部分和关键路径。
3. 制定解决方案时，需要考虑多种因素，包括成本、可行性、风险等。
4. 实施解决方案时，需要进行充分的测试和验证，以确保解决方案的有效性和稳定性。
5. 需要进行持续的性能监控和优化，以保证系统的稳定性和可靠性。

### 写出一种排序算法(原理)，并说出优化它的方法。
一种经典的排序算法是快速排序（Quick Sort）。

快速排序的原理如下：
1. 选择一个基准元素（通常是数组中的第一个元素）。
2. 将数组中小于基准元素的元素放在基准元素的左边，大于基准元素的元素放在右边，基准元素则位于最终排序位置。
3. 递归地对基准元素左右两个子数组进行排序。

快速排序的优化方法包括：
1. 三数取中：选择基准元素时，不是简单地选择第一个元素，而是选择第一个、中间和最后一个元素中间大小的那个作为基准元素。这样可以减少最坏情况的出现概率，提高算法的稳定性。
2. 随机化选择基准元素：随机选择基准元素可以降低出现最坏情况的概率，提高算法的平均性能。
3. 小数组使用插入排序：对于小规模的数组，使用插入排序代替快速排序可以提高性能，因为插入排序在小规模数据上有较好的性能。
4. 优化递归：在递归过程中，可以限制递归深度或者使用尾递归优化等方法，避免出现栈溢出等问题。
5. 双轴快速排序：使用两个基准元素进行划分，可以进一步提高快速排序的性能。

以上是对快速排序算法的一些优化方法，这些方法可以提高快速排序的性能和稳定性，使得它在实际应用中更加高效。

###  怎么把文件保存到指定目录?怎么避免上传文件重名问题?
在PHP中，您可以使用以下方法将文件保存到指定目录，并避免上传文件重名问题：

将文件保存到指定目录：
```php
$targetDir = "uploads/"; // 目标目录
$targetFile = $targetDir . basename($_FILES["fileToUpload"]["name"]); // 目标文件路径

if (move_uploaded_file($_FILES["fileToUpload"]["tmp_name"], $targetFile)) {
    echo "文件已成功上传并保存到目标目录。";
} else {
    echo "文件上传失败。";
}
```

在上述示例中，我们使用`move_uploaded_file`函数将上传的文件移动到指定的目录。

避免上传文件重名问题：
```php
$targetDir = "uploads/"; // 目标目录
$targetFile = $targetDir . basename($_FILES["fileToUpload"]["name"]); // 目标文件路径

// 检查目标目录中是否存在同名文件，如果存在则更改文件名
$uploadOk = 1;
while (file_exists($targetFile)) {
    $filename = pathinfo($targetFile, PATHINFO_FILENAME);
    $extension = pathinfo($targetFile, PATHINFO_EXTENSION);
    $targetFile = $targetDir . $filename . "_" . uniqid() . "." . $extension; // 生成唯一的文件名
}

if (move_uploaded_file($_FILES["fileToUpload"]["tmp_name"], $targetFile)) {
    echo "文件已成功上传并保存到目标目录。";
} else {
    echo "文件上传失败。";
}
```
在上述示例中，我们使用`file_exists`函数检查目标目录中是否已经存在同名文件，如果存在则通过在文件名后添加唯一标识符来避免重名问题。

或者使用随机文件名
```php
$date = date('Ymd');
$filePath = GlobalCode::UPLOAD_URL . '/' . $fileType . '/' . $date . '/';
$allDir = public_path() . '/' . $filePath;

if (!is_dir($allDir)) {
    if (!mkdir($allDir, 0755, true)) {
        throw new Exception('创建文件夹失败');
    }
}

$fileName = get_token() . '.' . $ext;
$uploadedFile->move($allDir . '/', $fileName);

function get_token($id = null)
{
    if (empty($id)) {
        $str = mt_rand(1000, 9999) . mt_rand(100, 999) . uniqid() . microtime(true);
    } else {
        $str = mt_rand(1000, 9999) . mt_rand(100, 999) . uniqid() . microtime(true) . $id;
    }
    return md5($str);
}
```

### 已知二人姓名,给一个求他们缘份的算法。
根据姓名来求两个人的缘份是一个传统的文化信仰，通常被称为姓名学或者算命。虽然这些方法并没有科学依据，但是在一些文化中仍然被广泛使用。以下是一个简单的示例算法，用于求两个人的缘份：

1. 提取姓名中的笔画数或者五行属性：根据中文姓名的笔画数或者五行属性（金木水火土），计算出两个人姓名中的笔画数或五行属性。

2. 计算姓名的吉凶属性：根据姓名的笔画数或五行属性，结合姓名学中的相关知识，计算出两个人姓名的吉凶属性。

3. 比较吉凶属性：根据计算出的吉凶属性，对两个人的姓名进行比较，得出缘份的好坏。

需要说明的是，这种算法并不具有科学依据，仅仅是一种传统的文化信仰。在现代科学的观念下，两个人的缘份更多取决于他们的性格、兴趣、价值观等方面的匹配，而不是仅仅根据姓名来判断。因此，这种算法应当以娱乐和文化传统的角度去看待，不应当被用于严肃的人际关系判断。

### 简述消息队列的原理和作用。消息队列有哪些特征?你用过哪些消息队列的实现
消息队列是一种在分布式系统中用于异步通信的重要工具。其原理和作用如下：

原理：  
消息队列基于生产者-消费者模型，生产者将消息发送到队列中，而消费者从队列中获取消息进行处理。消息队列通常由以下几个组件组成：生产者、消费者、队列、消息传递协议、消息存储等。  
消息队列通过将消息进行缓存和异步处理，实现了解耦、削峰填谷、消息持久化、消息分发等功能。

作用：
1. 解耦：消息队列可以将系统中的各个模块解耦，降低模块之间的依赖性，提高系统的灵活性和可维护性。
2. 异步处理：消息队列可以实现异步消息处理，提高系统的并发性能和响应速度。
3. 削峰填谷：消息队列可以平滑处理系统的高峰流量，避免系统因为突发流量而崩溃。
4. 消息持久化：消息队列可以将消息进行持久化存储，确保消息不会丢失。
5. 消息分发：消息队列可以实现消息的分发和广播，将消息发送给多个消费者。

消息队列的特征：
1. 异步通信：消息队列实现了生产者和消费者之间的异步通信，提高了系统的并发处理能力。
2. 解耦：消息队列降低了系统各个模块之间的耦合度，提高了系统的灵活性和可维护性。
3. 消息持久化：消息队列通常支持消息的持久化存储，确保消息不会丢失。
4. 可靠性：消息队列通常具有较高的可靠性，能够保证消息的可靠传递和处理。

我使用过的消息队列的实现包括：
1. RabbitMQ：一个开源的消息代理软件，实现了高级消息队列协议（AMQP）。
2. Apache Kafka：一个分布式流处理平台，可以用作消息队列进行消息的发布和订阅。
3. Redis消息队列（RedisMQ）：基于Redis实现的消息队列，提供了简单的消息发布和订阅功能。

###  写一个命令每天凌晨备份数据挥《主机地址:localhost。用户名:root，密码;root,数撕库;website》中的表:users， orders 打包存档到目录:/home/backup/《备份当天的日期Ym-d》/db,sql.g中
```shell
#!/bin/bash
# 定义备份的日期格式
DATE=`date +%Y%m%d`
# 备份的目录
BACKUP_DIR="/home/backup/$DATE"
# 数据库连接信息
HOST="localhost"
USER="root"
PASSWORD="root"
DATABASE="website"
# 要备份的表
TABLES="users orders"
# 创建备份目录
mkdir -p $BACKUP_DIR
# 循环备份每个表
for table in $TABLES
do
  # 备份表结构
  mysqldump -h $HOST -u $USER -p$PASSWORD -d $DATABASE $table > $BACKUP_DIR/$table.sql
  # 备份表数据
  mysqldump -h $HOST -u $USER -p$PASSWORD $DATABASE $table >> $BACKUP_DIR/$table.sql
done
# 打包备份文件
tar -zcvf $BACKUP_DIR/db.sql.gz $BACKUP_DIR/*.sql
# 删除原始备份文件
rm -f $BACKUP_DIR/*.sql
# 完成备份
echo "Backup completed: $BACKUP_DIR/db.sql.gz"
```

###  简述UCenter的单点登录机制 所谓单点登录，无非就是几个站点共用一个用户中心，实现同步登陆，同步退出。

其实最终还是用户去登录，只是采用了ajax （javascript利用src异步跨域调用）用户不会发现。 而且利用了p3p头实现了，不同域名，单点登录(ucenter用的cookie) 
缺点就是采用ajax 客服端请求 ，如果有10个以上应用，登录速度就慢下来了

### 试比较ZeroCICE，ThriftProtocol Buffer，ZeroMQ。
ZeroC ICE（Internet Communications Engine），Thrift，Protocol Buffers和ZeroMQ都是用于分布式系统中通信和数据序列化的流行技术。以下是这些技术的比较：

1. ZeroC ICE（Internet Communications Engine）：
   - ICE是一个全面的中间件平台，为构建分布式系统提供高性能和语言无关的解决方案。
   - 它支持多种编程语言，包括C ++，Java，Python等。
   - ICE提供了面向对象的远程过程调用（RPC），对象复制和异步消息等功能。

2. Thrift：
   - Thrift是一种接口定义语言和二进制通信协议，用于定义和创建多种语言的服务。
   - 它由Apache开发，支持多种编程语言，包括C ++，Java，Python等。
   - Thrift为定义数据类型和服务提供了一个框架，并自动生成序列化和反序列化的代码。

3. Protocol Buffers：
   - Protocol Buffers是一种用于序列化结构化数据的方法，由Google开发，用于通信协议，数据存储等。
   - 它提供了一种语言无关的接口定义语言，并支持多种编程语言的代码生成。
   - Protocol Buffers提供了一种紧凑的二进制格式，用于序列化和高效的数据交换。

4. ZeroMQ：
   - ZeroMQ是一个高性能的异步消息库，提供了用于构建分布式系统的套接字。
   - 它支持各种消息模式，如请求-响应，发布-订阅等。
   - ZeroMQ专为高吞吐量和低延迟的消息传递而设计，通常用作分布式和并发系统的构建块。

总之，ZeroC ICE是一个全面的中间件平台，Thrift和Protocol Buffers是接口定义语言和序列化库，ZeroMQ是一个高性能的消息库。每种技术都有自己的优势和用例，选择使用哪种取决于正在开发的分布式系统的具体要求。

### 简述SSH TUNNEL的工作原理·解释ssh_config中的TCPKeepAlive选项作用。简述如何
使用squid和SSH搭建翻墙代理·  
请简单描述内码、字符编码、字体之间的区别·   
UTF和Unicode之间什么关系?    
Locale是什么?   
如何在Linux中设置Locale?   

1. SSH Tunnel的工作原理：
   SSH Tunnel是通过SSH协议在两个网络节点之间建立加密通道，用于安全地传输数据。它的工作原理是将本地端口与远程端口进行绑定，然后通过SSH连接在两个端口之间建立加密通道，使得数据可以在这个加密通道中传输，从而实现数据的安全传输。

2. TCPKeepAlive选项的作用：
   在ssh_config中，TCPKeepAlive是用来控制SSH客户端与服务器之间的TCP连接保持活跃的选项。当启用TCPKeepAlive时，SSH客户端会定期向服务器发送TCP保持活跃的探测包，以确保连接保持活跃状态，防止连接因为长时间不活跃而被中断。

3. 使用Squid和SSH搭建翻墙代理：
   要使用Squid和SSH搭建翻墙代理，首先需要在远程服务器上安装和配置Squid代理服务器，然后通过SSH隧道将本地计算机与远程服务器连接起来，将本地流量通过SSH连接转发到远程服务器上的Squid代理服务器，从而实现代理翻墙访问。

4. 内码、字符编码、字体之间的区别：
   - 内码是计算机内部使用的编码方式，用于表示和处理字符数据。
   - 字符编码是将字符映射到数字的编码方式，用于在计算机中存储和传输字符数据。
   - 字体是一组具有特定样式和设计的字符集合，用于在屏幕或打印输出上显示字符。

5. UTF和Unicode之间的关系：
   Unicode是一个字符集，定义了字符和其对应的唯一编号。而UTF（Unicode Transformation Format）是一种编码方式，用于将Unicode字符映射到字节序列上，使得Unicode字符可以在计算机中存储和传输。

6. Locale是什么，如何在Linux中设置Locale：
   Locale是一个软件环境中用来确定语言、地区、日期、时间等格式的配置。在Linux中，可以使用命令`locale`来查看当前的Locale设置，使用`locale -a`命令来列出系统支持的所有Locale。要设置Locale，可以编辑`/etc/locale.gen`文件取消需要的Locale行的注释，然后运行`locale-gen`命令来生成对应的Locale设置。最后，可以使用`localectl set-locale`命令来设置系统的默认Locale。

### 描述使用MapReduce统计中文文本中的单词频率的算法过程
使用MapReduce统计中文文本中的单词频率的算法过程可以分为以下步骤：

1. 分词：将中文文本进行分词，将每个单词作为一个键值对的键，值为1，表示出现一次。

2. Map阶段：将分词后的结果作为输入，将每个键值对映射为一个新的键值对，其中键为单词，值为1。

3. Shuffle阶段：将Map阶段输出的键值对按照键进行排序和分组，将相同键的值放在一起。

4. Reduce阶段：对于每个键值对组，将键相同的值进行累加，得到该单词在文本中出现的次数。

5. 输出：将Reduce阶段输出的结果写入文件或数据库中，得到每个单词在文本中出现的频率。

需要注意的是，中文文本的分词需要使用中文分词器，如jieba分词器等。另外，MapReduce框架需要进行适当的配置，如设置输入和输出格式、设置Map和Reduce函数等。

### 网页/应用访问慢突然变慢，如何定位问题

top、iostat查看cpu、内存及io占用情况  
内核、程序参数设置不合理  
 
查看有没有报内核错误，连接数用户打开文件数这些有没有达到上限等等  
链路本身慢

是否跨运营商、用户上下行带宽不够、dns解析慢、服务器内网广播风暴什么的   
程序设计不合理

是否程序本身算法设计太差，数据库语句太过复杂或者刚上线了什么功能引起的   
其它关联的程序引起的

如果要访问数据库，检查一下是否数据库访问慢  
是否被攻击了  
查看服务器是否被DDos了等等  

硬件故障  
这个一般直接服务器就挂了，而不是访问慢


### fastcgi通过端口监听和通过文件监听的区别
```
监听方式	形式	                        nginx链接fastcgi方式
端口监听	fastcgi_pass 127.0.0.1:9000	    TCP链接
文件监听	fastcgi_pass /tmp/php_cgi.sock	Unix domain Socket
```


### PHP进程间通信的几种方式
```
消息队列
信号量+共享内存
信号
管道
socket
```

### PHP7的卓越性能背后有以下几个优化：

1. 引擎优化：PHP7采用了全新的Zend Engine 3.0，引入了JIT（即时编译）技术，可以将解释执行的代码转换为本地机器码，提高代码执行速度。

2. 内存管理优化：PHP7采用了更高效的内存管理机制，采用了新的内存分配器jemalloc，可以更好地管理内存，减少内存碎片，提高内存使用效率。

3. 新特性优化：PHP7引入了一些新特性，如标量类型声明、返回类型声明、匿名类等，这些新特性可以使代码更加简洁、易读、易维护，从而提高代码执行效率。

4. 代码优化：PHP7支持了更多的优化技术，如OPcache、APCu等，可以缓存编译后的代码，减少重复编译的时间，提高代码执行效率。

5. 并发优化：PHP7支持了更多的并发技术，如异步IO、协程等，可以提高代码的并发处理能力，从而提高代码执行效率。

减少内存分配次数  
多使用栈内存  
缓存数组的hash值  
字符串解析成桉树改为宏展开  
使用大块连续内存代替小块破碎内存  

综上所述，PHP7的卓越性能背后有多方面的优化，这些优化可以使PHP7更加高效、稳定、可靠，从而满足不同应用场景的需求。

### 内存状况进行分析?你知道那些工具可以使用?
进行内存状况分析时，可以使用以下工具：

1. top：top是一个常用的Linux系统性能监控工具，可以实时显示系统的CPU、内存、进程等信息。在top中，可以查看系统的内存使用情况，包括总内存、已用内存、空闲内存、缓存和交换分区等。

2. free：free是一个Linux命令行工具，用于显示系统的内存使用情况。在free中，可以查看系统的总内存、已用内存、空闲内存、缓存和交换分区等。

3. vmstat：vmstat是一个Linux命令行工具，用于显示系统的虚拟内存统计信息。在vmstat中，可以查看系统的内存使用情况、交换分区使用情况、CPU使用情况等。

4. ps：ps是一个Linux命令行工具，用于显示系统的进程信息。在ps中，可以查看每个进程的内存使用情况、虚拟内存使用情况、共享内存使用情况等。

5. htop：htop是一个类似于top的Linux系统性能监控工具，可以实时显示系统的CPU、内存、进程等信息。在htop中，可以查看系统的内存使用情况、交换分区使用情况、进程的内存使用情况等。

6. pmap：pmap是一个Linux命令行工具，用于显示进程的内存映射信息。在pmap中，可以查看进程的内存使用情况、虚拟内存使用情况、共享内存使用情况等。

以上工具可以帮助我们进行系统内存状况分析，从而了解系统的内存使用情况，找出内存泄漏等问题。

在C++中，可以使用以下工具进行内存分析：

1. Valgrind：Valgrind是一个强大的开源工具，用于进行内存调试、内存泄漏检测、性能分析等。其中的Memcheck工具可以检测内存泄漏、越界访问等问题。Valgrind还包括其他工具，如Cachegrind用于缓存分析，Callgrind用于函数调用分析等。

2. AddressSanitizer（ASan）：AddressSanitizer是GCC和Clang编译器提供的一种内存错误检测工具。它可以在编译时插入额外的代码，用于检测内存访问错误、内存泄漏等问题。

3. LeakSanitizer（LSan）：LeakSanitizer也是GCC和Clang编译器提供的一种内存泄漏检测工具。它可以在编译时插入额外的代码，用于检测内存泄漏问题。

4. Massif：Valgrind工具套件中的Massif工具可以用于进行堆内存分析。它可以帮助查看程序在堆上分配了多少内存，以及内存分配的情况，帮助找出内存使用过多的地方。

5. Purify：Purify是IBM Rational提供的一款内存调试工具，可以用于检测内存泄漏、越界访问等问题。

这些工具可以帮助C++开发者进行内存状况分析，找出程序中的内存错误、内存泄漏等问题，并进行调试和优化。

### 高并发架构相关概念
1、QPS (每秒查询率) : 每秒钟请求或者查询的数量，在互联网领域，指每秒响应请求数(指HTTP请求)

2、PV（Page View）：综合浏览量，即页面浏览量或者点击量，一个访客在24小时内访问的页面数量  
--注：同一个人浏览你的网站的同一页面，只记做一次pv

3、吞吐量（fetches/sec） ：单位时间内处理的请求数量 （通常由QPS和并发数决定）

4、响应时间：从请求发出到收到响应花费的时间

5、独立访客（UV）：一定时间范围内，相同访客多次访问网站，只计算为1个独立访客

6、带宽：计算带宽需关注两个指标，峰值流量和页面的平均大小

7、日网站带宽： PV/统计时间（换算到秒） * 平均页面大小（kb）* 8

###  1元钱一瓶汽水，喝完后两个空瓶换一瓶汽水，问，你有30元，最多可以喝到几瓶汽水？
如果你有30元，最多可以喝到多少瓶汽水的计算如下：

首先，你用30元买了30瓶汽水。  
然后，你喝完这30瓶汽水后，可以用空瓶子换回15瓶汽水。  
接着，你再喝完这15瓶汽水后，可以用空瓶子换回7瓶汽水（因为15个空瓶子可以换7瓶汽水，剩余一个空瓶子）。  
最后，你再喝完这7瓶汽水后，可以用空瓶子换回3瓶汽水（因为7个空瓶子可以换3瓶汽水，剩余一个空瓶子）。  
所以，总共你可以喝的汽水瓶数为30 + 15 + 7 + 3 = 55瓶。

###  假设每天有百万级用户记录（包含用户名，登录时间等字段）流水，为了能快速检索出某个用户的最近登录时间，如何设计DB表用于储存用户，不用实际设计，写出思路即可。

可以设计一个用户表，其中包含以下字段：
- ID（primary key）
- 用户ID 
- 用户名
- 最近登录时间

CREATE INDEX idx_tcol123 ON t1(`用户ID`,`最近登录时间`);

通过联合索引 (`用户ID`,`最近登录时间`)，查询走索引，通过用户ID和登录时间问题不大

还有其他方案就是每次登录在用户主表上个更新一下最近登录时间，这样并不是需要去处理海量的登录日志来处理，这样是最简单，有效的方案

###  你有八个球，其中一个球的质量比其他的质量稍重一点，但是外观都一样，你有一架天平用来比较这些球的重量，如果只称两次，如何找出质量重的那个球？

可以使用以下方法来找出质量重的那个球：

1. 将这八个球分成三组，每组三个球，剩下两个球不用管。
2. 将任意两组放在天平的两端进行称重。
3. 如果两组的重量相等，那么质量重的球在剩下的一组中，可以直接称出来。
4. 如果两组的重量不相等，那么质量重的球在较重的那组中，可以直接称出来。

通过这种方法，只需要进行两次称重就可以找出质量重的那个球。

### 电子商务系统中的Catalog相关信息 (比如商品、分类、属性等) 是系统中量比较大和最容改变的数据。如何从存储和查询角度优化大型电子商务系统中的Catalog?

在大型电子商务系统中，优化Catalog相关信息的存储和查询是非常重要的。以下是一些优化建议：

1. 数据存储方面：
   - 使用合适的数据库引擎：对于大型电子商务系统，可以考虑使用分布式数据库或者NoSQL数据库来存储Catalog相关信息。这些数据库通常能够处理大量数据并提供高性能的查询和扩展能力。
   - 数据分片：将Catalog数据按照一定的规则进行分片存储，可以减少单个节点的数据量，提高查询性能。可以按照商品类别、品牌等维度进行分片。
   - 缓存：使用缓存技术来缓存Catalog数据，减少对数据库的频繁访问。可以使用内存数据库或者分布式缓存来提高数据的访问速度。
   - 数据压缩：对于大型的Catalog数据，可以考虑使用数据压缩技术来减少存储空间的占用。

2. 查询优化方面：
   - 索引：对于经常被查询的字段，可以创建合适的索引来加速查询。例如，对商品名称、类别、品牌等字段创建索引。
   - 数据预取：可以通过预取数据来减少查询的次数。例如，在用户浏览商品列表时，可以预先加载相关的商品信息，减少后续的查询操作。
   - 异步查询：对于一些复杂的查询操作，可以考虑使用异步查询来提高系统的响应速度，避免阻塞其他请求。

3. 数据模型优化：
   - 规范化和反规范化：根据实际情况，可以对Catalog数据进行规范化或反规范化。对于频繁查询的字段，可以考虑将其冗余存储，减少关联查询的次数。
   - 垂直分区和水平分区：根据数据的访问模式，可以对Catalog数据进行垂直或水平分区，提高查询效率。

以上是一些优化大型电子商务系统中Catalog数据存储和查询的建议，实际优化策略需要根据具体系统的需求和情况来进行调整。

### 实战系统设计
假设给你5台服务器，请大致的描述一下，如何使用你所熟悉的开源软件，搭建一个日 PV 300 万左右的中型网站并运行3年?

PV 300 万，换算下来qps，`300万/(24*60*60) = 34.7/qps`,其实并发并不高，想要稳定的话，使用webman，swoole，go的语言在qps上完全没问题，以下是基本方案：

搭建一个日 PV 300 万左右的中型网站需要考虑到服务器的性能、稳定性和可扩展性等因素。以下是一些搭建建议：

1. 服务器选择：
   - 建议选择至少4核8线程以上的CPU，16GB以上的内存，1TB以上的硬盘空间的服务器。
   - 建议选择稳定可靠的品牌服务器，例如Dell、HP等。
   - 建议选择支持RAID的服务器，以提高数据的安全性和可靠性。

2. 操作系统选择：
   - 建议选择Linux操作系统，例如CentOS、Ubuntu等。
   - 建议安装最新版本的操作系统，并定期进行升级和维护。

3. Web服务器选择：
   - 建议选择Nginx作为Web服务器，它具有高并发、高性能和低资源消耗等优点。
   - 建议使用Nginx的反向代理和负载均衡功能，以提高网站的可用性和性能。

4. 数据库选择：
   - 建议选择MySQL作为数据库，它是一款稳定可靠的关系型数据库。
   - 建议使用MySQL的主从复制和分片技术，以提高数据库的可用性和性能。

5. PHP框架选择：
   - 建议选择Laravel作为PHP框架，它具有高效、安全、易用等优点。
   - 建议使用Laravel的缓存和队列功能，以提高网站的性能和可扩展性。

6. 其他建议：
   - 建议使用Redis作为缓存服务器，以提高网站的响应速度。
   - 建议使用Elasticsearch作为搜索引擎，以提高网站的搜索效率。
   - 建议使用Docker容器化部署，以提高网站的可移植性和可维护性。

以上是一些搭建日 PV 300 万左右的中型网站的建议，实际搭建过程中需要根据具体情况进行调整和优化。

#### 1000万并发，你有那些方案?
处理1000万并发连接是一个极其庞大的挑战，需要综合考虑硬件、网络、负载均衡、缓存、数据库等多个方面。以下是一些处理1000万并发连接的可能方案：

1. 使用CDN（内容分发网络）：将静态资源（如图片、视频、静态页面）通过CDN分发，减轻服务器的负载。

2. 负载均衡：使用负载均衡器将流量分发到多台服务器上，以提高系统的吞吐量和可用性。

3. 弹性伸缩：利用云计算平台的弹性伸缩功能，在高峰时自动增加服务器数量，低峰时自动减少服务器数量，以应对流量波动。

4. 使用高性能的Web服务器：例如Nginx、Apache等，这些服务器具有高并发处理能力。

5. 使用高性能的数据库：选择适合高并发场景的数据库，例如MySQL的集群、分片等方案，或者NoSQL数据库如Redis、MongoDB等。

6. 使用缓存：利用缓存技术（例如Redis、Memcached）减轻数据库的压力，提高系统的响应速度。

7. 分布式架构：采用分布式架构，将系统拆分成多个服务，通过消息队列、微服务等方式进行通信和协调。

8. 使用高速网络设备：如高速交换机、路由器等，以确保网络的稳定和高吞吐量。

9. 优化前端性能：通过优化前端页面，减少页面加载时间，降低服务器负载。

10. 使用高性能的编程语言和框架：选择高性能的编程语言和框架，例如Go、Node.js等，以提高系统的处理能力。

以上是一些处理1000万并发连接的可能方案，实际应用中需要根据具体情况进行综合考虑和优化。

### 试描述应用服务器可伸缩性设计的实现方案·采用分布式缓存解决伸缩性问题有哪些难点以及相应的对策。
应用服务器可伸缩性设计的实现方案可以包括以下几个方面：

1. 水平扩展：通过增加更多的服务器节点来分担负载，实现水平扩展。这可以通过负载均衡器来实现，将流量分发到不同的服务器上。

2. 微服务架构：将系统拆分成多个微服务，每个微服务可以独立扩展，从而实现系统的可伸缩性。

3. 弹性伸缩：利用云计算平台的弹性伸缩功能，根据系统负载的变化自动增加或减少服务器数量。

4. 使用容器化技术：采用容器化技术（如Docker、Kubernetes），可以更快速地部署和扩展应用服务器。

5. 异步处理：采用异步处理机制，将一些耗时的操作（如消息队列处理、后台任务等）放入异步队列中进行处理，从而减轻应用服务器的压力。

采用分布式缓存解决伸缩性问题的难点和对策如下：

难点：
1. 数据一致性：分布式缓存需要解决数据一致性的问题，包括缓存数据的同步和更新机制。
2. 缓存雪崩：当缓存中的大量数据同时失效或过期时，可能导致大量请求直接打到数据库，造成数据库压力过大。
3. 缓存击穿：某个热点数据失效时，大量请求直接打到数据库，导致数据库压力过大。
4. 缓存穿透：恶意请求导致缓存中没有的数据被直接请求，也会给数据库带来压力。

对策：
1. 数据一致性：采用缓存更新策略，如使用缓存更新通知、缓存预热等机制，保证缓存数据的一致性。
2. 缓存雪崩：采用缓存数据的分布式锁、多级缓存策略、缓存数据的过期时间随机化等方式，来避免缓存雪崩。
3. 缓存击穿：采用热点数据永不过期、熔断机制、缓存穿透检测等方式，来避免缓存击穿。
4. 缓存穿透：采用布隆过滤器、缓存空对象等方式，来避免缓存穿透。

以上是一些分布式缓存解决伸缩性问题的难点和相应的对策，实际应用中需要根据具体情况进行综合考虑和优化。

### 从你的经验方面谈一下如何构建高性能web站点? 需要哪些环节? 步骤? 每个步骤需要注意什么如何优化等?
回答完这个问题就是一本书：《构建高性能Web站点》   
构建高性能的Web站点是一个复杂而综合的工程，需要从多个环节进行优化。下面是构建高性能Web站点的一般步骤和需要注意的关键环节：

1. 优化前端性能：
   - 压缩和合并CSS、JavaScript文件，减少HTTP请求次数。
   - 使用图片懒加载、延迟加载等技术，减少页面加载时间。
   - 使用CDN加速静态资源的加载。
   - 采用响应式设计，优化移动端访问体验。

2. 后端优化：
   - 选择高性能的编程语言和框架，如Node.js、Go等。
   - 使用缓存技术，如分布式缓存、页面静态化等。
   - 异步处理请求，如使用消息队列处理后台任务。
   - 使用高性能的数据库，如NoSQL数据库或者优化关系型数据库的性能。

3. 服务器端优化：
   - 使用高性能的Web服务器，如Nginx、Apache等。
   - 配置服务器的缓存和压缩，减少网络传输时间。
   - 使用负载均衡器和水平扩展，分担服务器负载。

4. 数据库优化：
   - 设计合理的数据库结构，避免复杂的关联查询。
   - 使用数据库索引来加速查询。
   - 对数据库进行垂直和水平分区，提高数据库的并发处理能力。

5. 安全性优化：
   - 防止SQL注入、XSS攻击等安全漏洞。
   - 使用HTTPS协议保障数据传输的安全性。
   - 使用防火墙、安全组等网络安全措施。

6. 监控和调优：
   - 使用性能监控工具对系统进行监控，及时发现性能瓶颈。
   - 对系统进行调优，如调整服务器参数、数据库参数等。

7. 前端和后端协作：
   - 前端和后端团队协作，合理拆分页面和接口，减少不必要的数据传输。
   - 使用前后端分离的架构，提高系统的并行处理能力。

以上是构建高性能Web站点的一般步骤和需要注意的关键环节，实际应用中需要根据具体情况进行综合考虑和优化。同时，持续的性能优化和监控也是构建高性能Web站点的重要环节。

###  有一个论坛 
threads表记录主题以及标题等信息 
posts表记录主题内容以及回复内容等信息 
threads 表主键为 tid 
posts 表主键为 pid, 所属主题标记为tid 
通过tid将threads和posts 一对多关联起来 
现在数据量posts表达到了1亿, threads表2000万, 大约一个主题有5篇回复 
请你设计一下分表, 将posts表和threads表进行mysql分表

对于这个场景，可以考虑采用垂直分表和水平分表相结合的方式来进行MySQL分表。

1. 垂直分表

将threads表和posts表进行垂直分表，将频繁访问的字段和不频繁访问的字段分别存储在不同的表中。可以将主题的基本信息存储在一个表中，将主题的回复内容存储在另一个表中。这样可以减少单个表的数据量，提高查询效率。

2. 水平分表

对于posts表，可以按照时间范围进行水平分表。例如按照月份或者季度将posts表进行分表，每个分表中存储该时间段内的所有回复内容。这样可以将单个表的数据量降低到可接受的范围，提高查询效率。

对于threads表，由于数据量较小，可以不进行水平分表，直接将表存储在单个数据库中。

在实际应用中，需要根据具体情况进行综合考虑和优化。同时，需要注意分表后的数据一致性问题，如何进行数据同步和备份等。


### Peter写了一个Linux服务端C++ TCP通信程序，在小规模测试中很稳定·但是一旦客户端递增到一定规模程序就会突然退出。

A、Peter想先对服务器进行系统的资源使用，

B、最终Peter发现一个规律就是客户端并发数目到了1021这个固定值，程序就自动退出，而系统其他一切正常·你知道有什么方法可以知道程序退出的原因?

C、如何解决这个问题，并解释为什么退出时的并发会数是1021? Peter的程序需要做如何的改进?

A、对服务器进行系统资源使用的监控是一个很好的开始。可以使用工具如top、htop、sar等来监视CPU、内存、磁盘和网络的使用情况。这可以帮助确定是否是因为资源耗尽导致程序退出。

B、要知道程序退出的原因，可以使用日志记录和调试技术。在程序中加入日志记录，包括异常处理和错误信息输出。另外，可以使用调试工具如gdb来对程序进行调试，查看程序在退出前的状态和堆栈信息。

C、关于并发数目到了1021这个固定值程序退出的问题，可能是因为系统默认的文件描述符限制导致的。在Linux系统中，每个进程都有一个最大能打开的文件描述符数量的限制，默认情况下是1024。当并发数目达到1021时，程序尝试打开更多的文件描述符时就会失败，导致程序退出。

解决这个问题可以通过以下方式：

1. 增加系统文件描述符限制。可以通过修改系统参数来增加每个进程的文件描述符限制，可以通过修改/etc/security/limits.conf文件来实现。

2. 优化程序设计。可以考虑使用连接池、复用连接等技术来减少文件描述符的使用数量。

3. 优化资源回收。确保在程序中及时释放已使用的资源，如关闭已打开的文件描述符等。

4. 重新设计程序。考虑使用多线程、事件驱动等技术来减少文件描述符的使用。

Peter的程序需要做如何的改进，可以从以下几个方面考虑：

1. 优化资源使用。确保程序在使用资源时及时释放，避免资源泄露和耗尽。

2. 考虑并发控制。在设计程序时，要考虑到系统的限制，合理控制并发数目，避免超出系统的限制。

3. 异常处理和日志记录。加强对程序异常情况的处理和日志记录，方便排查问题。

4. 性能优化。对程序进行性能优化，减少资源消耗，提高程序的稳定性和并发处理能力。

### mysql_fetch_row()和mysql_fetch array()有什么分别?
mysql_fetch_row() 和 mysql_fetch_array() 都是 PHP 中用于从 MySQL 数据库中获取数据的函数，它们的主要区别在于返回的数据类型不同。

1. mysql_fetch_row():
   - mysql_fetch_row() 函数从结果集中取得一行作为枚举数组，返回的是一个索引数组，其中的键值是数字，对应着查询结果中的列的位置。例如：
     ```
     $result = mysql_query("SELECT id, name FROM mytable");
     while ($row = mysql_fetch_row($result)) {
         echo $row[0] . " " . $row[1];
     }
     ```
   在这个例子中，mysql_fetch_row() 函数返回的是一个索引数组，其中 $row[0] 对应着查询结果中的 id 列，$row[1] 对应着查询结果中的 name 列。

2. mysql_fetch_array():
   - mysql_fetch_array() 函数从结果集中取得一行作为关联数组或数字数组或同时为两者，返回的是一个混合数组，其中的键值可以是数字或者字符串，对应着查询结果中的列的位置或者列名。例如：
     ```
     $result = mysql_query("SELECT id, name FROM mytable");
     while ($row = mysql_fetch_array($result)) {
         echo $row[0] . " " . $row['name'];
     }
     ```
   在这个例子中，mysql_fetch_array() 函数返回的是一个混合数组，其中 $row[0] 和 $row['id'] 都对应着查询结果中的 id 列，$row['name'] 则对应着查询结果中的 name 列。

总的来说，mysql_fetch_row() 返回的是一个索引数组，而 mysql_fetch_array() 返回的是一个混合数组，可以根据具体的业务需求和查询逻辑来选择使用哪个函数。

但需要注意的是，mysql_fetch_array() 返回的数组比 mysql_fetch_row() 返回的数组要大，因此在处理大量数据时，mysql_fetch_row() 的效率可能会更高一些。

另外，需要注意的是，mysql_fetch_row() 和 mysql_fetch_array() 都已经被标记为过时的函数，建议使用 mysqli 或者 PDO 扩展来代替。

### PHP编译安装 编译php7.4和php8.0编译安装，pkg-config详情
官网连接：https://www.php.net/manual/zh/migration74.other-changes.php#migration74.other-changes.pkg-config

一些扩展已经迁移到只使用 pkg-config 来检测库的依赖性。一般来说，这意味着不再用  --with-foo-dir=DIR 或类似的参数，而是使用 --with-foo。  
自定义库的路径可以通过向   PKG_CONFIG_PATH 添加额外的目录，或通过 FOO_CFLAGS 和 FOO_LIBS 来明确指定。  
以下扩展和 SAPI 会受到影响：
```
CURL:
--with-curl 选项不再接受一个目录。
Enchant:
--with-enchant 选项不再接受一个目录。
FPM:
--with-fpm-systemd now uses only pkg-config for libsystem checks. The libsystemd minimum required version is 209.
GD:
--with-gd 改变为 --enable-gd (whether to enable the extension at all) 和 --with-external-gd (to opt into using an external libgd, rather than the bundled one).
--with-png-dir 参数被移除。需要 libpng 支持。
--with-zlib-dir 参数被移除。需要 zlib 支持。
--with-freetype-dir 改变为 --with-freetype
--with-jpeg-dir 改变为 --with-jpeg
--with-webp-dir 改变为 --with-webp
--with-xpm-dir 改变为 --with-xpm
IMAP:
--with-kerberos-systemd 选项不再接受一个目录。
Intl:
--with-icu-dir 被移除。如果使用了 --enable-intl 参数，需要 libicu 支持。
LDAP:
--with-ldap-sasl 选项不再接受一个目录。
Libxml:
--with-libxml-dir 被移除。
--enable-libxml 改变为 --with-libxml。
--with-libexpat-dir 被重命名为 --with-expat 并且该选项不再接受一个目录。
Litespeed:
--with-litespeed 改变为 --enable-litespeed。
Mbstring:
--with-onig 被移除。如果指定了 --disable-mbregex 参数，则需要 libonig 支持。
ODBC:
--with-iodbc 选项不再接受一个目录。
--with-unixODBC without a directory now uses pkg-config (preferred). Directory is still accepted for old versions without libodbc.pc.
OpenSSL:
--with-openssl 选项不再接受一个目录。
PCRE:
--with-pcre-regex 被移除。Instead --with-external-pcre is provided to opt into using an external PCRE library, rather than the bundled one.
PDO_SQLite:
--with-pdo-sqlite 选项不再接受一个目录。
Readline:
--with-libedit 选项不再接受一个目录。
Sodium:
--with-sodium 选项不再接受一个目录。
SQLite3:
--with-sqlite3 选项不再接受一个目录。
XSL:
--with-xsl 选项不再接受一个目录。
Zip:
--with-libzip 被移除。
--enable-zip 改变为 --with-zip。
```

注意：这里的是一些扩展扩展迁移了，但是有些第三方扩展库是没有做好的，例如libiconv，如果你其他扩展依赖的库没做*.pc文件来支持读取pkgconfig，那就无法链接成功，但是可以使用自定义库的路径可以通过向 PKG_CONFIG_PATH 添加额外的目录

`这里都是php7.4以上的，包含php7.4`

```
[root@localhost pkgconfig]# pwd
/usr/local/lib/pkgconfig
[root@localhost pkgconfig]# ll
total 12
-rw-r--r-- 1 root root 341 Dec 28 17:26 libpcre2-8.pc
-rw-r--r-- 1 root root 310 Dec 28 17:26 libpcre2-posix.pc
-rw-r--r-- 1 root root 262 Dec 28 20:02 libzip.pc

vi /etc/profile
添加
export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig:$PKG_CONFIG_PATH

source /etc/profile
```

libzip.pc的内容
```
prefix=/usr/local
exec_prefix=${prefix}
libdir=${exec_prefix}/lib
includedir=${prefix}/include

zipcmp=/usr/local/bin/zipcmp

Name: libzip
Description: library for handling zip archives
Version: 1.3.2
Libs:  -L${libdir} -lzip -lbz2 -lz
Cflags: -I${includedir}

```

可以增加多个PKG_CONFIG_PATH的路径
```
export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig:$PKG_CONFIG_PATH
export PKG_CONFIG_PATH=/opt/dav1d/dist/lib64/pkgconfig:$PKG_CONFIG_PATH
```

如果以上的还是不能找到需要链接的库文件，就只能通过 修改/etc/ld.so.conf 
此文件记录了编译时使用的动态库的路径，也就是加载so库的路径
vi /etc/ld.so.conf
```
include ld.so.conf.d/*.conf
/usr/local/lib64
/usr/local/lib
/usr/lib
/usr/lib64
```
ldconfig 生效配置文件

默认情况下，编译器只会使用/lib和/usr/lib这两个目录下的库文件，而通常通过源码包进行安装时，如果不指定--prefix会将库安装在/usr/local目录下，而又没有在文件/etc/ld.so.conf中添加/usr/local/lib这个目录>。  
这样虽然安装了源码包，但是使用时仍然找不到相关的.so库，就会报错。也就是说系统不知道安装了源码包。  
对于此种情况有2种解决办法：   
（1）在用源码安装时，用--prefix指定安装路径为/usr/lib。这样的话也就不用配置PKG_CONFIG_PATH  
 (2) 直接将路径/usr/local/lib路径加入到文件/etc/ld.so.conf文件的中。在文件/etc/ld.so.conf中末尾直接添加：/usr/local/lib（这个方法给力！）  

2022年9月16日13:26:15
```
yum -y install gcc gcc-c++ autoconf nss_ldap libjpeg libjpeg-devel libpng libpng-devel freetype freetype-devel libxml2 libxml2-devel zlib zlib-devel glibc glibc-devel glib2 glib2-devel bzip2 bzip2-devel ncurses ncurses-devel curl curl-devel e2fsprogs e2fsprogs-devel krb5 krb5-devel libidn libidn-devel openssl openssl-devel openldap openldap-devel openldap-clients openldap-servers pcre pcre-devel make wget vim cmake gd gd-devel libevent libevent-devel zip unzip libtool

yum -y install make apr* autoconf automake curl-devel gcc gcc-c++ gtk+-devel zlib-devel openssl openssl-devel pcre-devel gd gettext gettext-devel  keyutils patch perl mpfr cpp glibc libgomp libstdc++-devel ppl cloog-ppl keyutils-libs-devel libcom_err-devel libsepol-devel libselinux-devel krb5-devel  libXpm* freetype freetype-devel freetype* fontconfig fontconfig-devel libjpeg* libpng* php-common php-gd ncurses* libtool* libxml2 libxml2-devel patch

groupadd www
useradd -r -g www www -s /sbin/nologin

yum install gdbm-devel
cp -frp /usr/lib64/libldap* /usr/lib/

安装nginx

./configure \
--user=www \
--group=www \
--prefix=/usr/local/nginx \
--conf-path=/usr/local/nginx/nginx.conf \
--error-log-path=/usr/local/nginx/error.log \
--http-log-path=/usr/local/nginx/access.log \
--pid-path=/usr/local/nginx/nginx.pid \
--with-http_stub_status_module \
--with-http_ssl_module \
--with-http_gzip_static_module \
--with-pcre \
--with-http_realip_module \
--with-http_sub_module \
--with-http_v2_module

make && make install

添加启动脚本
vi /etc/systemd/system/nginx.service
[Unit]
Description=nginx
After=network.target

[Service]
Type=forking
ExecStart=/usr/local/nginx/sbin/nginx -c /usr/local/nginx/nginx.conf
ExecReload=/usr/local/nginx/sbin/nginx -s reload
ExecStop=/usr/local/nginx/sbin/nginx -s quit
PrivateTmp=true

[Install]
WantedBy=multi-user.target

重写脚本，需要重启daemon-reload
systemctl daemon-reload

虚拟机

server {
        listen 80;
        server_name 127.0.0.1;

        root   "/data/wwwroot/127";
        index index.php index.html;
        charset utf-8;
        location / {
            autoindex  off;
        }
        location ~ \.php(.*)$ {
            fastcgi_pass   unix:/usr/local/php74/php-fpm.sock;
            fastcgi_index  index.php;
            fastcgi_split_path_info  ^((?U).+\.php)(/?.+)$;
            fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;
            fastcgi_param  PATH_INFO  $fastcgi_path_info;
            fastcgi_param  PATH_TRANSLATED  $document_root$fastcgi_path_info;
            include        fastcgi_params;
        }
}

安装php7.4

./configure --prefix=/usr/local/php74 \
--with-config-file-path=/usr/local/php74/etc \
--with-fpm-user=www \
--with-fpm-group=www \
--with-mysqli=mysqlnd \
--with-pdo-mysql=mysqlnd \
--with-iconv-dir \
--with-freetype-dir \
--with-jpeg-dir \
--with-png-dir \
--with-zlib \
--with-libxml-dir \
--with-ldap=shared \
--with-gdbm \
--with-pear \
--with-gettext \
--with-curl \
--with-xmlrpc \
--with-openssl \
--with-mhash \
--with-gd \
--enable-fpm \
--enable-mysqlnd \
--enable-mysqlnd-compression-support \
--enable-xml \
--enable-rpath \
--enable-bcmath \
--enable-shmop \
--enable-sysvsem \
--enable-inline-optimization \
--enable-mbregex \
--enable-mbstring \
--enable-intl \
--enable-ftp \
--enable-gd-jis-conv \
--enable-pcntl \
--enable-sockets \
--enable-zip \
--enable-soap \
--enable-fileinfo \
--enable-opcache \
--enable-maintainer-zts

configure: WARNING: unrecognized options: --with-freetype-dir, --with-jpeg-dir, --with-png-dir, --with-libxml-dir, --with-gd, --enable-zip

nginx包的路径
cp php.ini-production /usr/local/php74/etc/php.ini

pwd /usr/local/php74/etc
cp php-fpm.conf.default php-fpm.conf

pwd /usr/local/php74/etc/php-fpm.d
cp www.conf.default www.conf

php-fpm.conf
pid = /usr/local/php74/php-fpm.pid

www.conf 二选一
listen = 127.0.0.1:9000
listen = /usr/local/php74/php-fpm.sock

error_log = /data/log/php74/php-fpm.log
slowlog = /data/log/php74/slow.log

vi /etc/systemd/system/php74-fpm.service

[Unit]
Description=php74-fpm
After=syslog.target network.target

[Service]
Type=simple
PIDFile=/usr/local/php74/php-fpm.pid
ExecStart=/usr/local/php74/sbin/php-fpm -c /usr/local/php74/etc/php.ini -y /usr/local/php74/etc/php-fpm.conf
ExecReload=/bin/kill -USR2 $MAINPID
ExecStop=/bin/kill -SIGINT $MAINPID

[Install]
WantedBy=multi-user.target



安装php8.0
./configure --prefix=/usr/local/php80 \
--with-config-file-path=/usr/local/php80/etc \
--enable-fpm \
--with-fpm-user=www \
--with-fpm-group=www \
--enable-mysqlnd \
--with-mysqli=mysqlnd \
--with-pdo-mysql=mysqlnd \
--enable-mysqlnd-compression-support \
--with-iconv-dir \
--with-freetype-dir \
--with-jpeg-dir \
--with-png-dir \
--with-zlib \
--with-libxml-dir \
--enable-xml \
--disable-rpath \
--enable-bcmath \
--enable-shmop \
--enable-sysvsem \
--enable-inline-optimization \
--with-curl \
--enable-mbregex \
--enable-mbstring \
--enable-intl \
--with-libmbfl \
--enable-ftp \
--with-gd \
--enable-gd-jis-conv \
--with-openssl \
--with-mhash \
--enable-pcntl \
--enable-sockets \
--with-xmlrpc \
--enable-zip \
--enable-soap \
--with-gettext \
--enable-fileinfo \
--enable-opcache \
--with-pear \
--enable-maintainer-zts \
--with-ldap=shared \
--without-gdbm

configure: WARNING: unrecognized options: --with-iconv-dir, --with-freetype-dir, --with-jpeg-dir, --with-png-dir, --with-libxml-dir, --enable-inline-optimization, --with-libmbfl, --with-gd, --with-xmlrpc, --enable-zip, --enable-maintainer-zts

vi /etc/systemd/system/php80-fpm.service

systemctl daemon-reload

[Unit]
Description=php80-fpm
After=syslog.target network.target

[Service]
Type=simple
PIDFile=/usr/local/php80/php-fpm.pid
ExecStart=/usr/local/php80/sbin/php-fpm -c /usr/local/php80/etc/php.ini -y /usr/local/php80/etc/php-fpm.conf
ExecReload=/bin/kill -USR2 $MAINPID
ExecStop=/bin/kill -SIGINT $MAINPID

[Install]
WantedBy=multi-user.target

其他和7.4是一样的
nginx包的路径
cp php.ini-production /usr/local/php80/etc/php.ini

pwd /usr/local/php80/etc
cp php-fpm.conf.default php-fpm.conf

pwd /usr/local/php80/etc/php-fpm.d
cp www.conf.default www.conf

php-fpm.conf
pid = /usr/local/php80/php-fpm.pid

www.conf 二选一
listen = 127.0.0.1:9000
listen = /usr/local/php80/php-fpm.sock

error_log = /data/log/php80/php-fpm.log
slowlog = /data/log/php80/slow.log
```

### 网站优化:本站有商品100万+，每款商品都有评论，评论按发布时间逆序排列;评论可以点赞评论区域前五条是点赞最多的评论。如何优化该评论系统，以支撑高负载的情况。

1. 数据库优化：使用合适的数据库引擎，对评论数据进行索引优化，以提高查询效率和降低数据库负载。

2. 缓存机制：使用缓存技术对热门商品的评论进行缓存，减少数据库的读取压力。例如redis

3. 异步处理：评论的发布和点赞操作可以使用异步处理，减少对主线程的阻塞，提高系统的并发处理能力。

4. 分布式架构：采用分布式架构，将评论系统拆分成多个服务，通过负载均衡技术分发请求，提高系统的承载能力。

5. CDN加速：将评论系统的静态资源（如用户头像、评论图片等）通过CDN加速，减少服务器的负载压力。

6. 安全防护：加强对评论系统的安全防护，防止恶意攻击和注入，保障系统的稳定性和安全性。

7. 实时监控：建立实时监控系统，对评论系统的各项指标进行监控和报警，及时发现并解决系统的异常情况。


### php导出超大csv导出方法，读取超大文件或者接受超大数组，防止内存溢出
基本思路就是，知道总数之后分割成2万一个数组进行查询，最后独立写入csv，避免数据过大导致溢出

速度还不错，在php7下，机器I5 8G内存，128G,SSD,52W多条，大概也就30秒，出来整个文件38.2M
```
$per = 10000; 37秒
$per = 20000; 34秒
$per = 30000; 的时候速度最快29秒左右
$per = 40000;30-31秒
```
所以建议在30000步幅，比较好，我的环境是windows 32位，64位或许会更好

建议导入文件过多就zip压缩之后再下载

laravel 写的demo  2018年6月19日18:13:26
```php
  $start = time();
        set_time_limit(0);
        ini_set('memory_limit', '512M');
        //获取总数
        $count = DataChinaYearData::count();
        //526672
        $per = 30000;

        $section = array();
        for ($i = 0; $i <= $count; $i += $per) {
            $section[] = $i;
        }
        if (end($section) < $count) {
            $section[] = $count;
        }
        //清理输出流的防止乱码
        ob_flush();
        flush();
        $fp = fopen('file.csv', 'w');

        foreach ($section as $k => $v) {
            $list = array();
            $list = DataChinaYearData::offset($v)->limit($per)->get()->toArray();
            foreach ($list as $fields) {
                fputcsv($fp, $fields);
            }
            unset($list); //防止溢出
            ob_flush();
            flush();
        }
        fclose($fp);
        $end = time();

        $time = $end - $start;
        echo $time . '秒';
```

另一种写法，全部使用迭代器去操作

```php
 $start = time();
        set_time_limit(0);

        $fp = fopen('file.csv', 'w');
        foreach (new \ArrayObject(DataChinaYearData::get()->toarray()) as $k => $v) {
            fputcsv($fp, $v);
        }
        fclose($fp);
        $end = time();
        $time = $end - $start;
        echo $time . '秒';
```
原理也很简单，pdo就是迭代器，直接使用数组迭代器赋值，不使用变量接收就不会内存溢出

测试了2次，39秒和40秒，显然这样的速度就慢了一些，可以通过逻辑优化的就使用逻辑优化，纯靠语言特性优化有时候是方便了写代码但是代码思维逻辑就差多了

如果想低内存导出超大excel，可以使用高性能扩展xlswriter
```php
开启 ZIP64
$config = ['path' => './tests'];
$excel  = new \Vtiful\Kernel\Excel($config);

// ConstMemory 默认开启 ZIP64
$fileObject = $excel->constMemory('tutorial01.xlsx');
$fileHandle = $fileObject->getHandle();

$format    = new \Vtiful\Kernel\Format($fileHandle);
$boldStyle = $format->bold()->toResource();

$fileObject->setRow('A1', 10, $boldStyle) // 写入数据前设置行样式
    ->header(['name', 'age'])
    ->data([['viest', 21]])
    ->output();
关闭 ZIP64
$config = ['path' => './tests'];
$excel  = new \Vtiful\Kernel\Excel($config);

// 第三个参数 False 即为关闭 ZIP64
$fileObject = $excel->constMemory('tutorial01.xlsx', NULL, false);
$fileHandle = $fileObject->getHandle();

$format    = new \Vtiful\Kernel\Format($fileHandle);
$boldStyle = $format->bold()->toResource();

$fileObject->setRow('A1', 10, $boldStyle) // 写入数据前设置行样式
    ->header(['name', 'age'])
    ->data([['viest', 21]])
    ->output();
```

### 某个端口应用 偶尔出问题 不允许重启,你会怎么找问题
1. 使用日志工具：通过查看应用程序的日志文件，可以找到问题发生的时间点和具体错误信息，帮助定位问题所在。

2. 监控工具：使用监控工具对应用程序的性能和运行状态进行实时监控，当出现问题时可以及时发现并进行分析。

3. 排查网络问题：检查网络连接是否稳定，可能是网络问题导致端口应用偶尔出问题。

4. 分析代码：对应用程序的代码进行分析，查找可能存在的bug或者逻辑错误。

5. 联系厂商或开发人员：如果以上方法无法解决问题，可以联系应用程序的厂商或者开发人员寻求帮助，他们可能有更深入的了解和解决问题的经验。


