### 简述两种屏蔽php程序的notice警告的方法
初始化变量，文件开始设置错误级别或者修改php.ini   
设置`error_reporting` `set_error_handler` 和 `@`抑制错误   

```
1.在程序中添加：error_reporting (E_ALL & ~E_NOTICE);    
2.或者修改php.ini中的：error_reporting = E_ALL   
改为：error_reporting = E_ALL & ~E_NOTICE    
3.error_reporting(0);或者修改php.inidisplay_errors=Off
```

### include_once和require_once 分别返回什么错误级别
include_once会系统警告并继续执行   
require_once会发出系统警告但是会引致致命错误令脚本终止运行

### 例举几个常用的魔术方法, 并说明作用? 
魔术函数  

| 方法 | 作用 |
| ------------ | ------------ |
|__construct()	|实例化类时自动调用|
|__destruct()	|类对象使用结束时自动调用|
|__set()	|在给未定义的属性赋值时自动调用|
|__get()	|调用未定义的属性时自动调用|
|__isset()	|使用 isset() 或 empty() 函数时自动调用|
|__unset()	|使用 unset() 时自动调用|
|__sleep()	|使用 serialize 序列化时自动调用|
|__wakeup()	|使用 unserialize 反序列化时自动调用|
|__call()	|调用一个不存在的方法时自动调用|
|__callStatic()	|调用一个不存在的静态方法时自动调用|
|__toString()	|把对象转换成字符串时自动调用|
|__invoke()	|当尝试把对象当方法调用时自动调用|
|__set_state()	|当使用 var_export() 函数时自动调用，接受一个数组参数|
|__clone()	|当使用 clone 复制一个对象时自动调用|
|__debugInfo()	|使用 var_dump() 打印对象信息时自动调用|

魔术常量   

|名字|	说明|
| ------------ | ------------ |
| `__LINE__`|文件中的当前行号。|
| `__FILE__`|文件的完整路径和文件名。如果用在被包含文件中，则返回被包含的文件名。|
| `__DIR__`	|文件所在的目录。如果用在被包括文件中，则返回被包括的文件所在的目录。它等价于 dirname(`__FILE__`)。除非是根目录，否则目录中名不包括末尾的斜杠。|
| `__FUNCTION__`	|当前函数的名称。匿名函数则为 {closure}。|
| `__CLASS__`	|当前类的名称。类名包括其被声明的作用域（例如 Foo\Bar）。当用在 trait 方法中时，`__CLASS__` 是调用 trait 方法的类的名字。|
| `__TRAIT__`	|Trait 的名字。Trait 名包括其被声明的作用域（例如 Foo\Bar）。|
| `__METHOD__`	|类的方法名。|
| `__NAMESPACE__`	|当前命名空间的名称。|
| `ClassName::class`	|完整的类名。|

__autoload — 尝试加载未定义的类   
本函数已自 PHP 7.2.0 起被废弃，并自 PHP 8.0.0 起被移除。 强烈建议不要依赖本函数。
建议使用 `spl_autoload_register`

```php
function my_autoloader($class) {
    include 'classes/' . $class . '.class.php';
}
spl_autoload_register('my_autoloader');
// 或者可以使用匿名函数
spl_autoload_register(function ($class) {
    include 'classes/' . $class . '.class.php';
});
```

### 例如google,baidu等大型网站，当使用不同客户端（如手机和PC机）访问同样的URL时，呈现的页面却不相同，这是何原理？

简单的可以用user_agent判断,但是及其初步 
可以的话通过服务器或者手机终端特征或者wap网关accept信息等


### 请说明PHP中传值与传引用的区别。什么时候传值什么时候传引用？
传值只是把某一个变量的值传给了另一个变量，而引用则说明两者指向了同一个地方。

### echo(),print(),print_r()的区别
echo是语言结构，无返回值;  
print功能和echo基本相同，不同的是print是函数，有返回值;  
print_r是递归打印，用于输出数组对象   

echo与print:  
它们都不是真正的函数，是一种语法结构（也有说print是函数，echo不是）。   
echo和print 后面都可不用加(),如: echo ‘ok’; print ‘ok’;  
运行速度echo稍快一些，因为echo并不返回值，print返回一个值int(1)。   
结论：  
1、一般用echo，除非三元运算时。```$a=5; ($a==5) ? print '5': print 0;  ```  
2、echo 后一般不要跟()。  
print_r是递归打印，主要用于输出数组对象。   
print只能有一个参数，所以不能不能用”,”,而echo可以。  
Sprintf 以一定的格式 格式化一个字符串  

### 如何实现字符串翻转？
用strrev函数自己实现,不准用PHP内置的就自己写:
```php
strrev($str)  
{  
    $len=strlen($str);  
    $newstr = '';  
    for($i=$len;$i>=0;$i--)  
    {  
        $newstr .= $str{$i};  
    }  
    return $newstr;  
}  
```


### 实现中文字串截取无乱码的方法。
mb_substr()

虽然许多语言每个必要字符都能一对一映射到 8 比特（bit）的值，但也有好几种语言需要非常多的字符来书面通讯，以至于它们的编码范围不能仅仅包含在一个字节里（一个字节 Byte 由 8 比特 bit 构成。每一比特仅能包含两种不同的值： 1 或 0。所以，一字节仅能够表示 256 种不同的值，即 2 的八次方）。 开发多字节字符编码方案是为了在基于字节的常规编码系统中表达超过 256 个字符。

在你操作（trim、split、splice 等等）多字节编码的字符串的时候，由于在这种编码方案下，两个或多个连续字节可能只表达了一个字符，所以你需要使用专门的函数。 否则，当你将不能检测多字节字符串的函数应用到这个字符串的时候，它可能无法检测多字节字符的起始位置，并以乱码字符串结尾，基本丢失了它原来的意思。

mbstring 提供了针对多字节字符串的函数，能够帮你处理 PHP 中的多字节编码。 除此以外，mbstring 还能在可能的字符编码之间相互进行编码转换。 为了方便起见，mbstring 设计成了处理基于 Unicode 的编码，类似 UTF-8、UCS-2 及诸多单字节的编码（在 支持的编码 列出了）。

### 求两个日期的差数,求前一天
```php
(strtotime('2007-3-6')-strtotime('2007-2-5'))/3600*24
// 建议第二种
echo date('Y-m-d H:i:s', strtotime('-1 day'));
```

### 如何用php的环境变量得到一个网页地址的内容？ip地址又要怎样得到？
```php
$_SERVSR['REQUEST_URI'] 
$_SERVER['REMOTE_ADDR']
```

### 获取一个文件的扩展名
建议使用SPL标准库
```php
$info = new SplFileInfo('foo.txt');
var_dump($info->getExtension());
```

### 写几个常用的PHP的扩展的名称和作用
使用`php -m`查看所有cli模式下的扩展   

```powershell
PS C:\Users\Administrator\Desktop> php -v   
PHP 8.0.2 (cli) (built: Feb  3 2021 18:36:37) ( NTS Visual C++ 2019 x64 )   
Copyright (c) The PHP Group   
Zend Engine v4.0.2, Copyright (c) Zend Technologies   
    with Zend OPcache v8.0.2, Copyright (c), by Zend Technologies   
PS C:\Users\Administrator\Desktop> php -m   
[PHP Modules]
```
|  名字 |  说明 |
| ------------ | ------------ |
|bcmath | bc高精度函数 |
|bz2    | gz压缩 |
|calendar | 日历扩展 |
|Core | php核心库|
|ctype |字符类型检测 |
|curl |  libcurl 库 |
|date |时间扩展 |
|dom  | XML和HTML文档进行操作|
|fileinfo  |本模块中的函数通过在文件的给定位置查找特定的 魔术 字节序列 来猜测文件的内容类型以及编码 |
|filter  | 过滤器库|
|gd  |创建和处理包括 GIF， PNG， JPEG， WBMP 以及 XPM 在内的多种格式的图像 |
|gettext  | 国际化的库|
|hash  | 哈希库|
|iconv  | 字符集 扩展库|
|json  | json库 |
|libxml  | xml扩展库 |
|mbstring  | 多字节字符串扩展库 |
|mysqli  | mysql驱动|
|mysqlnd | 基于 libmysqlclient的mysql驱动|
|openssl  | openssl扩展|
|pcre   | 正则表达式扩展|
|PDO  | 数据对象（PDO）扩展|
|pdo_mysql  | 数据对象（PDO）扩展 mysql扩展 |
|Phar  |PHP 归档扩展 |
|readline  |扩展函数实现了访问 GNU Readline 库的接口，命令模式 |
|redis  |redis扩展 |
|Reflection  |反射扩展 |
|session  | session会话扩展|
|SimpleXML  | XML 转换成带有标准属性选择器和数组迭代器的对象 |
|sockets  |sockets扩展 |
|SPL  | PHP标准库|
|standard  | php自动化代码检查工具|
|tokenizer  | 语法级别处理工具|
|xml  |xml扩展 |
|xmlreader  | xml读扩展|
|xmlwriter  | xml写扩展|
|Zend OPcache  | zend vm cache扩展|
|zip  | zip格式 压缩解压扩展|
|zlib  |gzip (.gz) 压缩文件扩展 |

[Zend Modules]   
Zend OPcache  opcache缓存，性能非常好，在fpm，cli模式下都可以使用   

### MVC模式的了解
MVC是Model（模型）、View(视觉）、Controll（控制器）的缩写。  
MVC(Model-View-Controller)介绍   
模型(Model): 应用程序的模型部分关心的是欲显示的数据的细节。模型通常关注的是应用程序的业务逻辑部分，关注的是如何使用数据库来读取和保存数据。   
视图(View): 视图关心的是用户显示的部分，它通常是HTML。   
控制器(Controller)：控制器将特定的模型和视图结合起来，保证将正确的数据显示到页面上。   


### 能够使HTML和PHP分离开使用的模板
常用的模板引擎：smarty，Blade，Twig，Plates，现在用的较多的就是smarty，Blade，Twig  
注意：php自身也是模版引擎

### 简述如何得到当前执行脚本路径，包括所得到参数。
```php
访问http://temp.com/phpinfo.php?id=1
echo $_SERVER['SCRIPT_URL']; //得到/phpinfo.php
echo $_SERVER["SCRIPT_URI"]; //得到http://temp.com/phpinfo.php
echo $_SERVER["SCRIPT_FILENAME"]; //得到F:/www/Temp/phpinfo.php
echo $_SERVER["REQUEST_URI"]; //得到/phpinfo.php?id=1
echo $_SERVER["SCRIPT_NAME"]; //得到/phpinfo.php
在框架里有封装的request的封装工具，一般在框架里不建议使用全局变量
```

### 写出session的运行机制。
session创建时，是否会在服务端记录一个cookie?cookie里面的内容是什么？   
session机制是一种服务器端的机制，服务器使用一种类似于散列表的结构（也可能就是使用散列表）来保存信息。   
当程序需要为某个客户端的请求创建一个session的时候，服务器首先检查这个客户端的请求里是否已包含了一个session标识-称为sessionid，如果已包含一个sessionid则说明以前已经为此客户端创建过session，服务器就按照sessionid把这个session检索出来使用（如果检索不到，可能会新建一个），如果客户端请求不包含sessionid，则为此客户端创建一个session并且生成一个与此session相关联的sessionid，sessionid的值应该是一个既不会重复，又不容易被找到规律以仿造的字符串，这个sessionid将被在本次响应中返回给客户端保存。   

保存这个sessionid的方式可以采用cookie，这样在交互过程中浏览器可以自动的按照规则把这个标识发给服务器。一般这个cookie的名字都是类似于SEEESIONID。   

由于cookie可以被人为的禁止，必须有其他机制以便在cookie被禁止时仍然能够把sessionid传递回服务器。经常被使用的一种技术叫做URL重写，就是把sessionid直接附加在URL路径的后面，附加方式也有两种，一种是作为URL路径的附加信息，表现形式为http://…../xxx;   SEEESIONID=ByOK3vjFD75aPnrF7C2HmdnV6QZcEbzWoWiBYEnLerjQ99zWpBng!-145788764
另一种是作为查询字符串附加在URL后面，表现形式为http://…../xxx?  SEEESIONID=ByOK3vjFD75aPnrF7C2HmdnV6QZcEbzWoWiBYEnLerjQ99zWpBng!-145788764
为了在整个交互过程中始终保持状态，就必须在每个客户端可能请求的路径后面都包含这个SEEESIONID。  

在浏览器页面的情况下F12，查看http的header里面就有session和cookies的标识，现代（2023年11月）用的较少，多数使用的是自定义token模式，是因为前后分开的需求，由php渲染的页面还有一部分使用的是session和cookies

request header
```
GET /-L-Xsjip0QIZ8tyhnq/v.gif?
HTTP/1.1
Accept: image/webp,image/apng,image/svg+xml,image/*,*/*;q=0.8
Accept-Encoding: gzip, deflate, br
Accept-Language: zh-CN,zh;q=0.9,en;q=0.8,en-GB;q=0.7,en-US;q=0.6
Cache-Control: no-cache
Connection: keep-alive
Cookie: BIDUPSID=02317AA0C534B;
Host: sp1.baidu.com
Pragma: no-cache
Referer: https://www.baidu.com/
Sec-Fetch-Dest: image
Sec-Fetch-Mode: no-cors
Sec-Fetch-Site: same-site
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/119.0.0.0 Safari/537.36 Edg/119.0.0.0
sec-ch-ua: "Microsoft Edge";v="119", "Chromium";v="119", "Not?A_Brand";v="24"
sec-ch-ua-mobile: ?0
sec-ch-ua-platform: "Windows"
```

response header
```
HTTP/1.1 200 OK
Access-Control-Allow-Credentials: true
Access-Control-Allow-Methods: GET, POST, OPTIONS
Access-Control-Allow-Origin: *
Cache-Control: no-cache
Connection: keep-alive
Content-Length: 0
Content-Type: image/gif
Date: Sat, 25 Nov 2023 09:04:11 GMT
Pragma: no-cache
Server: nginx/1.8.0
Set-Cookie: BAIDUID_BFESS=02317A6D:SL=0:NR=10:FG=1; Path=/; Domain=baidu.com; Expires=Sun, 24 Nov 2024 09:04:11 GMT; Max-Age=31536000; Secure; SameSite=None
Set-Cookie: BDUSS_BFESS=S1aOVpVekxxjM; Path=/; Domain=baidu.com; Expires=Tue, 22 Nov 2033 09:04:11 GMT; Max-Age=315360000; HttpOnly; Secure; SameSite=None
Set-Cookie: BCLID_BFESS=3537477765940709571; Path=/; Domain=baidu.com; Secure; SameSite=None
Set-Cookie: BDSFRCVID_BFESS=f9FOJexf8g0M5; Path=/; Domain=baidu.com; Secure; SameSite=None
Set-Cookie: H_BDCLCKID_SF_BFESS=tJAf_D; 
Path=/; Domain=baidu.com; Secure; SameSite=None
Tracecode: 025141
```

### Cookie的原理及使用？
Cookie是网站保存在浏览器客户端的信息，也就是说保存在访客的机器里的变量，一般随着HTTP头发送到服务器端。在Cookie生效之后及失效之前，客户每次发出页面请求的时候（包括PHP页面和静态html页面），都会把Cookie一块发送到服务器，只要我们针对它进行相应的处理，就可以实现变量”追随”。

cookie可以跨越子域名。
比如我们在xiaofeicn.com下面注册个个cookie，那么可以在bbs.xiaofeicn.com上读取到该cookie。
session不可以跨越子域名：
比如我们在xiaofeicn.com下面注册个个session，那么不可以在bbs.xiaofeicn.com,www.xiaofeicn.com上读取到该session。

子域名跨域   
原理：  
对于IE来说(默认安全级别下)，iframe、img、link等标签都是只发送session cookie（又叫 第一方cookie），拦截本地cookie发送（又叫第三方cookie）。当这些标签跨域引用一个页面，实际上是发起了一次GET请求。  

如果这个跨域的请求，HTTP返回头中带有Set-Cookie ， 那么这个cookie对浏览器来说，实际上是无效的。  
```php
//www.b.com p3p.php代码内容
/*
 * chrome,firefox不加header都行，ie因为有cookie安全限制，所以就必须加header
 * 可以使用一个吧账号和密码加密的处理成一个字符串传过去，然后去其他子站点处理字符串然后解析成账号密码登陆
 * 加密方法一定是可以逆行解的，不然就蛋疼了，使用http://php.net/manual/zh/book.mcrypt.php这个函数，或者自己写其他的方法
 * 
 * JS的提交方法，ajax也可以使用
 * 
 * xmlhttp.setRequestHeader( "P3P" , 'CP="CURa ADMa DEVa PSAo PSDo OUR BUS UNI PUR INT DEM STA PRE COM NAV OTC NOI DSP COR"' );
 */

$password = 'zzzzzzzzzzzzzzz';
echo "<script src='http://www.a.com/cookie.php?password=$password'></script>";

//www.a.com cookies代码内容
<?php
session_start();
header('P3P: CP="CURa ADMa DEVa PSAo PSDo OUR BUS UNI PUR INT DEM STA PRE COM NAV OTC NOI DSP COR"'); 
setcookie("zx", $_GET['password'], time()+3600, "/");
//www.a.com index.php的代码内容
var_dump($_COOKIE);
```

### 请将数组的值用`,`号分隔并合并成字符串输出。如何将一个以`,`隔开的字符串分割成数组？
参考 implode.php 把数组变成字符串,这里 `,`也可以是其他符号比如`+`   
要掌握implode和explode的用法。
```php
$arr = array('Hello','World!','Beautiful','Day!');
echo implode(",",$arr);

$str = "Hello,World";
print_r (explode(",",$str));
```


### 不用新变量直接交换现有两个变理的值
```php
list($a,$b) = array($a ,$b) ;
```

### 表单中 get与post提交方法的区别?
a、Get 方法通过 URL 请求来传递用户的数据，将表单内各字段名称与其内容，以成对的字符串连接，置于 action 属性所指程序的 url 后，如http://www.domain.com/test.asp?name=51js&password=51js，数据都会直接显示在 url 上，就像用户点击一个链接一样；Post 方法通过 HTTP post 机制，将表单内各字段名称与其内容放置在 HTML 表头(header)内一起传送给服务器端交由 action 属性能所指的程序处理，该程序会通过标准输入(stdin)方式，将表单的数据读出并加以处理  

b、 Get 方式需要使用 $_GET 来取得变量的值；而 Post 方式通过 $_POST 来访问提交的内容

c、Get 方式传输的数据量非常小，一般限制在 2 KB 左右，但是执行效率却比 Post 方法好；而 Post 方式传递的数据量相对较大，它是等待服务器来读取数据，不过也有字节限制，这是为了避免对服务器用大量数据进行恶意攻击。可在php.in中 对 post_max_size 进行设置。
建议：除非你肯定你提交的数据可以一次性提交，否则请尽量用 Post 方法

d、Get 方式提交数据，会带来安全问题，比如一个登陆页面，通过 Get 方式提交数据时，用户名和密码将出现在 URL 上，如果页面可以被缓存或者其他人可以访问客户这台机器，就可以从历史记录获得该用户的帐号和密码，所以表单提交建议使用 Post 方法；Post 方法提交的表单页面常见的问题是，该页面如果刷新的时候，会弹出一个对话框。

建议：出于安全性考虑，建议最好使用 Post 提交数据

在B/S应用程序中，前台与后台的数据交互，都是通过HTML中Form表单完成的。Form提供了两种数据传输的方式——get和post。虽然它们都是数据的提交方式，但是在实际传输时确有很大的不同，并且可能会对数据产生严重的影响。虽然为了方便的得到变量值，Web容器已经屏蔽了二者的一些差异，但是了解二者的差异在以后的编程也会很有帮助的。

Form中的get和post方法，在数据传输过程中分别对应了HTTP协议中的GET和POST方法。   

二者主要区别如下：  

a、Get是用来从服务器上获得数据，而Post是用来向服务器上传递数据。  
b、Get将表单中数据的按照variable=value的形式，添加到action所指向的URL后面，并且两者使用”?”连接，而各个变量之间使用”&”连接；Post是将表单中的数据放在form的数据体中，按照变量和值相对应的方式，传递到action所指向URL。

c、Get是不安全的，因为在传输过程，数据被放在请求的URL中，而如今现有的很多服务器、代理服务器或者用户代理都会将请求URL记录到日志文件中，然后放在某个地方，这样就可能会有一些隐私的信息被第三方看到。另外，用户也可以在浏览器上直接看到提交的数据，一些系统内部消息将会一同显示在用户面前。Post的所有操作对用户来说都是不可见的。

d、Get传输的数据量小，这主要是因为受URL长度限制；而Post可以传输大量的数据，所以在上传文件只能使用Post（当然还有一个原因，将在后面的提到）。

e、Get限制Form表单的数据集的值必须为ASCII字符；而Post支持整个ISO10646字符集。

f、Get是Form的默认方法。

*.Post传输数据时，不需要在URL中显示出来，而Get方法要在URL中显示。
*.Post传输的数据量大，可以达到2M，而Get方法由于受到URL长度的限制,只能传递大约1024字节.
*.Post顾名思义,就是为了将数据传送到服务器段,Get就是为了从服务器段取得数据.而Get之所以也能传送数据,只是用来设计告诉服务器,你到底需要什么样的数据.Post的信息作为http请求的内容，而Get是在Http头部传输的。

### Cookie、session的联系和区别
session是服务器端缓存，cookie是客户端缓存。
cookie机制采用的是在客户端保持状态的方案，而session机制采用的是在服务器端保持状态的方案。

Session采用键值对 , 也就是说ID存放客户端 , 而值放在服务器端 , 是通过用户的ID去找服务器上对应的值 , 这种方式值放置在服务器端 ,有个时间限制 ,时间到则服务器自动释放.  
Cookies则有两种方法 , 一种方法是把值保存在浏览器的变量中 , 当浏览器关闭时结束 , 另一种方法是保存在硬盘中 , 只要时间不过期 , 下次还可使用.  

Session 是由应用服务器维持的一个服务器端的存储空间，用户在连接服务器时，会由服务器生成一个唯一的SessionID,用该SessionID 为标识符来存取服务器端的Session存储空间。
 
而SessionID这一数据则是保存到客户端，用Cookie保存的，用户提交页面时，会将这SessionID提交到服务器端，来存取Session数据。这一过程，是不用开发人员干预的。所以一旦客户端禁用Cookie，那么Session也 会失效。  

服务器也可以通过URL重写的方式来传递SessionID的值，因此不是完全依赖Cookie。如果客户端Cookie禁用，则服务器可以自动通过重写URL的方式来保存Session的值，并且这个过程对程序员透明。  

可以试一下，即使不写Cookie，在使用request.getCookies();   
取出的Cookie数组的长度也是1，而这个Cookie的名字就是JSESSIONID，还有一个很长的二进制的字符串，是SessionID的值。

### isset()和empty()的区别
两者都是测试变量用的。但是isset()是测试变量是否被赋值，而empty()是测试一个已经被赋值的变量是否为空。  
如果一个变量没被赋值就引用在php里是被允许的,但会有notice提示。如果一个变量被赋空值，$foo=''或者$foo=0或者$foo=false,那么empty($foo)返回真  
isset($foo)也返回真，就是说赋空值不会注销一个变量。  
要注销一个变量，可以用 unset($foo)或者$foo=NULL。

### 使用哪些工具进行版本控制?
cvs ,svn ,git

### 请写一个函数验证电子邮件的格式是否正确 
```php
function checkEmail($email)
{
$pregEmail="/([a-z0-9]*[-_/.]?[a-z0-9]+)*@([a-z0-9]*[-_]?[a-z0-9]+)+[/.][a-z]{2,3}([/.][a-z]{2})?/i";
    return preg_match($pregEmail,$email);  
}

建议使用官方的过滤器 
https://www.php.net/manual/zh/ref.filter.php

官方支持的常用过滤器还是挺多的
https://www.php.net/manual/zh/filter.filters.validate.php

$emails = [
    "bob@example.com",
    "test@example.local",
    "invalidemail"
];

var_dump(filter_var($emails, FILTER_VALIDATE_EMAIL, FILTER_REQUIRE_ARRAY));

以上示例会输出：

array(3) {
  [0]=>
  string(15) "bob@example.com"
  [1]=>
  string(18) "test@example.local"
  [2]=>
  bool(false)
}

```

### 请写出PHP权限控制修饰符
```php
public(公共)
private(私用)
protected(保护) 
final
static
const
```

### 解析一个URL
```php
$url ="http://ci.localhost/index.php/home/adminlogin";
//$url = "http://shopnc.localhost/shop/index.php?act=goods&op=index&goods_id=25220";
$s = parse_url($url);
var_dump($s);
$t = parse_str($s['query'],$arr);
var_dump($arr);
var_dump(pathinfo($url)); //不行

var_dump(basename($url));
var_dump(dirname($url));
//这种模式类型都不行，所以换个思路
$mm = $s['path'];
$g = explode("/",$mm);
var_dump($g);
//unset($g['0']);
//var_dump($g);
list($b,$n,$acttion,$function) = $g;
```

### PHP配置指令作用域说明
PHP总共有4个配置指令作用域：（PHP中的每个指令都有自己的作用域，指令只能在其作用域中修改，不是任何地方都能修改配置指令的）  
PHP_INI_PERDIR：指令可以在php.ini、httpd.conf或.htaccess文件中修改   
PHP_INI_SYSTEM：指令可以在php.ini 和 httpd.conf 文件中修改  
PHP_INI_USER：指令可以在用户脚本中修改  
PHP_INI_ALL：指令可以在任何地方修改  

### 可变变量 
有时候使用可变变量名是很方便的。就是说，一个变量的变量名可以动态的设置和使用。一个普通的变量通过声明来设置
有些时候需要可扩展的多种支付类型可以写成
```php
$identify = $this->identify;  //入口标识，必须和类名一致
$pay = New  $identify();
$pay->pay(); 
//可变变量 也可以实现类似的可扩展的方法

$a = "whfbbs"; //whfbbs就是可变变量的名字
$$a = 'b';
echo $whfbbs;
```

### $this 和 –>& 引用 的意思和区别  
$this即是实例化对象本身,类的伪对象c/c++类似,但是注意不是完全一样的
&在c里面叫取地址符，但是php里面完全不是，官方原文是：

```
在 PHP 中引用意味着用不同的名字访问同一个变量内容。
这并不像 C 的指针：例如你不能对他们做指针运算，他们并不是实际的内存地址，查看引用不是什么了解更多信息。 替代的是，引用是符号表别名。
注意在PHP 中，变量名和变量内容是不一样的， 因此同样的内容可以有不同的名字。
最接近的比喻是 Unix 的文件名和文件本身——变量名是目录条目，而变量内容则是文件本身。
引用可以被看作是 Unix 文件系统中的硬链接。
```
仅作为别名理解，足以
还有比如

foreach($array as $key =>&$value) { }  
//并不会加速循环处理速度，仅是提供  $value可以修改修改其参数的值

function functionName(&$param) {          }  
//仅传递进去，返回该值  引用传递

function functionName($param，&$error) {        }  
//引用返回

不清楚的可以看下官方文档说明

在类的成员方法里面，可以用 ->（对象运算符）：$this->property（其中 property 是该属性名）这种方式来访问非静态属性。静态属性则是用 ::（双冒号）：self::$property 来访问。  
更多静态属性与非静态属性的区别参见  
当一个方法在类定义内部被调用时，有一个可用的伪变量 $this。$this 是一个到主叫对象的引用（通常是该方法所从属的对象，但如果是从第二个对象静态调用时也可能是另一个对象）。  

(废话一句，我也认为php和c/c++的基本用法和数据结构类似，其实是大错特错，仅仅是类似，但是基本实现了壳，比如php7的严格数据返回格式)  


###  Deprecated:  Automatically populating $HTTP_RAW_POST_DATA is deprecated and will be removed in a future version. To avoid this warning set 'always_populate_raw_post_data' to '-1' in php.ini and use the php://input stream instead. in Unknown on line 0 错误

在很多接口对接中遇到的这个问题 ，主要原因就是 php7.0之前 always_populate_raw_post_data默认是0，需要设置成-1，必须在php.ini里面设置
7.0之后就没这问题了，属于遗留bug
Warning:  Cannot modify header information - headers already sent in Unknown on line 0，也有可能是由这个引起的

###  `=`  `==`  `===` 的区别
`=` 赋值   
`==` 比较类型必须一致，先转换类型在比较     
`===` 同时比较类型和数值，都一致才是true  
需要细细理解，因为php是弱语言类型，容易出现一些bug判断  


### 遍历所有目录
建议使用SPL的库来实现  
你可以使用PHP的SPL（Standard PHP Library）中的DirectoryIterator类来遍历目录。以下是一个简单的示例：

```php
$dir = new DirectoryIterator('/path/to/directory');

foreach ($dir as $fileInfo) {
    if (!$fileInfo->isDot()) {
        echo $fileInfo->getFilename() . "\n";
    }
}
```

在这个示例中，我们首先实例化了一个DirectoryIterator对象，然后使用foreach循环遍历目录中的文件和子目录。在循环中，我们使用$fileInfo->getFilename()方法来获取文件或子目录的名称，并使用$fileInfo->isDot()方法来排除当前目录和父目录。

你还可以使用RecursiveDirectoryIterator类来递归遍历目录及其子目录。示例代码如下：

```php
$dir = new RecursiveDirectoryIterator('/path/to/directory');
$iterator = new RecursiveIteratorIterator($dir, RecursiveIteratorIterator::SELF_FIRST);

foreach ($iterator as $fileInfo) {
    if (!$fileInfo->isDot()) {
        echo $fileInfo->getFilename() . "\n";
    }
}
```

在这个示例中，我们首先实例化了一个RecursiveDirectoryIterator对象，然后使用RecursiveIteratorIterator类来递归遍历目录及其子目录。其余部分和前面的示例类似。

方案二：
```php
function zx($dir){
    if(is_dir($dir)){
         $filesnames = scandir($dir);
         foreach ($filesnames as $name) {
             if($name!='.'&&$name!='..'){
             echo $name;
             }
             if($name!='.'&&$name!='..'){
             if(is_dir($name)){
                 zx($name);
             }else{
                 echo '这是文件';
             }
            } 
             echo '<br>';
     }
    }
}
```

### instance of的作用, 经常在什么设计模式中使用
instance of函数是php5中新添的面向对象的函数。  
他主要的做用是 检测一个给定的对象是否属于（继承于）某个类（class）、某个类的子类、某个接口（interface）。若是是则返回true。反之返回false;   
一般用单例模式,但是其他的模式也会用到 

### 计算几天前，几个月前，固定日子多少时间前
```php
echo strtotime("now") . "<br>";
echo strtotime("15 October 1980") . "<br>";
echo strtotime("+5 hours") . "<br>";
echo strtotime("+1 week") . "<br>";
echo strtotime("+1 week 3 days 7 hours 5 seconds") . "<br>";
echo strtotime("next Monday") . "<br>";
echo strtotime("last Sunday");

// 输出的是时间戳需要date转换
$apply['apply_date']; // 某月某日 时间戳
$contract['application_days']; // 多天前
$days = "+".$contract['application_days']." days";
$first_pay_day =date("Y-m-d",strtotime($days,strtotime(date("Y-m-d", $apply['apply_date']))));
```

### 解决urlencode 没有吧=转换成%20 类似的问题
Rawurldecode这个函数 rawurlencode 最好使用这对函数
按照 RFC 1738 对 URL 进行编码
返回字符串，此字符串中除了 -_. 之外的所有非字母数字字符都将被替换成百分号（%）后跟两位十六进制数。这是在 RFC 1738 中描述的编码，是为了保护原义字符以免其被解释为特殊的 URL 定界符，同时保护 URL 格式以免其被传输媒体（像一些邮件系统）使用字符转换时弄乱。

与urlencode()的区别：
urlencode:
返回字符串，此字符串中除了 -_. 之外的所有非字母数字字符都将被替换成百分号（%）后跟两位十六进制数，空格则编码为加号（+）。此编码与 WWW 表单 POST 数据的编码方式是一样的，同时与 application/x-www-form-urlencoded 的媒体类型编码方式一样。由于历史原因，此编码在将空格编码为加号（+）方面与 RFC1738 编码（参见 rawurlencode()）不同。

### 如何在php中设置header头信息 
建议参考：http://www.cnblogs.com/zx-admin/p/6172029.html
内容很多以下是几个简单demo
```php
//定义编码
header( 'Content-Type:text/html;charset=utf-8 ');
//Atom
header('Content-type: application/atom+xml');
//CSS
header('Content-type: text/css');
//Javascript
header('Content-type: text/javascript');
//JPEG Image
header('Content-type: image/jpeg');
//JSON
header('Content-type: application/json');
//PDF
header('Content-type: application/pdf');
//RSS
header('Content-Type: application/rss+xml; charset=ISO-8859-1');
//Text (Plain)
header('Content-type: text/plain');
//XML
header('Content-type: text/xml');
//200 OK
header('HTTP/1.1 200 OK');
//设置一个404头:
header('HTTP/1.1 404 Not Found');
//设置地址被永久的重定向
header('HTTP/1.1 301 Moved Permanently');
//转到一个新地址
header('Location: http://www.example.org/');
//文件延迟转向:
header('Refresh: 10; url=http://www.example.org/');
print 'You will be redirected in 10 seconds';
//当然，也可以使用html语法实现
//<meta http-equiv="refresh" content="10;http://www.example.org/ />
//override X-Powered-By: PHP:
header('X-Powered-By: PHP/4.4.0');
header('X-Powered-By: Brain/0.6b');
//文档语言
header('Content-language: en');
//告诉浏览器最后一次修改时间
$time = time() - 60; // or filemtime($fn), etc
header('Last-Modified: '.gmdate('D, d M Y H:i:s', $time).' GMT');
//告诉浏览器文档内容没有发生改变
header('HTTP/1.1 304 Not Modified');
//设置内容长度
header('Content-Length: 1234');
//设置为一个下载类型
header('Content-Type: application/octet-stream');
header('Content-Disposition: attachment; filename="example.zip"');
header('Content-Transfer-Encoding: binary');
//load the file to send:
readfile('example.zip');
//对当前文档禁用缓存
header('Cache-Control: no-cache, no-store, max-age=0, must-revalidate');
header('Expires: Mon, 26 Jul 1997 05:00:00 GMT'); // Date in the past
header('Pragma: no-cache');
//设置内容类型:
header('Content-Type: text/html; charset=iso-8859-1');
header('Content-Type: text/html; charset=utf-8');
header('Content-Type: text/plain'); //纯文本格式
header('Content-Type: image/jpeg'); //JPG***
header('Content-Type: application/zip'); // ZIP文件
header('Content-Type: application/pdf'); // PDF文件
header('Content-Type: audio/mpeg'); // 音频文件
header('Content-Type: application/x-shockw**e-flash'); //Flash动画
//显示登陆对话框
header('HTTP/1.1 401 Unauthorized');
header('WWW-Authenticate: Basic realm="Top Secret"');
print 'Text that will be displayed if the user hits cancel or ';
print 'enters wrong login data';
```

### 取得客户端IP

```php
/**
 * 获取客户端IP地址
 * @param integer $type 返回类型 0 返回IP地址 1 返回IPV4地址数字
 * @return mixed
 */
function get_client_ip($type = 0) {
	$type       =  $type ? 1 : 0;
    static $ip  =   NULL;
    if ($ip !== NULL) return $ip[$type];
    if (isset($_SERVER['HTTP_X_FORWARDED_FOR'])) {
        $arr    =   explode(',', $_SERVER['HTTP_X_FORWARDED_FOR']);
        $pos    =   array_search('unknown',$arr);
        if(false !== $pos) unset($arr[$pos]);
        $ip     =   trim($arr[0]);
    }elseif (isset($_SERVER['HTTP_CLIENT_IP'])) {
        $ip     =   $_SERVER['HTTP_CLIENT_IP'];
    }elseif (isset($_SERVER['REMOTE_ADDR'])) {
        $ip     =   $_SERVER['REMOTE_ADDR'];
    }
    // IP地址合法验证
    $long = sprintf("%u",ip2long($ip));
    $ip   = $long ? array($ip, $long) : array('0.0.0.0', 0);
    return $ip[$type];
}
```

### 写代码来解决多进程/线程同时读写一个文件的问题
PHP是不支持多线程的，可以使用php的flock加锁函数实现。
```php
        $fp = fopen("/tmp/lock.txt", "w+");
        if (flock($fp, LOCK_EX)) { // 进行排它型锁定
            fwrite($fp, "Write something here\n");
            flock($fp, LOCK_UN); // 释放锁定
        } else {
            echo "Couldn't lock the file !";
        }
        fclose($fp);
```

### 判断一个数据是否是一个标准的json数据
```php
function is_json($string) {
            json_decode($string);
            return (json_last_error() == JSON_ERROR_NONE);
        }
define ('JSON_ERROR_NONE', 0);

PHP 8.3
json_validate(string $json, int $depth = 512, int $flags = 0): bool

var_dump(json_validate('{ "test": { "foo": "bar" } }'));
var_dump(json_validate('{ "": "": "" } }'));
```

|  名字 |  说明 |
| ------------ | ------------ |
|JSON_ERROR_NONE	 |                   没有错误发生|	
|JSON_ERROR_DEPTH	|                到达了最大堆栈深度	|
|JSON_ERROR_STATE_MISMATCH |          无效或异常的 JSON	|
|JSON_ERROR_CTRL_CHAR     |       	控制字符错误，可能是编码不对|	
|JSON_ERROR_SYNTAX	  |              语法错误|
|JSON_ERROR_UTF8|  异常的 UTF-8 字符，也许是因为不正确的编码 |                 
|JSON_ERROR_RECURSION|	 One or more recursive references in the value to be|
|JSON_ERROR_INF_OR_NAN |  One or more NAN or INF values in the value to be| 
|JSON_ERROR_UNSUPPORTED_TYPE|指定的类型，值无法编码。|                         
|JSON_ERROR_INVALID_PROPERTY_NAME|	指定的属性名无法编码。|
|JSON_ERROR_UTF16|	             畸形的 UTF-16 字符，可能因为字符编码不正确。|	

### 写一个简单的行为控制函数
```php
//简单行为管理，如果请求此方法次数多于5次，就显示验证码 吧当前方法的name传进来,
//有效时间是5分钟,$return=1是增加，$return=2就是只是返回$_COOKIE[$name]的值
function behavior_function($function = __FUNCTION__, $class = __CLASS__, $return = 1) {
	$name = 'behavior_' . $class . '_' . $function;
	if ($return == 1) {
		setcookie($name, $_COOKIE[$name] + 1, time() + 3000, "/");
	} elseif ($return == 2) {
		return $_COOKIE[$name] > 5 ? true : false;
	}
}
```

### 三元运算
```php
($a==5) ? print '5':print 0;
```

###  PHP中的替代语法(冒号、endif、endwhile、endfor)

PHP 提供了一些流程控制的替代语法，包括 if，while，for，foreach 和 switch。替代语法的基本形式是把左花括号（{）换成冒号（:），把右花括号（}）分别换成 endif;，endwhile;，endfor;，endforeach; 以及 endswitch;。

Demo :
```php
if ($a == 5):
    echo "a equals 5";
elseif ($a == 6):
    echo "!!!";
else:
    echo "a is neither 5 nor 6";
endif;
```
注意：不支持在同一个控制块内混合使用两种语法

### 转钱的大写
```php
//数字转大写 此函数只有到分
function cny($ns) {
    static $cnums = array("零", "壹", "贰", "叁", "肆", "伍", "陆", "柒", "捌", "玖"),
    $cnyunits = array("圆", "角", "分"),
    $grees = array("拾", "佰", "仟", "万", "拾", "佰", "仟", "亿");
    list($ns1, $ns2) = explode(".", $ns, 2);
    $ns2 = array_filter(array($ns2[1], $ns2[0]));
    $ret = array_merge($ns2, array(implode("", _cny_map_unit(str_split($ns1), $grees)), ""));
    $ret = implode("", array_reverse(_cny_map_unit($ret, $cnyunits)));
    return str_replace(array_keys($cnums), $cnums, $ret);
}

function _cny_map_unit($list, $units) {
    $ul = count($units);
    $xs = array();
    foreach (array_reverse($list) as $x) {
        $l = count($xs);
        if ($x != "0" || !($l % 4))
            $n = ($x == '0' ? '' : $x) . ($units[($l - 1) % $ul]);
        else
            $n = is_numeric($xs[0][0]) ? $x : '';
        array_unshift($xs, $n);
    }
    return $xs;
}
```

### PHP支持的数据类型

四种标量类型：  
boolean （布尔型）  
integer （整型）  
float （浮点型, 也称作 double)  
string （字符串）  
两种复合类型：  
array （数组）  
object （对象）  
最后是两种特殊类型：  
resource　（资源）  
NULL　（NULL）  
为了确保代码的易读性，本手册还介绍了一些伪类型：  
mixed  
number  
callback  


### 请说明在php.ini中safe_mode开启之后对于PHP系统函数的影响?

safe_mode是唯一PHP_INI_SYSTEM属性，必须通过php.ini或httpd.conf来设置。  
要启用safe_mode，只需修改php.ini： safe_mode = On 或者修改httpd.conf，  
定义目录：
Options FollowSymLinks php_admin_value safe_mode 1   
重启apache后safe_mode就生效了。  
启动safe_mode，会对许多PHP函数进行限制，特别是和系统相关的文件打开、命令执行等函数。 
默认情况下，所有操作文件的函数将只能操作与脚本UID相同的文件。  
注意：如果在linux中启用了safe_mode，那么如果要在一个目录中创建一个目录，比如要在/upload中创建一个20081202，那么/upload目录所有者必须是apache的所有者

### zend optimizer是什么
用优化代码的方法来提高php应用程序的执行速度，且可以解密Zend Guard加密过后代码，使之能够正常运行

Zend Optimizer是一个用于PHP的免费应用程序，它可以提高PHP应用程序的性能。Zend Optimizer通过在运行时对PHP代码进行优化来加速脚本的执行。它可以对PHP代码进行解析和优化，从而提高脚本的执行速度，并且可以降低内存消耗。

Zend Optimizer还可以提供一些额外的安全功能，比如对PHP代码进行加密和解密，以防止未经授权的访问和修改。它还能够检测和修复一些常见的PHP代码错误，提高应用程序的稳定性和安全性。

需要注意的是，Zend Optimizer已经被Zend Guard替代，Zend Guard提供了更多的功能和更好的性能优化。

### 在PHP中，heredoc是一种特殊的字符串，作用是什么？
heredoc的语法是用"<<<"加上自己定义成对的标签，在标签范围內的文字视为一个字符串
定界符    
例子:   
```php
$str = <<<EOT
   my name is Jiang Qihui!
EOT;
```

### 面向对象中，self与$this的区别是？
this是指向当前对象的指针(姑且用C里面的指针来看吧),self是指向当前类的指针,parent是指向父类的指针(作者注，不能看做c的指针，只能看做类似别名的东西)   
1.self可以访问本类中的静态属性和静态方法，可以访问父类中的静态属性和静态方法。用self时，可以不用实例化的  
2.this可以调用本类中的方法和属性，也可以调用父类中的可以调的方法和属性，可以说除过静态和const常量，基本上其他都可以使用this联络   
3.parent是指向父类的指针，一般我们使用parent来调用父类的构造函数   


### 求两个日期的差数，例如2007-2-5 ~ 2007-3-6 的日期差数
```php
$begin=strtotime('2007-2-5');
$end=strtotime('2007-3-6');
echo ($end-$begin)/(24*3600);
```

### foo()和@foo()之间有什么区别?
错误控制运算符 `@`  
@foo()控制错误输出  有些时候`@`无法完全一致错误显示，一定要设置错误显示级别


### 为了微信页面好看，将中文字符小于4的补充空格
```php
function cn_string_to_4($str) {
    if (mb_strlen($str, 'utf8') < 4) {
       return $str = $str . str_repeat('&nbsp;&nbsp;&nbsp;&nbsp;', (4 - mb_strlen($str, 'utf8')));
            }
            return $str;
        }
```

### context上下文 php版解释

context翻译为上下文其实不是很好，只是翻译理解大概的作用，对于开发来说，context是对定义的使用的变量，常量或者说是配置，  
部分的函数功能除了缺省值之外，往往需要手动设置一些定义量来配合当前语境，来适配开发者想法的需求，这些可以适配其他方法或者函数的  
定义量就是context，数据来源有可能是变量，也可能是数据流，这些函数是为了适应更多其他函数调用或者方便开发者使用操作函数，  
让开发者配合当前语境来设置，比如stream_context_create 通过设置选项来让  file_get_contents实现更多需求的功能（php中例子）
比如fopen操作多个数据流，返回值可以区分不同的打开的数据流,这个不是很确切但是足以说明问题  

### php变量和数组大小限制
php.ini 的memory_limit的大小就是php变量的大小
![image](../images/chapter_1/2.jpg)

### php数组操作
```php
$people = array("Bill", "Steve", "Mark", "David");
echo current(people)."<br>";//当前元素是Billechonext(people)."<br>";
echo current(people)."<br>";//现在当前元素是Steveechoprev(people)."<br>";
echo end(people)."<br>";//最后一个元素是Davidechoprev(people)."<br>";
echo current(people)."<br>";//目前的当前元素是Markechoreset(people)."<br>";
echo next($people) . "<br>"; // Bill 的下一个元素是 Steve

print_r (each($people)); // 返回当前元素的键名和键值（目前是 Steve），并向前移动内部指针
```


### PHP.ini中auto_prepend_file与auto_append_file的用法
使用auto_prepend_file与auto_append_file在所有页面的顶部与底部require文件。  
php.ini中有两项：  
auto_prepend_file 在页面顶部加载文件   
auto_append_file 在页面底部加载文件  
使用这种方法可以不需要改动任何页面，当需要修改顶部或底部require文件时，只需要修改auto_prepend_file与auto_append_file的值即可。  
例如：修改php.ini，修改auto_prepend_file与auto_append_file的值。  
auto_prepend_file = "/home/fdipzone/header.php"  
auto_append_file = "/home/fdipzone/footer.php"  

这样就不需要修改代码，但是移植的时候一定要记得加上这个配置  


### php吧字符串直接转换成数组处理
```php
$str ='123456';
echo strlen($str) - 1;
echo '<br>';
echo $str{strlen($str) - 1};
echo '<br>';
echo $str[strlen($str) - 1];
```
以后处理即使很复杂的字符串，都可以很轻松的处理了

### 支持的协议和封装协议
file:// — 访问本地文件系统   
http:// — 访问 HTTP(s) 网址   
ftp:// — 访问 FTP(s) URLs  
php:// — 访问各个输入/输出流（I/O streams）  
zlib:// — 压缩流   
data:// — 数据（RFC 2397）  
glob:// — 查找匹配的文件路径模式   
phar:// — PHP 归档   
ssh2:// — Secure Shell 2   
rar:// — RAR   
ogg:// — 音频流  
expect:// — 处理交互式的流   

常用的  
php:// 访问各个输入/输出流    
比如接受一些二进制的数据流 

```php
$data = urldecode(file_get_contents('php://input'));  
```

其实这个用处很大，可以好好研究，特别是各种语言对接API的时候   

php://input 是个可以访问请求的原始数据的只读流。 POST 请求的情况下，最好使用 php://input 来代替 $HTTP_RAW_POST_DATA，因为它不依赖于特定的 php.ini 指令。 而且，这样的情况下 $HTTP_RAW_POST_DATA 默认没有填充， 比激活 always_populate_raw_post_data 潜在需要更少的内存。 enctype="multipart/form-data" 的时候 php://input 是无效的   
php://output   
php://output 是一个只写的数据流， 允许你以 print 和 echo 一样的方式 写入到输出缓冲区。   
php://fd    
php://fd 允许直接访问指定的文件描述符。 例如 php://fd/3 引用了文件描述符 3。   

php://memory 和 php://temp   
php://memory 和 php://temp 是一个类似文件 包装器的数据流，允许读写临时数据。 两者的唯一区别是 php://memory 总是把数据储存在内存中， 而 php://temp 会在内存量达到预定义的限制后（默认是 2MB）存入临时文件中。 临时文件位置的决定和 sys_get_temp_dir() 的方式一致。  
php://temp 的内存限制可通过添加 /maxmemory:NN 来控制，NN 是以字节为单位、保留在内存的最大数据量，超过则使用临时文件。   

php://filter    
php://filter 是一种元封装器， 设计用于数据流打开时的筛选过滤应用。 这对于一体式（all-in-one）的文件函数非常有用，类似 readfile()、 file() 和 file_get_contents()， 在数据流内容读取之前没有机会应用其他过滤器。   

php://filter 目标使用以下的参数作为它路径的一部分。 复合过滤链能够在一个路径上指定。详细使用这些参数可以参考具体范例。   

### 获取系统和用户定义的常量，方法，变量
```php
get_defined_constants();//获取定义的常量
get_defined_vars();//获取定义的变量
get_defined_functions();//获取定义的方法
```


###  隐藏 PHP后缀
统弱点的难度。在 php.ini 文件里设置 expose_php = off ，可以减少他们能获得的有用信息。  
一些简单的方法可以帮助隐藏 PHP，这样做可以提高攻击者发现系另一个策略就是让 web 服务器用 PHP 解析不同扩展名。无论是通过 .htaccess 文件还是 Apache 的配置文件，都可以设置能误导攻击者的文件扩展名：  
AddType application/x-httpd-php .asp .py .pl   

使用未知的扩展名作为 PHP 的扩展名  
AddType application/x-httpd-php .bop .foo .133t   

用 HTML 做 PHP 的文件后缀   
AddType application/x-httpd-php .htm .html     
可以看头部信息只要是php，仅做一部分防御作用  


###  范围解析操作符 （::）
范围解析操作符（也可称作 Paamayim Nekudotayim）或者更简单地说是一对冒号，可以用于访问静态成员，类常量，还可以用于覆盖类中的属性和方法。


###  判断文件是否引用成功
```php
if (false === @include_once 'OpenID/RelyingParty.php') {
    exit('引用XX失败，请确保文件路径正确');
}
```

### 单引号和双引号的区别在php语言中
（上面已有解释，但是需要一个详细的理解）  
用单引号代替双引号来包含字符串，这样做会更快一些。因为PHP会在双引号包围的字符串中搜寻变量，单引号则不会，注意：只有echo能这么做，它是一种可以把多个字符串当作参数的“函数”(译注：PHP手册中说echo是语言结构，不是真正的函数，故把函数加上了双引号)。    
PS：在单引号中，PHP不会自动搜寻变量、转义字符等，因此效率上快很多。而一般来说字符串是没有变量的，所以使用双引号会导致性能不佳。    

PHP引号使用原则     
1.字符串的值用引号    
2.PHP中尽量用单引号,HTML代码全部用双引号    
3.在包含变量的时候,用双引号可以简化操作    
4.复杂的情况下用大括号包起来    
PHP引号还有一个用处就是，有的时候需要用php生成文本文件，换行符\n需要用双引号才能好使，单引号则会直接把\n当成字符输出。   

在JavaScript中 单引号 和双引号没有区别，只要成对使用就行。   
我在JavaScript 中使用单引号大多是因为 Javascript 和 HTML 打交道比较多，输出 HTML 片段的时候不需要转义 HTML 中属性的引号。    

### 用最少代码写一个求3值最大值的函数
```php
Function max($a ,$b ,$c){
  Return $a>$b ?($a>$c?$a:$c):($b>$c?$b:$c);
}
```

### ip怎么存数据库比较好
保存成整型
ip2long    long2ip   
存字符串 char 定长更好，检索的时候还能更直观

### 类型运算符，判断一个变量是否属于某个类
```php
class MyClass
{
}
class NotMyClass
{
}
$a = new MyClass;
var_dump($a instanceof MyClass);
var_dump($a instanceof NotMyClass);
以上例程会输出：

bool(true)
bool(false)
```

### 数组运算符
```php
$a + $b	联合	$a 和 $b 的联合。
$a == $b	相等	如果 $a 和 $b 具有相同的键／值对则为 TRUE。
$a === $b	全等	如果 $a 和 $b 具有相同的键／值对并且顺序和类型都相同则为 TRUE。
$a != $b	不等	如果 $a 不等于 $b 则为 TRUE。
$a <> $b	不等	如果 $a 不等于 $b 则为 TRUE。
$a !== $b	不全等	如果 $a 不全等于 $b 则为 TRUE。

$a = array("a" => "apple", "b" => "banana");
$b = array("a" => "pear", "b" => "strawberry", "c" => "cherry");

$c = $a + $b; // Union of $a and $b
echo "Union of \$a and \$b: \n";
var_dump($c);

$c = $b + $a; // Union of $b and $a
echo "Union of \$b and \$a: \n";
var_dump($c);

$a += $b; // Union of $a += $b is $a and $b
echo "Union of \$a += \$b: \n";
var_dump($a);
```

###  $a = in_array('01', array('1')) == var_dump('01' == 1);
$a的值
//$a true

###  数组键名单引号，双引号，没有引号的区别
第一种：$array['key']此单引号键值模式可以直接被解析为一个数组即$array   
第二种：$array["key"]此双引号键值模式，先执行的是"key",判断是否有定义的PHP变量存在，在解析为数组即$array   
第三种：$array[key]此为无单双引号键值模式，会先分析局部作用于是否有key键值定义的常量存在，即使用define('key','val')，然后解析数组即$array   

###  php常用命令

|  命令 |  说明 |
| ------------ | ------------ |
|  php -m | 显示编译到内核下的模块  |
|  php -v | 显示 php版本号  |
|  php --ini | 显示配置文件名位置  |
|  php -h | 显示有哪些命令行命令  |
|  php --info | 查看类/函数/扩展信息,和web服务器上php 使用phpinfo()一样  |
|  php --rf <name>| 显示关于函数的信息  |
|  php --rc <name> |  显示关于扩展的信息 |
|  php --ri <name>|  显示扩展的配置信息 |
|  php --rz <name>| 显示关于zend扩展的name信息  |
|  php -S <addr>:<port>| 用内置的Web服务器运行  |
|  php -a |  作为交互式shell运行 |
|  php -e | 为调试器/分析器生成扩展信息  |
|  php -i | PHP信息  |


### php支持 global $data = array(1,2,3);这样的语法吗？如果支持它怎样执行？如果不支持，任何实现这样的语法？
不支持这种使用,要先申明的，后赋值
```php
global $data ;
$data = array(1,2,3);
//获取数据
$GLOBALS["data"] = array(1,2,3);
```

### 查看变量引用计数器
```php
$var1 = 'Hello World';
$var2 = '';

$var2 =&$var1;

debug_zval_dump($var1);
debug_zval_dump($var2);
```

### 深复制浅复制问题
```php
class zx{
    public  $r ='44444444<br>';
    public function __construct() {
    }
    public function ccccc() {
        echo $this->r;
    }
}

$rr = new zx();
//$ee = $rr;      1
//$ee =&$rr;      2
$ee = clone $rr;  //3

$ee->r ='33333<br>';

$ee->ccccc();
$rr->ccccc();
```
1和2的运行结果是  `33333<br>` `33333<br>`   
3的结果是`33333<br>` ` 44444444<br>`    
只有在使用clone的时候才是真的裂变2个内存空间，不然都是使用的同一段内存


### php 5.6，7.0静态方法调用和new调用方法性能差距
详细参考：https://www.cnblogs.com/zx-admin/p/9228142.html   
```php

class staticTest {
    public function test() {
        $i = 0;
        $i++;
    }
    public static function testStatic() {
        $i = 0;
        $i++;
    }
}

//echo memory_get_usage() . "<br>";
$start1 = microtime(true);
for ($i = 0; $i < 10000000; $i++) {
    $test = new staticTest();
    $test->test();
}
echo (microtime(true) - $start1) . "<br>";
//echo memory_get_usage() . "<br>";
$start2 = microtime(true);
for ($i = 0; $i < 10000000; $i++) {
    staticTest::testStatic();
}
echo microtime(true) - $start2 . "<br>";
//echo memory_get_usage();

php5.6
第一次
2.5889999866486
1.6800000667572
第二次
2.6199998855591
1.6879999637604

php7.0 
第一次
1.2450001239777
0.45600008964539
第二次
1.2539999485016
0.45499992370605

php7.1
第一次
1.0169999599457
0.43400001525879
第二次
1.0220000743866
0.38700008392334

php7.2
第一次
0.94099998474121
0.38700008392334
第二次
0.97200012207031
0.38899993896484
第三次
0.95099997520447
0.38699984550476

在php7以后，性能差距也不算大了，但是还是静态调用好
```

### try catch finally性能怎么样
环境windows10 php8，没开jit 和opcache   
```php
$start = microtime(true);

for ($i = 0; $i < 50000; $i++) {
    echo 'exception1';
}

echo '<br>' . __LINE__ . "行，执行的时间为" . (microtime(true) - $start) . " seconds<br>";
/*
 * 9行，执行的时间为0.0081369876861572 seconds
 * 9行，执行的时间为0.015490055084229 seconds
 * 9行，执行的时间为0.016555070877075 seconds
 * 9行，执行的时间为0.01918888092041 seconds
 */

for ($i = 0; $i < 50000; $i++) {
    try {
        throw new Exception("exception2");
    } catch (Exception $e) {
        echo $e->getMessage();
    }
}

echo '<br>' . __LINE__ . "行，执行的时间为" . (microtime(true) - $start) . " seconds<br>";
/*
 * 26行，执行的时间为0.044734001159668 seconds
 * 26行，执行的时间为0.051358938217163 seconds
 * 26行，执行的时间为0.04113507270813 seconds
 * 26行，执行的时间为0.049375057220459 seconds
 * 26行，执行的时间为0.038452863693237 seconds
 */
for ($i = 0; $i < 50000; $i++) {
    try {
        throw new Exception("exception2");
    } catch (Exception $e) {
//        echo $e->getMessage();
    }
}
echo '<br>' . __LINE__ . "行，执行的时间为" . (microtime(true) - $start) . " seconds<br>";
/*
 * 44行，执行的时间为0.019383192062378 seconds
 * 44行，执行的时间为0.01354193687439 seconds
 * 44行，执行的时间为0.018233060836792 seconds
 * 44行，执行的时间为0.021934032440186 seconds
 * 44行，执行的时间为0.016831874847412 seconds
 */

for ($i = 0; $i < 50000; $i++) {
    try {
        echo 'exception3';
    } catch (Exception $e) {
        echo $e->getMessage();
    }
}
echo '<br>' . __LINE__ . "行，执行的时间为" . (microtime(true) - $start) . " seconds<br>";
/*
 * 62行，执行的时间为0.023373126983643 seconds
 * 62行，执行的时间为0.014019012451172 seconds
 * 62行，执行的时间为0.019998073577881 seconds
 * 62行，执行的时间为0.012282848358154 seconds
 * 62行，执行的时间为0.021692991256714 seconds
 */
for ($i = 0; $i < 50000; $i++) {
    try {
        throw new Exception("exception2");
    } catch (Exception $e) {
        echo $e->getMessage();
    } finally {
        echo "exception5";
    }
}
echo '<br>' . __LINE__ . "行，执行的时间为" . (microtime(true) - $start) . " seconds<br>";
/*
 * 82行，执行的时间为0.05253005027771 seconds
 * 82行，执行的时间为0.056346893310547 seconds
 * 82行，执行的时间为0.048244953155518 seconds
 * 82行，执行的时间为0.062366962432861 seconds
 * 82行，执行的时间为0.067360877990723 seconds
 */
```
结论：
执行五万次，使用try catch的性能确实不如直接输出，时间消耗是直接输出的大概2倍到2.5倍，但是注意是连续执行五万次，单次执行基本毫无性能损耗，如果你追求极致高性能，可以尝试自己在异常发生前自己返回   

不使用try catch，但是普通项目直接使用是完全没问题的   

但是finally 会比 try catch额外在多消耗一点性能

### crontab和php脚本不一致导致权限问题
```shell
SHELL=/bin/bash
PATH=/sbin:/bin:/usr/sbin:/usr/bin
MAILTO=root
HOME=/

# For details see man 4 crontabs

# Example of job definition:
# .---------------- minute (0 - 59)
# |  .------------- hour (0 - 23)
# |  |  .---------- day of month (1 - 31)
# |  |  |  .------- month (1 - 12) OR jan,feb,mar,apr ...
# |  |  |  |  .---- day of week (0 - 6) (Sunday=0 or 7) OR sun,mon,tue,wed,thu,fri,sat
# |  |  |  |  |
# *  *  *  *  * user-name command to be executed

执行计划任务容易遇到的问题，比如用户权限不够，执行脚本的用户权限，和执行业务逻辑的权限不一致，导致文件不可读写等等请一定要弄清楚之后再弄，不让无穷无尽的麻烦

例如添加一个新的或编辑已有的，使用：
crontab -e
注意，这里是这样设置是你当前的登陆用户设置的，如果是你root，设置就是root用户跑这个计划任务，注意！
如果你需要指定用户
crontab -e -u 用户名

比如你要给你的php用户www或者nobody  名字是举例，通常这些用户都是nologin的不能登陆系统的用户
其他选项

-e：编辑该用户的计时器设置；
-l：列出该用户的计时器设置；
-r：删除该用户的计时器设置；
-u <用户名称>：指定要设定计时器的用户名称。
```
执行时间的规则
```
minute   hour   day   month   week   command     顺序：分 时 日 月 周
其中：

minute： 表示分钟，可以是从0到59之间的任何整数。
hour：表示小时，可以是从0到23之间的任何整数。
day：表示日期，可以是从1到31之间的任何整数。
month：表示月份，可以是从1到12之间的任何整数。
week：表示星期几，可以是从0到7之间的任何整数，这里的0或7代表星期日。
command：要执行的命令，可以是系统命令，也可以是自己编写的脚本文件。
在以上各个字段中，还可以使用以下特殊字符：

星号（*）：代表所有可能的值，例如month字段如果是星号，则表示在满足其它字段的制约条件后每月都执行该命令操作。
逗号（,）：可以用逗号隔开的值指定一个列表范围，例如，“1,2,5,7,8,9”
中杠（-）：可以用整数之间的中杠表示一个整数范围，例如“2-6”表示“2,3,4,5,6”
正斜线（/）：可以用正斜线指定时间的间隔频率，例如“0-23/2”表示每两小时执行一次。同时正斜线可以和星号一起使用，例如*/10，如果用在minute字段，表示每十分钟执行一次
```
laravel的计划任务脚本添加
```
SHELL=/bin/bash
PATH=/sbin:/bin:/usr/sbin:/usr/bin
MAILTO=root
HOME=/

* * * * * /usr/bin/php /usr/local/nginx/html/artisan schedule:run >> /dev/null 2>&1

如果你是用当前用户root添加的时候，在使用log日志函数的时候就会出现root修改了storage下面logs日志的权限，导致日志文件不可写，所以蛋疼了

正确的做法是
crontab -e -u www

或者
* * * * * sudo -u www /usr/local/php/bin/php /wwwroot/weixin/artisan schedule:run >> /data/log/weixin.log
```

###  接口和抽象类的区别
1.接口是通过 interface 关键字来定义的, 抽象类是通过abstract关键字来定义的。  
2.对接口的使用方式是通过关键字implements来实现的，而对于抽象类的操作是使用类继承的关键字extends实现的，使用时要特别注意。   
3.接口没有成员属性，抽象类有成员属性,但是可以声明类常量，抽象类可以写普通方法,抽象方法和接口一样不能有方法体，只能有方法名,接口方法只能是public function定义而且不能有方法体。   
4.接口没有构造函数，抽象类可以有构造函数   
5.接口中的方法都是public类型，而抽象类中的方法可以使用private、protected或public来修饰。   
6.一个类可以同时实现多个接口，但是只能实现一个抽象类。   

### 封装、继承和多态
封装的概念

广义的封装：类和函数的定义过程本身就是封装的体现，封装，可以理解成打包，然后隐藏对象的属性和实现细节，仅对外访问接口

狭义的封装：类中一些不希望被外界直接访问的属性和特征，不对外公开，隐藏细节。

封装其实就是属性私有化。封装的好处：可以提高数据的安全性

继承   

子类可以继承父类的所有成员变量和成员方法，包括构造方法。当子类被创建时， PHP 会先在子类中查找构造方法。如果子类中有自己的构造方法，则PHP会先调用子类中的方法。如果子类中没有自己的构造方法，则 PHP会调用父类中的构造方法，这就是继承。  

继承(Inheritance)是OOP 中最为重要的特性与概念。父类拥有其子类的公共属性和方法。子类除了拥有父类具有的公共属性和方法外，还拥有自己独有的属性和方法。  

PHP 使用关键字 extends 来确认子类和父类，实现子类对父类的继承

多态  
多态性是指同一操作作用于不同类的实例，将产生不同的执行结果，即不同类的对象收到相同的消息时，得到不同的结果。  
多态就像有一个成员方法从广州去北京，这时候有人做开汽车去，有人做高铁去，也有人做飞机去。虽然是同一个成员方法，但是却产生了不同的形态，这就是多态。


### 写一段代码，实现php内部的通知机制，如当一个类的属性发生变化时，另外一个类就可以收到通知。
考察观察者模式   
观察者模式是一种行为设计模式，它定义了一种订阅机制，让一个或多个对象（观察者）自动被通知并更新，当被观察对象（主题）的状态发生改变时。这种模式非常适合在一个对象的状态变化需要影响其他对象时使用。

观察者模式包含三个角色：

主题（Subject）：它是被观察的对象，它维护着一个观察者集合，并提供了添加、删除和通知观察者的接口。  
观察者（Observer）：它定义了一个更新接口，当被观察对象发生改变时会被调用。  
具体观察者（Concrete Observer）：它实现了观察者接口，并存储了一些状态，当被观察对象发生改变时，它会被通知，并更新自己的状态。 转存失败重新上传取消   

```php
<?php
/**
 * 根据 登录次数 和 推送URL 进行观察,
 * 定义user类，实现SplSubject接口
 */
class User implements SplSubject {
    public $login_count; //登录次数
    public $push_url; //推送的URL
    protected $observers; //储存被观察的对象
 
    public function __construct($login_count, $push_url) {
        $this->login_count = $login_count;
        $this->push_url = $push_url;
        $this->observers = new SplObjectStorage();
    }
    /**
     * 登录操作
     */
    public function login() {
        //todo 登录的具体逻辑实现...
 
        //登录后，触发通知
        $this->notify();
    }
    /**
     * 观察
     */
    public function attach(SPLObserver $observer) {
        $this->observers->attach($observer);
    }
    /**
     * 取消观察
     */
    public function detach(SPLObserver $observer) {
        $this->observers->detach($observer);
    }
    /**
     * 通知
     */
    public function notify() {
        $this->observers->rewind();
        //循环获取储存的对象
        while ($this->observers->valid()) {
            $observer = $this->observers->current();
            $observer->update($this);
            $this->observers->next();
        }
    }
}
/**
 * 假设现在有个 "安全模块" 要来观察, 设定登录次数小于3属于正常操作,否则属于异常操作
 */
class Security implements SPLObserver {
    public function update(SplSubject $subject) {
        if ($subject->login_count < 3) {
            echo '当前第' . $subject->login_count . '次登录,正常操作.';
        } else {
            echo '当前第' . $subject->login_count . '次登录,出现异常!';
        }
        echo PHP_EOL;
    }
}
 
/**
 * 假设现在又有个 "推送模块" 要来观察,登录成功后给xxx接口推送一条记录
 */
class Push implements SPLObserver {
    public function update(SplSubject $subject) {
        echo "给 {$subject->push_url} 推送登录数据";
        echo PHP_EOL;
    }
}
//实施观察, 实例化User
$user = new User(1, 'www.xxx.com');
//安全模块 的观察
$user->attach(new Security());
//推送模块 的观察
$user->attach(new Push());
//执行登录操作
$user->login();
/*
当前第1次登录,正常操作.
给 www.xxx.com 推送登录数据
*/
```

###  简述基于角色的访问控制（RBAC）原理
后台权限设计基本功   
RBAC（Role-Based Access Control）基于角色的访问控制。这是从传统的权限模型基础上，改进而来并且相当成熟的权限模型。   
这里强调三个要素：用户、角色、权限。用户与角色是多对多关系，角色与权限是多对多关系。

传统模型中无角色概念，直接为用户赋上权限，一是导致配置权限相当麻烦，二来无法快速为多个用户批量删除权限。用户—角色—权限多对多的关系，解决了这些问题。  

关键元素：  
用户：成功认证并登录系统的操作员（主体：who）   
权限：访问资源的许可（how）    
角色：权限的集合体   
资源：引入这第四个概念，包括系统菜单、页面、按钮等（what）    

主体（who）如何通过权限（how）访问资源(what resource)。    

权限是用来访问资源的，为用户赋予权限，则可访问资源；在权限基础上，将权限打包为一个权限集合—角色，如财务经理角色，则为用户赋上财务经理角色，用户可访问财务经理角色下的资源集合。

###  如何处理多服务器共享session?
方案1：分布式的应用，共享一个应用的目录，一般php框架默认支持多种存储模式，laravel举例：   
Session driver 的配置预设了每个请求存储 Session 数据的位置。Laravel 自带了几个不错而且开箱即用的驱动：   
file - 将 Session 存储在 storage/framework/sessions 中。   
cookie - Sessions 被存储在安全加密的 cookie 中。   
database - Sessions 被存储在关系型数据库中。    
memcached / redis - Sessions 被存储在基于高速缓存的存储系统中。   
array - Sessions 存储在 PHP 数组中，但不会被持久化    

这里就是指定同一个 `'files' => storage_path('framework/sessions')`，分布式应用挂在同一个目录，类似 NFS 共享指定目录

方案2：共享集群的memcached，redis集群，也可以通过 mysql来存储

方案3：nginx配置ip_hash
```
upstream llpservers{
	ip_hash;
	server 192.168.79.111:8081;
	server 192.168.79.111:8080;
}
```
方案4：客户端cookie保存，这种不太推荐，对前端要求过高


### 向PHP传入参数的三种方法。
这个问题比较粗，所以有两个方向的答案

#### 向php脚本传递参数
1，通过外部传参数传参，使用$argv or $argc参数接收
```php
php index.php 111 222

print_r($argv)
```
2，通过流传值
```php
file_get_contents('php://output')

file_get_contents('php://input')
```
3，通过用户输入
```php
$username = trim(fgets(STDIN));
echo $username."\n";
```
4，通过进程的信号，或者进程共享变量   
以下代码只支持linux
```php
//创建共享内存区域
$shm_key = ftok(__FILE__, 'a');
$shm_id = shm_attach($shm_key, 1024, 0755);

//var_dump($shm_id);die(); resource(4) of type (sysvshm)
const SHARE_KEY = 1;
$child_list = [];

//加入信号量
$sem_id = ftok(__FILE__, 'b');
$signal = sem_get($sem_id);

//$signal resource(5) of type (sysvsem)


for ($i = 0; $i < 3; $i++) {
    $pid = pcntl_fork();
    if ($pid == -1) {
        exit("Fork fail!" . PHP_EOL);
    } elseif ($pid == 0) {
        //获取信号量
        sem_acquire($signal);
        if (shm_has_var($shm_id, SHARE_KEY)) {
            $count = shm_get_var($shm_id, SHARE_KEY);
            $count++;
            //模拟业务处理
            $sec = rand(1, 3);
            sleep($sec);
            shm_put_var($shm_id, SHARE_KEY, $count);
        } else {
            $count = 0;
            $sec = rand(1, 3);
            sleep($sec);
            shm_put_var($shm_id, SHARE_KEY, $count);
        }

        echo "child process:  " . getmypid() . " is writing! now count is: $count " . PHP_EOL;

        //释放信号量
        sem_release($signal);
        exit("child process" . getmypid() . "end" . PHP_EOL);
    } else {
        $child_list[] = $pid;
    }
}

while (count($child_list) > 0) {
    foreach ($child_list as $key => $pid) {
        $status = pcntl_waitpid($pid, $status);
        if ($status > 0 || $status == -1) {
            unset($child_list[$key]);
        }
    }
    sleep(1);
}

$count = shm_get_var($shm_id, SHARE_KEY);
echo "  $count   " . PHP_EOL;

//销毁信号量
sem_remove($signal);

shm_remove($shm_id);
shm_detach($shm_id);
```

#### php函数传递参数   
1，值传递
```php
function swap($a, $b){
}
```
2，引用传递
```php
function swap(&$a, &$b){
}
```
3，默认参数
```php
function swap(int $a =1, string $b ='aaaa'){
}
```
4，可变长度参数
```php
function swap(...$arr){
        print_r($arr);
    }
```




