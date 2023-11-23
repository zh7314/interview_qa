 ## PHP快速入门

这里按照 [编程思想](chapter_one/thinking_in_php.md) 篇章中现代开发语言的方式快速入门PHP

* PHP主要应用方向
- [x] web方向
- [x] 运维方向
- [x] 物联网方向

* [PHP热门的web框架选择](#PHP热门的web框架选择)
   * laravel
   * symfony
   * thinkphp
* [PHP包管理工具](#PHP包管理工具)
   * composer
   * 包搜索网站 https://packagist.org/
* 运行环境
   * [windows环境](#windows环境)
   * [linux环境](#linux环境)
* [IDE选择](#IDE选择)
* [laravel创建一个demo](#laravel创建一个demo)


### PHP热门的web框架选择
目前大范围使用的PHP成熟框架，laravel symfony thinkphp，这三个web mvc框架算是第一梯队的  
* 为什么推荐这三个框架
   * laravel
   * symfony
   * thinkphp
  
> 在 [php的历史](chapter_one/php_history.md) 里面介绍了 全球开发人员使用最多的 Web 框架中
> 可以看到web后端框架中有 laravel 和symfony 都是有不错的占有率的

#### laravel 
官方仓库： https://github.com/laravel/laravel  
<kbd>fork：22.4K</kbd> <kbd>star：69.2K</kbd>  
目前来说laravel是目前库最丰富的mvc框架，但是性能不是laravel的核心，而是成熟的产品框架，多数中大型非高性能
项目基本采用laravel，国内采用率也很高，但是thinkphp的占有率也不错，laravel的扩展库非常的多  
> + 极其丰富的第三方组件 https://packagist.org/?query=laravel
> + 100个推荐的组件 https://learnku.com/laravel/t/2530/the-highest-amount-of-downloads-of-the-100-laravel-extensions-recommended

#### symfony
官方仓库： https://github.com/symfony/symfony  
<kbd>fork：8.6K</kbd> <kbd>star：26.7K</kbd>  
symfony的是借鉴java包开发概念的mvc框架，laravel thinkphp采用的symfony的包，而且laravel和symfony
很多包开发者都是两个框架的作者，框架的包为通用包


#### thinkphp
官方仓库： https://github.com/top-think/think  
<kbd>fork：1.7K</kbd> <kbd>star：7.7K</kbd>  
国内算是有一定历史的mvc的框架，目前5.0，6.0借鉴了很多laravel和symfony的设计，thinkphp和laravel很多写法
类似，但是因为成熟度较差，漏洞较多，目前不太推荐，漏洞多也有一部分可能是国内thinkphp使用度较高导致的

#### 框架安全性
现在国内流行的主流MVC web框架laravel thinkphp，国内使用更多thinkphp   
但是漏洞也远多于laravel，下面的链接仅供参考，还有QQ群分享一个漏洞文章laravel也是很少的

thinkphp  
https://search.freebuf.com/search/?search=Thinkphp#article   
大约19页

laravel   
https://search.freebuf.com/search/?search=laravel#article   
大约4页

### PHP官方下载地址
https://www.php.net/downloads

### php windows环境
对于刚入门的新手，个人不建议你手动搭建php的整个运行环境，因为真的有些麻烦，很可能开始就劝退了一部分人  
因为PHP的的环境需要 php composer nginx mysql redis等  
可以使用的一些集成环境比如：XAMPP apmserv wampserver phpstudy phpnow等  
国内的话比较推荐 phpstudy https://www.xp.cn/  界面比较简单而且是中文的  
> **注意：服务器不建议使用集成环境**

![phpstudy1](./../images/chapter_one/phpstudy1.png)

![phpstudy2](./../images/chapter_one/phpstudy2.png)

* windows 多版本共存  
> 在 c盘建立一个php文件夹  
C:\php  

建立文件 php.bat  
```shell
@"D:\phpstudy_pro\Extensions\php\php8.0.2nts\php.exe" %*
```
建立多个文件  

复制代码到下面多个文件
>php.bat  
php53.bat  
php54.bat   
php70.bat  
php72.bat  
php73.bat  
php80.bat  

文件的内容对应具体你安装php版本的位置  
最后在 系统属性-> 高级 ->环境变量 -> 系统变量
在 path里面加上  
C:\php  

这样就不需要多次去更改环境变量，只需要修改 C:\php\php.bat文件就可以了，其他版本可以在windows多个php版本

### php linux环境
后续会有详细的linux编译文档

* linux 多版本共存
一般来说服务器上会有多个版本的php，提供运行环境
```shell
bin  doc  etc  games  include  lib  lib64  libexec  nginx  php56  php73  php8  sbin  share  src
```
制作多个只需要做多个软链接即可：
```shell
ln -s /usr/local/php8/bin/php /usr/bin/php8
```

### PHP包管理工具
composer是2013年发布，2016正式发布1.0版本，PHP框架全面使用composer也是在2015年左右，这是一个PHP
跨时代的标识  

官网网站 https://getcomposer.org/ composer是支持windows也支持linux

* Composer windows安装
使用安装程序  
这是将 Composer 安装在你机器上的最简单的方法。
下载并且运行 Composer-Setup.exe，它将安装最新版本的 Composer ，并设置好系统的环境变量，
因此你可以在任何目录下直接使用 composer 命令。

手动安装  
设置系统的环境变量 PATH 并运行安装命令下载 composer.phar 文件：
```shell
C:\Users\username>cd C:\bin  
C:\bin>php -r "readfile('https://getcomposer.org/installer');" | php  
```
注意： 如果收到 readfile 错误提示，请使用 http 链接或者在 php.ini 中开启 php_openssl.dll   

在 composer.phar 同级目录下新建文件 composer.bat ：  
```
C:\bin>echo @php "%~dp0composer.phar" %*>composer.bat
```
关闭当前的命令行窗口，打开新的命令行窗口进行测试：
```
C:\Users\username>composer -V
Composer version 27d8904
```

* compsoer linux安装
  下载 Composer 的可执行文件

局部安装  
要真正获取 Composer，我们需要做两件事。首先安装 Composer （同样的，这意味着它将下载到你的项目中）：  
```
curl -sS https://getcomposer.org/installer | php
```
注意： 如果上述方法由于某些原因失败了，你还可以通过 php >下载安装器：
```
php -r "readfile('https://getcomposer.org/installer');" | php
```
这将检查一些 PHP 的设置，然后下载 composer.phar 到你的工作目录中。这是 Composer 的二进制文件。  
这是一个 PHAR 包（PHP 的归档），这是 PHP 的归档格式可以帮助用户在命令行中执行一些操作。

你可以通过 --install-dir 选项指定 Composer 的安装目录（它可以是一个绝对或相对路径）：
```
curl -sS https://getcomposer.org/installer | php -- --install-dir=bin
```
全局安装  
你可以将此文件放在任何地方。如果你把它放在系统的 PATH 目录中，你就能在全局访问它。 在类Unix系统中，
你甚至可以在使用时不加 php 前缀。

你可以执行这些命令让 composer 在你的系统中进行全局调用：
```
curl -sS https://getcomposer.org/installer | php
mv composer.phar /usr/local/bin/composer
```
注意： 如果上诉命令因为权限执行失败， 请使用 sudo 再次尝试运行 mv 那行命令。  
现在只需要运行 composer 命令就可以使用 Composer 而不需要输入 php composer.phar。  

### IDE选择 
目前比较的是的IDE有PHPstorm vscode  
PHPstorm是收费的，有一定使用门槛，硬件要求高一些，但是功能完善  
vscode免费，但是功能需要插件来支持，目前越开越多的插件开发者，硬件要求水平低一些

### 创建一个laravel框架的demo
安装好集成环境之后，以phpstudy为例创建一个php8版本的laravel demo

1. 在phpstudy里面 ”软件管理“ 安装php 8.0  nginx  mysql,基本都是自动安装 mysql默认用户密码都是root

2. 我这里默认phpstudy安装在D:盘，在“网站”选项 点击 创建网站

   ![phpstudy3](./../images/chapter_one/phpstudy3.png)

3. 在 D:\phpstudy_pro\Extensions\Nginx1.15.11\conf\vhosts\www.laravel.com_80.conf 修改成下面
```shell
server {
        listen        80;
        server_name  www.laravel.com;
        root   "D:/phpstudy_pro/WWW/www.laravel.com/public";
        location / {
           index index.php index.html;
            autoindex  off;
            try_files $uri $uri/ /index.php?$query_string;
        }
        location ~ \.php(.*)$ {
            fastcgi_pass   127.0.0.1:9007;
            fastcgi_index  index.php;
            fastcgi_split_path_info  ^((?U).+\.php)(/?.+)$;
            fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;
            fastcgi_param  PATH_INFO  $fastcgi_path_info;
            fastcgi_param  PATH_TRANSLATED  $document_root$fastcgi_path_info;
            include        fastcgi_params;
        }
}
```

4. 创建laravel demo
参考 **https://learnku.com/docs/laravel/8.x/installation/9354**

通过 Composer 创建项目
或者，你也可以在终端中运行 create-project 命令来安装 Laravel：
```shell
composer config -g repo.packagist composer https://packagist.org
使用此镜像，可能有些慢

composer create-project --prefer-dist laravel/laravel blog

如果慢使用阿里镜像
composer config -g repo.packagist composer https://mirrors.aliyun.com/composer/
```

本地开发环境  
如果你在本地安装了 PHP，并且你想使用 PHP 内置的服务器来为你的应用程序提供服务，则可以使用 Artisan 
命令 serve。  
该命令会在 http://localhost:8000 上启动开发服务器：
```shell
在根目录下执行 
composer install

查看.env是否生成APP_KEY
php artisan key:generate 

php artisan serve
```

5. 访问 http://127.0.0.1:8000/

6. 通过nginx访问应用，把执行 **php artisan serve**的窗口关掉，重启nginx服务，访问：http://www.laravel.com/

以上是创建一个基于laravel的demo
![phpstudy3](./../images/chapter_one/laravel1.png)