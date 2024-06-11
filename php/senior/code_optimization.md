### php代码优化 
http://www.cnblogs.com/zx-admin/p/4762961.html

用单引号代替双引号来包含字符串，这样做会更快一些。因为PHP会在双引号包围的字符串中搜寻变量，单引号则不会  
注意：只有echo能这么做，它是一种可以把多个字符串当作参数的“函数”(译注：PHP手册中说echo是语言结构，不是真正的函数，故把函数加上了双引号)。   
PS：在单引号中，PHP不会自动搜寻变量、转义字符等，因此效率上快很多。而一般来说字符串是没有变量的，所以使用双引号会导致性能不佳。     
1、如果能将类的方法定义成static，就尽量定义成static，它的速度会提升将近4倍。  
PS：事实上，function、method、static method的速度不会有太大差异，在php7之后差距不大，但是static性能还是快一倍。具体可见“PHP函数的实现原理及性能分析【转载】”    
2、row["id"]的速度是row['id']的速度的7倍。    
PS：不太懂，貌似差异只有后者会先判断id这个宏是否存在，如果不存在则自动转变为字符串。  
3、echo 比 print 快，并且使用echo的多重参数(译注：指用逗号而不是句点)代替字符串连接，比如echo str1,str1,str2。  
PS：如果使用echo str1.str1.str2 就会需要 PHP 引擎首先把所有的变量连接起来，然后在输出，而echo str1,str1,str2，PHP 引擎就会按照循序输出他们    
4、在执行for循环之前确定最大循环数，不要每循环一次都计算最大值，最好运用foreach代替。  
PS：像count、strlen这样的操作其实是O(1)的，因此不会带来太多消耗，当然避免每次循环都计算是比较好的策略。最好用foreach代替for，这个效率更高，如果考虑到 foreach(array as array asvar)每次拷贝的消耗，可以使用foreach(array as &array as &var)这样的引用。    
5、注销那些不用的变量尤其是大数组，以便释放内存。    
PS：如果没有记错的话，unset($array)不会立刻释放内存，但随时释放是个好习惯。  
6、尽量避免使用__get，__set，__autoload。    
7、require_once()代价昂贵。   
PS：require_once和include_once需要判重，因此效率上要低，但是5.2版本后效率问题已经基本解决。  
8、include文件时尽量使用绝对路径，因为它避免了PHP去include_path里查找文件的速度，解析操作系统路径所需的时间会更少。  
PS：支持，尽量少用iniset()来设置include_path。  
9、如果你想知道脚本开始执行(译注：即服务器端收到客户端请求)的时刻，使用SERVER['REQUESTTIME']要好于time()。  
PS：SERVER['REQUESTTIME']要好于time()。  
PS：_SERVER['REQUEST_TIME']保存了发起该请求时刻的时间戳，而time()则返回当前时刻的Unix时间戳。
10、函数代替正则表达式完成相同功能。  
PS：这种函数是指strtok、strstr、strpos、str_replace、substr、explode、implode等等。    
11、str_replace函数比preg_replace函数快，但strtr函数的效率是str_replace函数的四倍。  
PS：字符串操作比正则替换要快。    
12、如果一个字符串替换函数，可接受数组或字符作为参数，并且参数长度不太长，那么可以考虑额外写一段替换代码，使得每次传递参数是一个字符，而不是只写一行代码接受数组作为查询和替换的参数。    
PS：需要考虑到内置函数和用户自定义函数的开销差异，恐怕这种做法得不偿失。  
13、使用选择分支语句(译注：即switch case)好于使用多个if，else if语句。    
PS：php中switch支持数值和字符串变量，比C的switch要好用，建议使用。  
14、用@屏蔽错误消息的做法非常低效，极其低效。    
PS：有什么替代方法吗？没有的话还是不得不用的……  
15、打开apache的mod_deflate模块，可以提高网页的浏览速度。  
16、数据库连接当使用完毕时应关掉，不要用长连接。  
PS：在连接之前，最好设置一下相应的超时机制，例如链接超时、读写超时、等待超时等。
17、错误消息代价昂贵。  
18、在方法中递增局部变量，速度是最快的。几乎与在函数中调用局部变量的速度相当。  
19、递增一个全局变量要比递增一个局部变量慢2倍。    
20、递增一个对象属性(如：$this->prop++)要比递增一个局部变量慢3倍。  
21、递增一个未预定义的局部变量要比递增一个预定义的局部变量慢9至10倍。  
22、仅定义一个局部变量而没在函数中调用它，同样会减慢速度(其程度相当于递增一个局部变量)。PHP大概会检查看是否存在全局变量。  
23、方法调用看来与类中定义的方法的数量无关，因为我(在测试方法之前和之后都)添加了10个方法，但性能上没有变化。  
24、派生类中的方法运行起来要快于在基类中定义的同样的方法。  
25、调用带有一个参数的空函数，其花费的时间相当于执行7至8次的局部变量递增操作。类似的方法调用所花费的时间接近于15次的局部变量递增操作。  
26、Apache解析一个PHP脚本的时间要比解析一个静态HTML页面慢2至10倍。尽量多用静态HTML页面，少用脚本。  
27、除非脚本可以缓存，否则每次调用时都会重新编译一次。引入一套PHP缓存机制通常可以提升25%至100%的性能，以免除编译开销。  
28、尽量做缓存，可使用memcached。memcached是一款高性能的内存对象缓存系统，可用来加速动态Web应用程序，减轻数据库负载。对运算码 (OP code)的缓存很有用，使得脚本不必为每个请求做重新编译。  
29、当操作字符串并需要检验其长度是否满足某种要求时，你想当然地会使用strlen()函数。此函数执行起来相当快，因为它不做任何计算，只返回在zval 结构(C的内置数据结构，用于存储PHP变量)中存储的已知字符串长度。但是，由于strlen()是函数，多多少少会有些慢，因为函数调用会经过诸多步骤，如字母小写化(译注：指函数名小写化，PHP不区分函数名大小写)、哈希查找，会跟随被调用的函数一起执行。在某些情况下，你可以使用isset() 技巧加速执行你的代码。  

```php
　　(举例如下)
　　if (strlen(foo) < 5) 
　　(与下面的技巧做比较)
　　if (!isset(foo{5})) 
```

调用isset()恰巧比strlen()快，因为与后者不同的是，isset()作为一种语言结构，意味着它的执行不需要函数查找和字母小写化。也就是说，实际上在检验字符串长度的顶层代码中你没有花太多开销。  
PS：长见识了。  
30、当执行变量i的递增或递减时，i的递增或递减时，i++会比++i慢一些。这种差异是PHP特有的，并不适用于其他语言，所以请不要修改你的C或Java代码并指望它们能立即变快，没用的。++i慢一些。++i更快是因为它只需要3条指令(opcodes)，$i++则需要4条指令。后置递增实际上会产生一个临时变量，这个临时变量随后被递增。而前置递增直接在原值上递增。这是最优化处理的一种，正如Zend的PHP优化器所作的那样。牢记这个优化处理不失为一个好主意，因为并不是所有的指令优化器都会做同样的优化处理，并且存在大量没有装配指令优化器的互联网服务提供商(ISPs)和服务器。   
31、并不是事必面向对象(OOP)，面向对象往往开销很大，每个方法和对象调用都会消耗很多内存。   
32、并非要用类实现所有的数据结构，数组也很有用。  
33、不要把方法细分得过多，仔细想想你真正打算重用的是哪些代码?  
34、当你需要时，你总能把代码分解成方法。  
PS：分解成方法要适当，行数少使用频率高的方法尽量用直接写代码，可以减少函数堆栈开销；且方法嵌套不宜过深，否则大大影响PHP的运行效率。  
35、尽量采用大量的PHP内置函数。  
36、如果在代码中存在大量耗时的函数，你可以考虑用C扩展的方式实现它们。  
37、评估检验(profile)你的代码。检验器会告诉你，代码的哪些部分消耗了多少时间。Xdebug调试器包含了检验程序，评估检验总体上可以显示出代码的瓶颈。  
38、mod_zip可作为Apache模块，用来即时压缩你的数据，并可让数据传输量降低80%。  
39、在可以用 file_get_contents替代file、fopen、feof、fgets等系列方法的情况下，尽量用file_get_contents，因为他的效率高得多!但是要注意file_get_contents在打开一个URL文件时候的PHP版本问题;  
PS：这个要记住，尽量使用file_get_contents和file_put_contents，不需要自己判断文件句柄打开是否成功。  
40、尽量的少进行文件操作，虽然PHP的文件操作效率也不低的;  
41、优化Select SQL语句，在可能的情况下尽量少的进行Insert、Update操作(在update上，我被恶批过);  
42、尽可能的使用PHP内部函数(但是我却为了找个PHP里面不存在的函数，浪费了本可以写出一个自定义函数的时间，经验问题啊!);  
PS：内置函数比用户自定义函数效率高了将近一个数量级。  
43、循环内部不要声明变量，尤其是大变量：对象(这好像不只是PHP里面要注意的问题吧?);  
PS：这个必须的，变量过多或者过大时，每次重分配的开销就无法忽略。  
44、多维数组尽量不要循环嵌套赋值;  
45、在可以用PHP内部字符串操作函数的情况下，不要用正则表达式;  
46、foreach效率更高，尽量用foreach代替while和for循环;  
47、用单引号替代双引号引用字符串;  
PS：晕，这个不就是第一条吗？  
48、“用i+=1代替i=i+1。符合c/c++的习惯，效率还高”;  
49、对global变量，应该用完就unset()掉;  


#### i++和++i++和++i的区别
这个很多公司问代码优化最后的一个问题，问题是这种写法在php在opcode层面的时候是++i性能更好，但是who care，实际上，在执行成编译之后0.1之后，性能是一样的，因为php是c编写的，只不过是opcode的时候回多出一个临时变量，是php语言自身解析代码的做法和c语言不一样，但是最终是有那么十万分一毫秒的损失，但是但就一个临时变量就是更改代码习惯，想想不觉得蛋疼吗？你一个功能方法使用的临时变量不知道有多少，在或者有人会说代码性能就是这么多个十万分之一累加起来的，其实这种扣细节的人，只不过是压工资的理由而已，实际开发，whofuckingcare你个i++和++$i是怎么样写的，公司只关心你能不能完成某个功能模块，什么时间可以完成，我研究过很多开源cms的代码，实际中发现，完全都不是一回事，这些建议只有少一部分运用到实际开发中，开发更多是为了实现某种特殊目的而是做的，比如我需要实现很复杂的逻辑业务，或者我需要这个模块需要很好的性能，或者我需要做成接口，而这个时候往往和这些代码优化有屁关系
php的口号就是快，粗，易，面试你的人非要吧写c/c++,或者java的习惯拖进php，也没办法，其实这个时候你完全可以说，你应该是找个java或者c/c++程序员来写php

#### 短代码不等于快的代码
很多人在写程序时希望将代码写的越简洁越好，但是越短的代码有时候反而需要更长的执行时间。
#### 在写程序的时候更应该注重程序的扩展性，而不是追求速度。
####  在优化你的代码之前，先看看跟数据库有关的部分，因为大多数应用程序的瓶颈在数据库而不是代码。
####  微优化得不偿失
什么叫做微优化？就像前面所说的将正则表达式部分的代码改用字符串函数代替。这样做有以下缺点：  
（1）花费时间较长  
（2）不会根本上解决性能问题  
（3）很有可能会破坏以前的代码从而产生未知的错误  
（4）付出大于回报  

还有关于代码结构的优化，也是重构的技巧  
1，功能性代码，重复使用最好做成公用型函数，不一定需要做成完整的类，就是提取公共代码   
2，常用静态常量，建议集中起来作为配置文件，全局使用   
引用官方文档的一句话，很多时候不需要自作聪明的去优化代码，因为编译器会帮你完整这部分工作   
作者注：php和c/c++完全不一样，不要以c/c++的理解去优化代码


#### 一些其他的优化建议，基于laravel框架
PSR   
参看PSR的编写规范，如果完全按照PSR来编写代码，确实不错，但是，很难要求所有人的达到这个标准

中文翻译版 http://psr.phphub.org/

已经通过的标准有1,2,3,4,6,7，这些标准都是一些不错的标准，目前我遵循其中的一部分，为什么是一部分而不是全部，因为不能要求项目组所有人都强制这种代码规范

一些参考规则   
https://www.w3cschool.cn/phpkfbmgf/apedj4.html

命名规范   
建议统一使用驼峰法，变量名也是，尽量使用英文可读翻译的单词做方法名，特别是对于不喜欢写很多注释的同学   
文件名称和类型名一致，不要在一个文件写多个类，方便代码阅读和管理

比如:
```php
PurchaseInStorageService.php

namespace App\Service;

use App\Service\BaseService;

class PurchaseInStorageService extends BaseService {

    public $a = 0;
    public static $b = 'string';
    /**
      　　*
      　　* @param int $shopId
      　　* @param int $purchaseOrderId
      　　* @return type
      　　 */
    public static function inStorageList(int $shopId, int $purchaseOrderId) {
        
    }
}
```
这是一种比较常见写法，其实更规范和合理的代码是这样,参考代码分层

代码分层  
代码分层的好处就是代码逻辑复用，当需要做一些逻辑聚集操作的时候，可以直接做，不需要在吧需要做的功能全部重写一次，直接调用以前对应的服务层
```
一般代码分层
控制器层Controller
服务接口层 ServiceInterface
服务实现层 Service
服务抽象层 ServiceAbstract 
模型层 Models
和控制器平级的api层
api版本控制层
计划任务层
逻辑层

其实逻辑层和服务层有些概念部分重叠，适当选取分层
```
 

但是这里需要注意的是PHP的抽象层和接口层是不能实例化的，相当于模板，只能继承和实现，需要使用注入的方式来实现多态  

比如现在symfony也是可以做类似java类似的基于组件的最小化开发，类似spring boot开发的意思

还有一些通用的，但是在PHP用不是太常用的分层

错误处理层，相当于php的错误Handel注册处理函数，自定义错误的处理

aop层，根据规范命名的控制器，或者服务层，增加一些额外附加的功能

过滤器层，对请求的过滤或者控制

这些有一些在php出现的比较少，但是都是一些编程思想的实现，通用语各种语言中

为什么要出现接口层，又出现接口实现层，这个其实有多方面考虑，比如多态，集成多种支付的时候，实现支付接口直接去写业务逻辑，规范代码，需要根据不同的类型的支付，统一代码调用

比如
```php
<?php

namespace App\Http\ServiceInterface;

interface PayServiceInterface {

    public function doPay();

    public function callBack();
}
```
有些人说，如果要分细一点，就分得更细，这个主要看系统设计要求和招的开发人员的水平，分层越多，理解起来越难，写的代码就越多，个人建议适当的分层即可。

代码规范  
1，PHP项目代码最好是无BOM的UTF-8格式，减少乱码出现问题

2，MySQL数据库现在建议 utf8mb4

3，关于代码缩进，有些人习惯用空格，有些习惯用tab键

个人建议使用ide的格式化代码功能，就不需要纠结制表符在不同系统的问题了

4，PHP的关键字，必须小写，boolean值：true，false，null 也必须小写。  
下面是PHP的“关键字”，必须小写：   
```php
'__halt_compiler', 'abstract', 'and', 'array', 'as', 'break', 'callable', 'case', 'catch', 'class', 'clone', 'const', 'continue', 'declare', 'default', 'die', 'do', 'echo', 'else', 'elseif', 'empty', 'enddeclare', 'endfor', 'endforeach', 'endif', 'endswitch', 'endwhile', 'eval', 'exit', 'extends', 'final', 'for', 'foreach', 'function', 'global', 'goto', 'if', 'implements', 'include', 'include_once', 'instanceof', 'insteadof', 'interface', 'isset', 'list', 'namespace', 'new', 'or', 'print', 'private', 'protected', 'public', 'require', 'require_once', 'return', 'static', 'switch', 'throw', 'trait', 'try', 'unset', 'use', 'var', 'while', 'xor'
```
其实驼峰法是java比较希望的规范，php使用下划线也是ok的，但是驼峰法习惯之后，更换语言就无压力

如果模块、接口、类、方法使用了设计模式，在命名时体现出具体模式。  
说明：将设计模式体现在名字中，有利于阅读者快速理解架构设计理念。   
正例：  
```php
public class OrderFactory;
public class LoginProxy;
public class ResourceObserver;

1） 获取单个对象的方法用 get 做前缀。   
2） 获取多个对象的方法用 list 做前缀。   
3） 获取统计值的方法用 count 做前缀。   
4） 插入的方法用 save/insert 做前缀。    
5） 删除的方法用 remove/delete 做前缀。   
6） 修改的方法用 update 做前缀。   
```

5， if else 代码块，注意使用{}吧代码标记起来，

6，switch case 注意case的值不要出现过于复杂的，不然会出现case匹配不上或者出现 1,2,3,4,5,6,7,8,9,10 这种会出现配置出问题，因为1和10匹配会出现问题，if else虽然代码看起来不优雅但是问题出的少
```php
foreach ($iterable as $key => $value) {
 
}

foreach ($iterable as $key => &$value) {
 
}
```
这两种写法在如果是只简单吧$value 修改部分的值的时候，&引用操作效率更高，因为没有额外的中间变量，如果只是循环做成一个新数组，无没有实际差别

7，注意权限修饰符使用，一些特殊服务，比如支付，有些变量只能内部使用或者不能修改的时候，注意加上 final  和private，为了安全，虽然php的是独立进程不会出问题，但是需要养成良好的代码习惯

8，类中的常量所有字母都必须大写，单词间用下划线分隔
```php
CONST ORDER_STATUS = 1;
```

9，类的调用静态方法效率明显比实例化对象高，使用容器实例化对象，其实源于java的容器，因为是常驻内存所以效率很高，php也是用容器概念，其实就编程思想来说是没问题的，

但是实际效率和静态方法调用的差距，注意：容器技术并不会带来性能提升，会损失一点点额外性能

10，请求参数安全过滤和转义
```php
$saleOutStorageId = !empty($Request->saleOutStorageId) ? (string) htmlspecialchars(trim($Request->saleOutStorageId), ENT_QUOTES, "UTF-8") : '';
```

当吧参数传入服务方法的时候，这个注意请限定传入类型  
例如Controller
```php
   /**
     * 出库单提交审核
     * @param Request $Request
     * @return type
     * 
     */
    public function submitSaleOutStorage(Request $Request) {

        $saleOutStorageId = !empty($Request->saleOutStorageId) ? (string) htmlspecialchars(trim($Request->saleOutStorageId), ENT_QUOTES, "UTF-8") : '';
        try {
            SaleOutStorageService::submitSaleOutStorage(parent::$shop_id, $saleOutStorageId);
            return response()->json(['code' => 200, 'msg' => '操作成功']);
        } catch (Exception $exception) {
            return response()->json(['code' => 201, 'msg' => $exception->getMessage()]);
        }
    }
 /**
     * 出库单提交审核
     * @param int $shopId
     * @param int $saleOutStorageId
     */
    public static function submitSaleOutStorage(int $shopId, int $saleOutStorageId) {
}
```
注意类型限定是防止转义的一种办法，关于返回是否需要限定类型，其实可以限定，如果代码要求高的话，在方法尾部加上
```php
public static function submitSaleOutStorage(int $shopId, int $saleOutStorageId) :array{
}
```
注意try catch finally的使用，注意捕捉好错误，避免前端不好有返回

try catch finally 会用是很重要的，为了代码的健壮性起了很重要的作用

11，代码逻辑拆分到原子操作
```php
    public static function weekArray() {
        $weekArray['0'] = 'Monday';
        $weekArray['1'] = 'Tuesday';
        $weekArray['2'] = 'Wednesday';
        $weekArray['3'] = 'Thursday';
        $weekArray['4'] = 'Friday';
        $weekArray['5'] = 'Saturday';
        $weekArray['6'] = 'Sunday';
        return $weekArray;
    }
```
比如我要写一个一周相关操作的，所以一周的函数就需要提出来，方便其他人操作，不要全部写到一个方法里面，方便复用

比如我要做某个稍微复杂的判断比如  判断是否是主力合约 ，如果是16以后就是下月是主力合约，如果小于16号是本月是主力合约，返回当月主力合约月份,格式必须是1805这种的

那么这个判断最好拆分到具体的某个方法，而不是写在一起

下面代码是以前的php代码，PHP开发人员看完全没问题，使用下划线最为变量和方法的命名，但是其他语言来，就基本两回事了
```php
    /*
     * 判断是否是主力合约 ，如果是16以后就是下月是主力合约，如果小于16号是本月是主力合约，返回当月主力合约月份,格式必须是1805这种的
     */

    public static function is_main_force($month = '') {
        if (empty($month)) {
            self::$msg = '月份不能为空';
            return false;
        }
        $res = self::is_current_month_over();
        $date = date("y-m-01", time());
        if ($res) {
            //如果大于16号
            $date = date("ym", strtotime("$date  +2 month"));
        } else {
            //小于16号
            $date = date("ym", strtotime("$date  +1 month"));
        }
        if ($month == $date) {
            return true;
        } else {
            return FALSE;
        }
    }
    //当前月是否已过16号
    public static function is_current_month_over() {
        $day = date("d", time());
        if ((int) $day >= 16) {
            return true;
        }
        return FALSE;
    }
```
这里还有值得注意的事情就是，PHP数值对比的时候，虽然会自动转换，但是最好是自己手动转换，防止数据异常转换导致无法捕捉的异常bug

关于代码拆分和封装是很重要的一个编程思想，能否写出简单，可读性好的代码的关键，这个不是你说你想写成这样就可以写成这样的，需要不断的主动去使用这种写代码的思维写出来，或者模仿成习惯

12，不要执着于重复造轮子

比如很多优秀库在github都有，或者本身就在框架自身里面，不需要你自己在去写一套，第一你临时写的思考的不是那么完善，第二如果你不是按照设计模式的思维编写的功能，复用性很差，甚至只能你自己使用

比如laravel有很多不错的第三方扩展库，https://learnku.com/laravel/projects/filter/laravel-library  ,如果实在没有请一定三思而行，多去问问qq群或者社区论坛，不要过于着急的定具体方案，说不定就可以了解其他不错的方案或者库

13，SPL的使用   
spl里面提供很多好用的东西，比如迭代器，一些数据结构，队列，堆

这里要着重说一下，会用和不会用spl的说明你对数据结构的认识差距很大，一定要会用

14，try catch finally
这个是一个标准代码的，友好代码的关键，习惯抛出异常，才能写出健壮的友好的代码
```php
class zx
{
    public static function test(int $tt = 0)
    {
        if (empty($tt) || $tt == 0) {
            throw new Exception("参数错误");
        }
        return 999;
    }
    // service1
    public static function loginService(string $name = '', string $password = '')
    {
        try {
            if (empty($name) || empty($password)) {
                throw new Exception("账号密码不能为空");
            }
            if ($name == 'name' && $password == 'password') {
                return 'OK';
            } else {
                throw new Exception("账号密码错误");
            }
        } catch (Exception $e) {
            throw new Exception($e->getMessage());
        }
    }
    // service2
    public static function newLoginService(string $name = '', string $password = '')
    {
        try {
            if (empty($name) || empty($password)) {
                throw new Exception("账号密码不能为空");
            }
            if ($name == 'name' && $password == 'password') {
                return 'OK';
            } else {
                throw new Exception("账号密码错误");
            }
        } catch (Exception $e) {
            throw $e;
        }
    }
}

try {
    echo zx::test(0);
} catch (Exception $e) {
    echo $e->getMessage();
} finally {
    // 如果有流操作，或者必须操作的东西，注意在这里关掉流，或者处理必要操作的东西，虽然php有很有效的垃圾回收机制
}
```
建议service1的写法，直接把异常扔出去  `throw $e;` 有可能出现提前报错，这个不像java的throws  直接往上级调用者仍异常，有时候出现捕捉的异常不能按你的设计的返回数据格式

15，关于一些常规英文单词的缩写，如果你的英文水平不行，可以使用翻译工具来翻译，缩写的一些单词注意一定是常用单词，比如message 简写成msg，opreation简写成op，这样变量或者方法名会短一些

比如代码的格式化，缩短代码的长度让代码读起来不会太冗长
```
return ['msg'=>'OK','code'=>200,'data'=>$data];
```
建议不要写成
```
return [
    'msg' => 'OK',
    'code' => 200,
    'data' => $data
];
```
如果常见是4-5个返回数据标准，一个简单控制器就十几行代码，会让整个文件的代码变得特别长

16，逻辑代码依赖层不要过多   
A->B->C->D,建议不要多余三层，因为这样，一旦底层代码有一层代码是需要经常修改和变化的代码，那你的建立在这个上面的代码也会需要经常修改，

建议独立，或者协商比如限定返回和参数，过程不管，只要调用和返回格式不变你的代码就不会容易出错，但是逻辑可能出错，减少逻辑报错，但是还是会有逻辑错误,所以逻辑依赖层不建议过多

17，变量使用之前建议申明好类型和初始化，不要随便操作和使用公共变量  
虽然php变量类型由php引擎自己判断，但是为了执行代码效率，减少由于意外赋值或者类型改变引起的异常

关于公共变量，有些同学喜欢在__contract里面声明一个类里面绝大多数方法可能使用到的变量，其实这个是个不好的习惯，如果有人因为某些特殊需求

经过调用的时候，修改了公共变量，首先这个问题引发的问题不找查找，其次
```php
class zx
{
    private $resquest;
    
    public function __construct(Resquest $resquest){
        $this->$resquest = $resquest;
    }
}
```
比如这样，其实现在很多框架都是容器工厂初始化实例化调用类，效率并不是什么问题

建议的写法是哪里用到那里调用，减少公共资源的内存的消耗，特别某些公共方法或者变量特别大的时候

18，在多重循环中，应将最忙的循环放在最内层。

示例：如下代码效率不高。
```php
for (row = 0; row < 100; row++)
{
 for (col = 0; col < 5; col++)
 {
 sum += a[row][col];
 }
}
可以改为如下方式，以提高效率。
for (col = 0; col < 5; col++)
{
 for (row = 0; row < 100; row++)
 {
 sum += a[row][col];
 }
}
```
尽量循环中不要操作数据库或者任何流，比如文件流，字节流等

19，关于错误抑制符@的使用

虽然它会抑制一些特殊的错误，个人建议是捕捉它们而不是抑制错误，因为有些额外的错误很难通过经验判断出来

20，有 try 块放到了事务代码中，catch 异常后，如果需要回滚事务，一定要注意手动回 滚事务。

21，在使用平台资源，譬如短信、邮件、电话、下单、支付，必须实现正确的防重放限制， 如数量限制、疲劳度控制、验证码校验，避免被滥刷、资损。

说明：如注册时发送验证码到手机，如果没有限制次数和频率，那么可以利用此功能骚扰到其 它用户，并造成短信平台资源浪费

还有一点就是调用第三接口的时候一定要做好调用接口发送的参数，和返回参数打下日志，虽然日志会很多，这个是作为排查错误的重要依据

22，关于局部变量的使用

如果有多个foreach循环k，v需要使用不同的，如果有内部变量使用请先申明，不然有时候会出现异常
```php
        $data = [];
        foreach ($array as $k1 => $v1) {
            foreach ($v1 as $k2 => $v2) {
                foreach ($v2 as $k3 => $v3) {
                    $data[] = $v3;
                }
            }
        }
```