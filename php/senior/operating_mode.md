
### php运行模式的比较 cgi fast-cgi  cli web模块模式 多线程
参考博客地址：http://www.cnblogs.com/zx-admin/p/4082992.html  
http://www.cnblogs.com/zx-admin/p/5564984.html  

   
###  ts 和 nts的区别   
在说明多线程的题前，需要弄清楚以下几个问题  
 Thread Safe和NoneThread Safe   
先说windows的，在php官网，在windows区域有在文件下在有   
http://windows.php.net/download#php-7.0   
文件名有很明显区分   
VC14 x86 Non Thread Safe (2016-May-25 23:02:14)   
VC14 x86 Thread Safe (2016-May-25 23:02:14)   

VC6与VC9的区别：  
VC6版本是使用Visual Studio 6编译器编译的，如果你的PHP是用Apache来架设的，那你就选择VC6版本。   
VC9版本是使用Visual Studio 2008编译器编译的，如果你的PHP是用IIS来架设的，那你就选择 VC9版本。  
VC9版本是针对IIS服务器的版本，没有对APACHE的支持，而VC6版本对IIS和apache都提供了支持  

Windows版的PHP从版本5.2.1开始有Thread Safe和NoneThread Safe之分。    
先从字面意思上理解，Thread Safe是线程安全，执行时会进行线程（Thread）安全检查，以防止有新要求就启动新线程的CGI执行方式而耗尽系统资源。Non Thread Safe是非线程安全，在执行时不进行线程（Thread）安全检查。     
Linux上的PHP同样有NTS和TS版本的区别,默认是NTS版本,configure时加上   --enable-maintainer-zts则编译为TS版本.
什么时候需要TS版本呢?   
比如你要使用pthreads这个多线程的PECL扩展时,或者PHP以MOD_PHP嵌入多线程运行下的Apache,比如Apache在Linux上提供的Event MPM就是一个多进程多线程的工作模型,Windows上Apache采用的WinNT MPM也是一个多线程模型,这时都需要TS版本的PHP.     
而如果以PHP-FPM(比如搭配Nginx或者Apache的mod_fastcgi)或者PHP-CGI(比如搭配Apache的mod_fcgid或者Win上的IIS)来运行PHP,则一般都不需要TS线程安全版本的PHP.这个在之前博客也说过     

###  运行模式 
1）CGI（通用网关接口 / Common Gateway Interface）  
2）FastCGI（常驻型CGI / Long-Live CGI）  
3）CLI（命令行运行 / Command Line Interface）  
4）Web模块模式（Apache等Web服务器运行的模式）  
5）ISAPI（Internet Server Application Program Interface）  

备注：在PHP5.3以后，PHP不再有ISAPI模式，安装后也不再有php5isapi.dll这个文件。要在IIS6上使用高版本PHP，必须安装FastCGI 扩展，然后使IIS6支持FastCGI。  
为什么要说运行模式呢？因为在有些扩展并发的时候，有些扩展只能在cli下运行，其实不是

### php多线程
目前常用的扩展有pcnlt，POSIX ，pthreads，这三个比较多，但是与其说是多线程其实多进程，在并发的时候会巨急消耗内存所以用的时候，请注意，比如pcnlt  

真的多线程只有pthreads，但是本人没有确认过，参看 `http://zyan.cc/pthreads/`，因为我现在的测试环境是nts的，所有测试就必须重新在做一个新环境所以来不及测试，后续更新测试结果，还有一个问题就是php-fpm去管理php的内存带来的php并发效果不错，但是php-fpm会有一个坏处就是执行完之后，不会主动把内存还给系统而是吧资源依然控制在php-fpm，所以为什么php第一次运行慢，第二次速度就上来了，这个就带来一个问题关于php-fpm分配内存的选择   

dm有三种分配方式dynamic ，static，demand
光这个调优就得一片文章来讲，所以pcnlt在服务器正式环境使用 最好是吧内存弄大一些，而且并发数也不要多   
不然很容易内存消耗过多，导致错误，这里还有一个地方值得注意的是，当php以静态模块在apache下运行的时候内存消耗是怎么样的，会及时还给系统吗？，和php-fpm管理内存对比也是值得注意的，这测试也是有必要去做的  

如果实际项目需要使用建议使用 workerman swoole 

1、cgi (Common Gateway Interface)  
CGI即通用网关接口(Common Gateway Interface)，它是一段程序, 通俗的讲CGI就象是一座桥，把网页和WEB服务器中的执行程序连接起来，它把HTML接收的指令传递给服务器的执行程序，再把服务器执行程序的结果返还给HTML页。CGI 的跨平台性能极佳，几乎可以在任何操作系统上实现。 CGI已经是比较老的模式了，这几年都很少用了。   

每有一个用户请求，都会先要创建cgi的子进程，然后处理请求，处理完后结束这个子进程，这就是fork-and-execute模式。 当用户请求数量非常多时，会大量挤占系统的资源如内存，CPU时间等，造成效能低下。所以用cgi方式的服务器有多少连接请求就会有多少cgi子进程，子进程反复加载是cgi性能低下的主要原因。   

如果不想把 PHP 嵌入到服务器端软件（如 Apache）作为一个模块安装的话，可以选择以 CGI 的模式安装。或者把 PHP 用于不同的 CGI 封装以便为代码创建安全的 chroot 和 setuid 环境。这样每个客户机请求一个php文件，Web服务器就调用php.exe（win下是php.exe,linux是php）去解释这个文件，然后再把解释的结果以网页的形式返回给客户机。 这种安装方式通常会把 PHP 的可执行文件安装到 web 服务器的 cgi-bin 目录。CERT 建议书 CA-96.11 建议不要把任何的解释器放到 cgi-bin 目录。  

这种方式的好处是把web server和具体的程序处理独立开来，结构清晰，可控性强，同时缺点就是如果在高访问需求的情况下，cgi的进程fork就会成为很大的服务器负担，想 象一下数百个并发请求导致服务器fork出数百个进程就明白了。这也是为什么cgi一直背负性能低下，高资源消耗的恶名的原因。      

CGI模式安装：

CGI已经是比较老的模式了，这几年都很少用了,所以我们只是为了测试。   
安装CGI模式需要注释掉    
LoadModule php5_module modules/libphp5.so 这行。如果不注释这行会一直走到handler模式。也就是模块模式。  
然后在httpd.conf增加action：   
Action application/x-httpd-php /cgi-bin/   
如果在/cgi-bin/目录找不到php-cgi.可自行从php的bin里面cp一个。   
然后重启apache,再打开测试页面发现Server API变成：CGI/FastCGI。说明成功切换为cgi模式。   

问题： 

(1). 如果cgi程序放在/usr/local/httpd/cgi-bin/里无法执行，遇到403或500错误的话
打开apache错误日志 有如下提示： Permission denied: exec of
可以检查cgi程序的属性，按Linux contexts文件 里定义的，/usr/local/httpd/cgi-bin/里必须是httpd_sys_script_exec_t 属性。   
通过ls -Z查看  
如果不是则通过如下命令更改：     chcon -t httpd_sys_script_exec_t /var/www/cgi-bin/*.cgi     
如果是虚拟主机里的cgi，则参考问题2使之能正常使用普通的功能后，再通过chcon设置cgi文件的context为httpd_sys_script_exec_t即可。chcon -R -t httpd_sys_script_exec_t cgi-bin/

(2). apache错误提示：.... malformed header from script. Bad header=
根据提示说明有header有问题，查看文件输出的第一句话是什么，应该类似于如下     
Content-type: text/plain; charset=iso-8859-1\n\n     
或者Content-type:text/html\n\n   
注意：声明好Content-type后要输出两个空行。  

(3). apache错误提示： Exec format error
脚本解释器设置错误。脚本第一行应该以'#!解释器路径'的形式, 填写脚本解释器的路径，如果是PERL程序，常见的路径为:  

```
#!/usr/bin/perl 或 #!/usr/local/bin/perl 
```          
如果是PHP程序，不需要填写解释器路径，系统会自动找到PHP。

2、fast-cgi模式   
fast-cgi 是cgi的升级版本，FastCGI 像是一个常驻 (long-live) 型的 CGI，它可以一直执行着，只要激活后，不会每次都要花费时间去 fork 一次 (这是 CGI 最为人诟病的 fork-and-execute 模式)。    
FastCGI的工作原理是：  

(1)、Web Server启动时载入FastCGI进程管理器【PHP的FastCGI进程管理器是PHP-FPM(php-FastCGI Process Manager)】（IIS ISAPI或Apache Module);  

(2)、FastCGI进程管理器自身初始化，启动多个CGI解释器进程 (在任务管理器中可见多个php-cgi.exe)并等待来自Web Server的连接。   

(3)、当客户端请求到达Web Server时，FastCGI进程管理器选择并连接到一个CGI解释器。Web server将CGI环境变量和标准输入发送到FastCGI子进程php-cgi。   

(4)、FastCGI子进程完成处理后将标准输出和错误信息从同一连接返回Web Server。当FastCGI子进程关闭连接时，请求便告处理完成。FastCGI子进程接着等待并处理来自FastCGI进程管理器（运行在 WebServer中）的下一个连接。在正常的CGI模式中，php-cgi.exe在此便退出了。   

在CGI模式中，你可以想象 CGI通常有多慢。每一个Web请求PHP都必须重新解析php.ini、重新载入全部dll扩展并重初始化全部数据结构。使用FastCGI，所有这些都只在进程启动时发生一次。一个额外的好处是，持续数据库连接(Persistent database connection)可以工作。  

Fastcgi的优点：  
1）从稳定性上看, fastcgi是以独立的进程池运行来cgi,单独一个进程死掉,系统可以很轻易的丢弃,然后重新分 配新的进程来运行逻辑.   
2）从安全性上看,Fastcgi支持分布式运算. fastcgi和宿主的server完全独立, fastcgi怎么down也不会把server搞垮.   
3）从性能上看, fastcgi把动态逻辑的处理从server中分离出来, 大负荷的IO处理还是留给宿主server, 这样宿主server可以一心一意作IO,对于一个普通的动态网页来说, 逻辑处理可能只有一小部分, 大量的图片等静态   
FastCGI缺点：说完了好处，也来说说缺点。从我的实际使用来看，用FastCGI模式更适合生产环境的服务器。但对于开发用机器来说就不太合适。因为当使用 Zend Studio调试程序时，由于 FastCGI会认为 PHP进程超时，从而在页面返回 500错误。这一点让人非常恼火，所以我在开发机器上还是换回了 ISAPI模式。  

3、cli模式
cli是php的命令行运行模式，大家经常会使用它，但是可能并没有注意到（例如：我们在linux下经常使用 "php -m"查找PHP安装了那些扩展就是PHP命令行运行模式；有兴趣的同学可以输入php -h去深入研究该运行模式）

4、模块模式
模块模式是以mod_php5模块的形式集成，此时mod_php5模块的作用是接收Apache传递过来的PHP文件请求，并处理这些请求，然后将处理后的结果返回给Apache。如果我们在Apache启动前在其配置文件中配置好了PHP模块（mod_php5）， PHP模块通过注册apache2的ap_hook_post_config挂钩，在Apache启动的时候启动此模块以接受PHP文件的请求。  

除了这种启动时的加载方式，Apache的模块可以在运行的时候动态装载，这意味着对服务器可以进行功能扩展而不需要重新对源代码进行编译，甚至根本不需要停止服务器。我们所需要做的仅仅是给服务器发送信号HUP或者AP_SIG_GRACEFUL通知服务器重新载入模块。但是在动态加载之前，我们需要将模块编译成为动态链接库。此时的动态加载就是加载动态链接库。 Apache中对动态链接库的处理是通过模块mod_so来完成的，因此mod_so模块不能被动态加载，它只能被静态编译进Apache的核心。这意味着它是随着Apache一起启动的。  

Apache是如何加载模块的呢？我们以前面提到的mod_php5模块为例。首先我们需要在Apache的配置文件httpd.conf中添加一行：
该运行模式是我们以前在windows环境下使用apache服务器经常使用的，而在模块化(DLL)中，PHP是与Web服务器一起启动并运行的。（是apache在CGI的基础上进行的一种扩展，加快PHP的运行效率）

LoadModule php5_module modules/mod_php5.so   

这里我们使用了LoadModule命令，该命令的第一个参数是模块的名称，名称可以在模块实现的源码中找到。第二个选项是该模块所处的路径。如果需要在服务器运行时加载模块，可以通过发送信号HUP或者AP_SIG_GRACEFUL给服务器，一旦接受到该信号，Apache将重新装载模块，而不需要重新启动服务器。   

5、php 在nginx 中运行模式(nginx+PHP-FPM )
使用FastCGI方式现在常见的有两种stack：ligthttpd+spawn-fcgi;另外一种是nginx+PHP-FPM(也可以用spawn-fcgi)。

A、如上面所说该两种结构都采用FastCGI对PHP支持，因此HTTPServer完全解放出来，可以更好地进行响应和并发处理。因此lighttpd和nginx都有small, but powerful和efficient的美誉。

B、该两者还可以分出一个好坏来，spawn-fcgi由于是lighttpd的一部分，因此安装了lighttpd一般就会使用spawn-fcgi对php支持，但是目前有用户说ligttpd的spwan-fcgi在高并发访问的时候，会出现上面说的内存泄漏甚至自动重启fastcgi。即：PHP脚本处理器当机，这个时候如果用户访问的话，可能就会出现白页(即PHP不能被解析或者出错)。

另一个：首先nginx不像lighttpd本身含带了fastcgi(spawn-fcgi)，因此它完全是轻量级的，必须借助第三方的FastCGI处理器才可以对PHP进行解析，因此其实这样看来nginx是非常灵活的，它可以和任何第三方提供解析的处理器实现连接从而实现对PHP的解析(在nginx.conf中很容易设置)。nginx可以使用spwan-fcgi(需要一同安装lighttpd，但是需要为nginx避开端口，一些较早的blog有这方面安装的教程)，但是由于spawn-fcgi具有上面所述的用户逐渐发现的缺陷，现在慢慢减少使用nginx+spawn-fcgi组合了。

C、由于spawn-fcgi的缺陷，现在出现了新的第三方(目前还是，听说正在努力不久将来加入到PHP core中)的PHP的FastCGI处理器，叫做PHP-FPM(具体可以google)。它和spawn-fcgi比较起来有如下优点：

由于它是作为PHP的patch补丁来开发的，安装的时候需要和php源码一起编译，也就是说编译到php core中了，因此在性能方面要优秀一些；

同时它在处理高并发方面也优于spawn-fcgi，至少不会自动重启fastcgi处理器。具体采用的算法和设计可以google了解。

因此，如上所说由于nginx的轻量和灵活性，因此目前性能优越，越来越多人逐渐使用这个组合：nginx+PHP/PHP-FPM

总结：
目前在HTTPServer这块基本可以看到有三种stack比较流行：  
（1）Apache+mod_php5   
（2）lighttp+spawn-fcgi  
（3）nginx+PHP-FPM  
 三者后两者性能可能稍优，但是Apache由于有丰富的模块和功能，目前来说仍旧是老大。有人测试nginx+PHP-FPM在高并发情况下可能会达到Apache+mod_php5的5~10倍，现在nginx+PHP-FPM使用的人越来越多。  

