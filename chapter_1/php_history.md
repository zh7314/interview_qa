## PHP的历史

* PHP历史博物馆 https://museum.php.net/ 这里有PHP1到PHP8的所有源代码

### PHP的历史发展
#### PHP/FI  

PHP 继承自一个老的工程，名叫 PHP/FI。PHP/FI 在 1995 年由 Rasmus Lerdorf 创建，最初只是一套简单的 Perl 脚本，用来跟踪访问他主页的人们的信息。它给这一套脚本取名为“Personal Home Page Tools”。随着更多功能需求的增加，Rasmus 写了一个更大的 C 语言的实现，它可以访问数据库，可以让用户开发简单的动态 Web 程序。Rasmus » 发布了 PHP/FI 的源代码，以便每个人都可以使用它，同时大家也可以修正它的 Bug 并且改进它的源代码。

PHP/FI，一个专为个人主页／表单提供解释程序的程序，已经包含了今天 PHP 的一些基本功能。它有着 Perl 样式的变量，自动解释表单变量，并可以嵌入 HTML。语法本身与 Perl 很相似，但是它很有限，很简单，还稍微有些不协调。

到1997年，PHP/FI 2.0，也就是它的 C 语言实现的第二版在全世界已经有几千个用户（估计）和大约 50,000 个域名安装，大约是 Internet 所有域名的 1%。但是那时只有几个人在为该工程撰写少量当代码，它仍然只是一个人的工程。

PHP/FI 2.0 在经历了数个 beta 版本的发布后于 1997 年 11 月发布了官方正式版本。不久，PHP 3.0 的第一个 alpha 版本的发布，PHP 从此走向了成功。

#### PHP 3
PHP 3.0 是类似于当今 PHP 语法结构的第一个版本。Andi Gutmans 和 Zeev Suraski 在为一所大学的项目中开发电子商务程序时发现 PHP/FI 2.0 功能明显不足，于是他们重写了代码。这就是 PHP 3.0。经过Andi，Rasmus 和 Zeev 一系列的努力，考虑到 PHP/FI 已存在的用户群，他们决定联合发布 PHP 3.0 作为 PHP/FI 2.0 的官方后继版本。而 PHP/FI 2.0 的进一步开发几乎终止了。

PHP 3.0 的一个最强大的功能是它的可扩展性。除了给最终用户提供数据库、协议和 API 的基础结构，它的可扩展性还吸引了大量的开发人员加入并提交新的模块。后来证实，这是 PHP 3.0 取得巨大成功的关键。PHP 3.0 中的其它关键功能包括面向对象的支持和更强大和协调的语法结构。

这个全新的语言伴随着一个新的名称发布。它从 PHP/FI 2.0 的名称中移去了暗含“本语言只限于个人使用”的部分。它被命名为简单的缩写“PHP”。这是一种递归的缩写，它的全称是——PHP: Hypertext Preprocessor。

1998 年末，PHP 的安装人数几近 10,000，有大约 100,000 个网站报告他们使用了 PHP。在 PHP 3.0 的顶峰，Internet 上 10% 的 web 服务器上都安装了它。

约九个月的公开测试后，官方于 1998 年 6 月正式发布 PHP 3.0。

#### PHP 4
1998 年的冬天，PHP 3.0 官方发布不久，Andi Gutmans 和 Zeev Suraski 开始重新编写 PHP 代码。设计目标是增强复杂程序运行时的性能和 PHP 自身代码的模块性。PHP 3.0 的新功能和广泛的第三方数据库、API的支持使得这样程序的编写成为可能，但是 PHP 3.0 没有高效处理如此复杂程序的能力。

新的被称为“Zend Engine”（这是 Zeev 和 Andi 的缩写）的引擎，成功的实现了设计目标，并在 1999 年中期首次引入 PHP。基于该引擎并结合了更多新功能的 PHP 4.0，在 PHP 3.0 发布两年后，于2000年5月发布了官方正式版本。除了更高的性能以外，PHP 4.0 还包含了其它一些关键功能，比如：支持更多的 web 服务器；HTTP Sessions 支持；输出缓冲；更安全的处理用户输入的方法；一些新的语言结构。

今天，已经有 10,000 名开发人员（估计）和几百万网站报告已安装了 PHP，占整个 Internet 域名的 20%。

PHP 的开发小组有很多优秀的开发人员，同时还有大量的优秀人才在进行 PHP 相关工程的开发工作，如 PEAR 和 PHP 文档的工程。

#### PHP 5
PHP 5 在长时间的开发及多个预发布版本后，于 2004 年 7 月发布正式版本。它的核心是 Zend 引擎 2 代，引入了新的对象模型和大量新功能，例如__autoload，pdo，mysqli，json扩展，内置服务器，**yield，可变参数，命名空间等**，其中里程碑的节点是**composer**的出现，php5总结起来的的特点就是使PHP真正意义上迈入**现代化**的开发语言

#### PHP 7
PHP7的一个很大意义在于很大程度上优化了PHP的**性能**，在变量结构，数组的性能优化，也属于PHP的一个里程碑式升级，**jit**的出现大幅度优化了PHP在计算的性能，使得PHP出现不少深度学习的算法库

#### PHP 8
PHP8的最大变化在于引入了**boost的上下文功能**，类似于swoole引入boost的携程库，但是得到了官方支持，PHP未来**异步编程**功能也趋于完善，另外一大变化就是增加了**注解**，方便了未来框架的便捷开发

#### PHP的现在
**2022年3月28日** 写作日期  

**网站服务器端编程语言的使用统计** [w3techs](https://w3techs.com/technologies/overview/programming_language)

![w3techs](./../images/chapter_one/w3techs.png)

> PHP在website服务端的占有率依然还是霸主地位

**2021年，全球开发人员使用最多的编程语言** [programming languages](https://www.statista.com/statistics/793628/worldwide-developer-survey-most-used-languages/)

![programming languages](./../images/chapter_one/programming.png)

> 从后端语言来看，使用率还行

**2021年，全球开发人员使用最多的 Web 框架** [webframeworks](https://www.statista.com/statistics/1124699/worldwide-developer-survey-most-used-frameworks-web/)

![webframeworks](./../images/chapter_one/webframeworks.png)

> 其中laravel symfony是PHP框架，在后端语言来看，占有率还是不错的

**TIOBE指数前20名** [tiobe index](https://www.tiobe.com/tiobe-index/)

![tiobe index](./../images/chapter_one/tiobe.png)

> 一般来说tiobe一般都是很多人使用这个排名来说明开发语言使用程度，但是大多数人没清楚tiobe指数的实际意义

以下是官网 https://www.tiobe.com/tiobe-index/programming-languages-definition/ 对这个排名的描述  

> TIOBE编程社区索引是编程语言受欢迎程度的指标。索引每月更新一次。评级基于全球熟练的工程师，课程和第三方供应商的数量。诸如Google，Bing，Yahoo！，Wikipedia，Amazon，YouTube和Baidu等流行的搜索引擎用于计算评分。  

重要的是要注意，TIOBE索引与最佳编程语言或大多数代码行所用的语言无关，只关注热度。
想知道tiobe排名有没有什么参考价值，就得知道tiobe是家做什么的公司？

tiobe官网产品主要有两个一个是TICS测试框架，
https://www.tiobe.com/tics/fact-sheet/

这个主要是对代码质量进行自动化测试的工具
https://www.tiobe.com/products/quality-assessment/

另一个就是代码质量品控，这个应该是人工服务，主要是一些经验丰富的老程序员做技术咨询服务这样的。

这个关于排行榜就是搜索热度，很多人用来看语言实际的应用或者活跃度排名其实是很不对的，这里的热度是指搜索引擎，一些非纯技术社区的讨论，搜索热度，注意这个不是开发社区，也不是github这类纯技术社区

比如现在python炒的很热，所以排名就很靠前，但是实际开发应用数量就是另一回事了，我周边一些搞金融的朋友说要学python，买了两本书，放在办工桌上吃灰

比如Visual Basic，是怎么排得这么靠前，我想主要可能是两个原因，
1. excel很多脚本需要vbs，
2. 一些老应用需要继续迭代，写vb的太少了，很多东西需要搜索

要说这个排名有什么实际意义吗？没有，估计是tiobe公司为了做业务吸引部分流量，做个一个营销策略而已。

其实我更建议github，或者gitee做个开发语言热度排行榜，更有参考意义。
https://oschina.gitee.io/gitee-2019-annual-report/

这个gitee，但是是年度的，已经反馈给社区，常态化编程排名，季度，或者月度
https://octoverse.github.com/
这个是github的,通过gitee github和tiobe的对比，tiobe编程语言排行榜对开发人员来说毫无参考意义

> 如果读着仔细看过gitee和github的开发语言情况，国内国外差别还是非常大