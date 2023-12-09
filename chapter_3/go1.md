### go中make和new区别

new:  
1. 分配内存。内存里存的值是对应类型的零值。
2. 只有一个参数。参数是分配的内存空间所存储的变量类型，Go语言里的任何类型都可以是new的参数，比如int， 数组，结构体，甚至函数类型都可以。
3. 返回的是指针。

make:  
1. 分配和初始化内存。
2. 只能用于slice, map和chan这3个类型，不能用于其它类型。如果是用于slice类型，make函数的第2个参数表示slice的长度，这个参数必须给值。
3. 返回的是原始类型，也就是slice, map和chan，不是返回指向slice, map和chan的指针。

### 进程、线程、协程区别
进程：一个具有特定功能的程序运行在一个数据集上的一次动态过程。是操作系统进行资源分配和调度的一个独立单位，是应用程序运行的载体。（QQ、微信等等）

线程：一个进程可以有多个线程，每个线程会共享父进程的资源（创建线程开销占用比进程小很多，可创建的数量也会很多），有时被称为轻量级进程（Lightwight Process,LWP)，是操作系统调度（CPU调度）执行的最小单位。

协程：一种比线程更加轻量级的存在，协程不是被操作系统内核所管理，而完全是由程序所控制（也就是在用户态执行）。这样带来的好处就是性能得到了很大的提升，不会像线程切换那样消耗资源。  

### go中channel底层是什么
什么是channel？  
chan是Go中的一种特殊类型，不同的协程可以通过channel来进行数据交互。

channel分为有缓冲区与无缓冲区两种

channel底层？  
channel是基于环形队列实现的。
```go
type hchan struct {
	qcount   uint           // 队列中的总数据
	dataqsiz uint           // 循环队列的大小
	buf      unsafe.Pointer // 指向环形队列的元素数组
	elemsize uint16
	closed   uint32
	elemtype *_type // 元素类型
	sendx    uint   // 发送指数
	recvx    uint   // 收到指数
	recvq    waitq  // 接收列表
	sendq    waitq  // 发生列表
 
	// lock protects all fields in hchan, as well as several
	// fields in sudogs blocked on this channel.
	//
	// Do not change another G's status while holding this lock
	// (in particular, do not ready a G), as this can deadlock
	// with stack shrinking.
	lock mutex
}
```

### go derfer执行顺序
1、多个defer的执行顺序为“后进先出”；

2、defer、return、返回值三者的执行逻辑应该是：return最先执行，return负责将结果写入返回值中；接着defer开始执行一些收尾工作；最后函数携带当前返回值退出。

我们知道defer后面一定要接一个函数的，所以defer的数据结构跟一般函数类似，也有栈地址、程序计数器、函数地址等等。  
与函数不同的一点是它含有一个指针，可用于指向另一个defer，每个goroutine数据结构中实际上也有一个defer指针，该指针指向一个defer的单链表，每次声明一个defer时就将defer插入到单链表表头，每次执行defer时就从单链表表头取出一个defer执行。

### go如何用两个协程交替打印出123456
协程1打印基数，协程2打印偶数，用一个channel实现  
代码如下：
```go
package main
import (
	"fmt"
	"sync"
)
//打印奇数
func PrintOddNumber(wg *sync.WaitGroup, ch chan int, num int) {
	defer wg.Done()
	for i := 0; i <= num; i++ {
		ch <- i
		if i%2 != 0 {
			fmt.Println("奇数：", i)
		}
	}
}

//打印偶数
func PrintEvenNumber(wg *sync.WaitGroup, ch chan int, num int) {
	defer wg.Done()
	for i := 1; i <= num; i++ {
		<-ch
		if i%2 == 0 {
			fmt.Println("偶数：", i)
		}
	}
}
func main() {
	wg := sync.WaitGroup{}
	ch := make(chan int)
	wg.Add(1)
	go PrintOddNumber(&wg, ch, 10)
	go PrintEvenNumber(&wg, ch, 10)
	wg.Wait()
}
结果：
奇数： 1
偶数： 2
奇数： 3
偶数： 4
奇数： 5
偶数： 6
奇数： 7
偶数： 8
奇数： 9
偶数： 10
```

### go中slice和数组的区别
1. 数组定长，定义的时候就需要确定。切片长度不定，append时会自动扩容

2. 相同大小数组可以赋值，会拷贝全部内容。slice赋值和指针一样。数组和slice之间不能相互赋值。当然slice有自己的copy函数

3. 数组也可以进行切片，返回值是一个slice，改变slice时会同步修改数组内容，相当于取得了这个数组的指针

### go中channel在你们项目中使用的场景举例

1、消息传递、消息过滤  
2、信号广播  
3、事件订阅与广播  
4、请求、响应转发  
5、任务分发  

### go中使用chan要注意什么 

1、当需要不断从channel读取数据时，最好使用for-range读取channel，这样既安全又便利，当channel关闭时，for循环会自动退出，无需主动监测channel是否关闭，可以防止读取已经关闭的channel，造成读到数据为通道所存储的数据类型的零值。 
```
例如：for x := range ch {
		//
	}
```

2、读已关闭的channel会造成零值 ，如果不确定channel，需要使用ok进行检测。
```
if v, ok := <-chan;ok{
		///
	}
```

3、select可以同时监控多个通道的情况，只处理未阻塞的case。当通道为nil时，对应的case永远为阻塞，无论读写。特殊关注：普通情况下，对nil的通道写操作是要panic的
```
select {
		case <-ch:
		//
		default:
		//
	}
```

4、使代码更易读、更易维护，防止只读协程对通道进行写数据，但通道已关闭，造成panic。

5、有缓冲通道是异步的，无缓冲通道是同步的，有缓冲通道可供多个协程同时处理，在一定程度可提高并发性。

6、使用select和time.After，看操作和定时器哪个先返回，处理先完成的，就达到了超时控制的效果
```go
func WorkWithOutTime(t time.Duration) (int, error) {
	select {
	case ret := <-Work():
		return ret, nil
	case <-time.After(t):
		return 0, errors.New("timeout")
	}
}
func Work() <-chan int {
	ch := make(chan int)
	go func() {
		//
	}()
	return ch
}
```

7、是为操作加上超时的扩展，这里的操作是channel的读或写
```go
func OnlyRead(ch chan int) {
	select {
	case <-ch:
	//
	default:
		//
	}
}
```

8、channel本质上传递的是数据的拷贝，拷贝的数据越小传输效率越高，传递结构体指针，比传递结构体更高效

### 说一下go中channel是不是线程安全的，什么情况下会变成线程不安全
Channel是Go中的一个核心类型，可以把它看成一个管道，通过它并发核心单元就可以发送或者接收数据进行通讯(communication),Channel也可以理解是一个先进先出的队列，通过管道进行通信。

Golang的Channel,发送一个数据到Channel 和 从Channel接收一个数据 都是 原子性的。而且Go的设计思想就是:不要通过共享内存来通信，而是通过通信来共享内存，前者就是传统的加锁，后者就是Channel。也就是说，设计Channel的主要目的就是在多任务间传递数据的，这当然是安全的

### 说一下map是有序的吗？如何实现有序
1、由于golang map内部存储机制是以key为hash的结构来实现，所以顺序是混乱的

2、如果希望是有顺序的，可以把 key 转移至 slice，将slice 进行排序，然后输出。
```go
var keys []string

for key := range maps {
    keys = append(keys, key)
}
sort.Strings(keys) //内值排序
 
for _, key := range keys {
    fmt.Printf("%s:%v\n", key, maps[key])
}
```

### 如下程序添加一段代码让程序不报panic异常
```go
func test() {
	//添加一段程序捕获panic异常
	
}
func main() {
	defer test()
	panic(1)
}
 
答案：
func test() {
	//添加一段程序捕获panic异常
	recover()
}
func main() {
	defer test()
	panic(1)
}
```

### 使用go语言将数组中12300045变成12345000
```go
func MobileNnm(arr []int) []int {
	arr2 := make([]int, 0)
	oneCount := 0
	for _, v := range arr {
		if v == 0 {
			oneCount++
		} else {
			arr2 = append(arr2, v)
		}
	}
	for i := 0; i < oneCount; i++ {
		arr2 = append(arr2, 0)
	}
	return arr2
}
func main() {
	//使用go语言将12300045变成12345000
	val1 := []int{1, 2, 3, 0, 0, 0, 4, 5}
	val2 := MobileNnm(val1)
	fmt.Println(val2)
}
结果：[1 2 3 4 5 0 0 0]
```

### 算法题
```go
题目：1、（（ 结果是false    
     2、（（））（） 是true   
     3、（（（）））（））是false  用go实现
 
思路：压栈找到匹配的出栈，找不到还放入栈中，直到栈为空，代表都匹配上了。
代码如下：（仅供参考）
func main() {
	//题目：1、（（ 结果是false
	//2、（（））（） true
	//3、（（（）））（））false  用go实现
	s0 := []string{"(", "("}
	fmt.Println(IsMatch(s0))//false
	s1 := []string{"(", "(", ")", ")", "(", ")"}
	fmt.Println(IsMatch(s1)) //true
	s2 := []string{"(", "(", ")", ")", "(", ")", ")"}
	fmt.Println(IsMatch(s2))//false
}
func IsMatch(str []string) bool {
	//压栈的思想
	if len(str) == 0 {
		return false
	}
	stack := NewStack()
	for _, v := range str {
		if stack.IsEmpty() {
			stack.Push(v)
		} else {
			sp := stack.Pop()
			if sp == "(" && string(v) == ")" {
				continue
			} else {
				stack.Push(sp)
				stack.Push(v)
			}
		}
	}
	if stack.IsEmpty() {
		return true
	}
	return false
}
 
type Element interface{} //可存入任何类型
type Stack struct {
	list []Element
}
 
//初始化栈
func NewStack() *Stack {
	return &Stack{
		list: make([]Element, 0),
	}
}
//判断栈是否空
func (s *Stack) IsEmpty() bool {
	if len(s.list) == 0 {
		return true
	} else {
		return false
	}
}
 
//入栈
func (s *Stack) Push(x interface{}) {
	s.list = append(s.list, x)
}
 
//出栈
func (s *Stack) Pop() Element {
	if len(s.list) <= 0 {
		fmt.Println("Stack is Empty")
		return nil
	} else {
		ret := s.list[len(s.list)-1]
		s.list = s.list[:len(s.list)-1]
		return ret
	}
}
```

### 算法题
```go
题目：上楼梯有一阶和两阶
例如3层楼梯有如下种
1  2  1
1  1  2
1    
 
n阶有多少种：
 
代码如下：（仅供参考）
func main() {
	n := Upstairs(3)
	fmt.Println(n)
}
 
var mapData = make(map[int]int, 0)
 
func Upstairs(n int) int {
	if n == 1 {
		return 1
	}
	if n == 2 {
		return 2
	}
	if _, ok := mapData[n]; !ok {
		mapData[n] = Upstairs(n-1) + Upstairs(n-2)
	}
	return mapData[n]
}
```

### 用go实现单链表的反转
```go
题目：单链表12345678910反转成10987654321
代码如下：（仅供参考）
func main() {
	//实现单链表的反转例如12345678910变成10987654321
	var head = new(ListNode)
	CreateNode(head, 10)
	PrintNode("前：", head)
	yyy := reverseList(head)
	PrintNode("后：", yyy)
}
 
type ListNode struct {
	data interface{}
	next *ListNode
}
 
func reverseList(head *ListNode) *ListNode {
	cur := head
	var pre *ListNode
	for cur != nil {
		cur.next, pre, cur = pre, cur, cur.next
	}
	return pre
}
func CreateNode(node *ListNode, max int) {
	cur := node
	for i := 1; i <= max; i++ {
		cur.next = &ListNode{}
		cur.data = i
		cur = cur.next
	}
}
 
//打印链表的方法
func PrintNode(str string, node *ListNode) {
	fmt.Print(str)
	for cur := node; cur != nil; cur = cur.next {
		if cur.data != nil {
			fmt.Print(cur.data, " ")
		}
	}
	fmt.Println()
}
结果：
前：1 2 3 4 5 6 7 8 9 10 
后：10 9 8 7 6 5 4 3 2 1 
```

### 算法题
```go
题目：
输入文件构成规则如下：
1. 每行代表一条记录，字段之间以逗号（,）分隔
2. 若字段内容包含逗号（,），则以双引号包围该字段
3. 若字段内容包含双引号（"），则以双引号包围该字段，字段内的双引号由一个变两个
请参照上面三条规则，编写一个解析程序，将解析后的记录内容按行输出，字段之间以TAB（\t）分隔，2小时内完成
示例：
    John,33,"足球,摄影",New York
    John,33,"足球,""摄影",New York
输出：
    John 33 足球,摄影 New York
    John 33 足球,"摄影 New York
 
输入：
2,John,45,"足球,摄影",New York
3,Carter Job,33,"""健身"",远足","河北,石家庄"
4,Steve,33,"大屏幕164""","DC""Home"""
5,"Jul,y",33,Football,Canada
```

```go
package main
import (
	"bufio"
	"fmt"
	"os"
	"strings"
)
 
func parseRecord(line string) string {
	var fields []string
	var inQuote bool
	var field string
 
	for i := 0; i < len(line); i++ {
		c := line[i]
 
		if c == ',' && !inQuote {
			fields = append(fields, field)
			field = ""
		} else if c == '"' {
			inQuote = !inQuote
			if i > 0 && line[i-1] == '"' {
				field += "\""
			}
		} else {
			field += string(c)
		}
	}
	fields = append(fields, field)
	return strings.Join(fields, "\t")
}
func main() {
	scanner := bufio.NewScanner(os.Stdin)
	for scanner.Scan() {
		line := scanner.Text()
		fmt.Println(parseRecord(line))
	}
	if err := scanner.Err(); err != nil {
		fmt.Fprintln(os.Stderr, "reading standard input:", err)
	}
}
```

### slice和map区别代码输出题
```go
题目一：
func main() {
	s1 := []int{1, 2, 3, 4, 5}
	changeslice(s1)
    fmt.Println(s1)//？s1的结果会变化吗？
	fmt.Println(len(s1), cap(s1))//？s1长度和容量会变化吗？
	m1 := map[int]int{1: 1, 2: 2, 3: 3, 4: 4}
	changeMap(m1)  
	fmt.Println(m1) //？m1中key等于1的值会变化吗？
    fmt.Println(len(m1))//？m1长度和容量会变化吗？
}
func changeslice(s []int) {
	s[0] = 2
	s = append(s, 7, 8, 9, 10)
}
func changeMap(m map[int]int) {
	m[1] = 2
	m[5] = 5
	m[6] = 6
}
答案：s1的值会变化，但是长度和容量不会变化。m1的值会变化，长度会变化。
切记：
 map 没有容量限制，所以内置函数 cap 也不接受 map 类型
 
题目二：
func main() {
	m := make(map[int]int)
	mdMap(m)
	fmt.Println(m)  //输出结果
}
 
func mdMap(m map[int]int) {
	m[1] = 100
	m[2] = 200
}
---------------------------------
func main() {
	var m1 map[int]int
	mdMap(m1)
	fmt.Println(m1)//输出的结果
}
 
func mdMap(m map[int]int) {
	m = make(map[int]int)
	m[1] = 100
	m[2] = 200
}
答案：m结果map[2:200 1:100]     m1的结果map[]

```

### go向关闭的channel发送和读取数据是否报错
```go
package main
 
import "fmt"
 
//向已关闭的通道读取数不会报错
func main1() {
	var ch = make(chan int)
	go func() {
		close(ch)
	}()
	fmt.Println(<-ch)
}
 
//向已关闭的通道发送数据报panic: send on closed channel
func main2() {
	var ch = make(chan int)
	go func() {
		close(ch)
	}()
	ch <- 1
}
 
//关闭通道向有缓存区接收数据会报错
func main3() {
	var ch = make(chan int, 10)
	go func() {
		close(ch)
	}()
	fmt.Println(<-ch)
}
 
//关闭通道向有缓冲区发送数据会报错panic:send on closed channel 
func main4() {
	var ch = make(chan int, 10)
	go func() {
		close(ch)
	}()
	ch <- 1
}
 
//关闭通道向有缓冲区循环发送数据会报错 panic: send on closed channel
func main() {
	var ch = make(chan int, 10)
	go func() {
		close(ch)
	}()
	for {
		ch <- 1
	}
}

``` 

### Golang并发模型有几种
```go
控制并发有三种种经典的方式，一种是通过channel通知实现并发控制 一种是WaitGroup，另外一种就是Context。

1、无缓冲通道

无缓冲的通道指的是通道的大小为0，也就是说，这种类型的通道在接收前没有能力保存任何值，
它要求发送 goroutine 和接收 goroutine 同时准备好，才可以完成发送和接收操作。

从上面无缓冲的通道定义来看，发送 goroutine 和接收 gouroutine 必须是同步的，同时准备后，如果没有同时准备好的话，
先执行的操作就会阻塞等待，直到另一个相对应的操作准备好为止。这种无缓冲的通道我们也称之为同步通道。

正式通过无缓冲通道来实现多 goroutine 并发控制

func main() {
    ch := make(chan instruct{})
    go func() {
        ch <- struct{}{}
    }()
    fmt.Println(<-ch)
}
当主 goroutine 运行到 <-ch 接受 channel 的值的时候，如果该 channel 中没有数据，就会一直阻塞等待，直到有值。 
这样就可以简单实现并发控制

2. 通过sync包中的WaitGroup实现并发控制
在 sync 包中，提供了 WaitGroup ，它会等待它收集的所有 goroutine 任务全部完成，在主 goroutine 中 Add(delta int) 
索要等待goroutine 的数量。在每一个 goroutine 完成后 Done() 表示这一个goroutine 已经完成，
当所有的 goroutine 都完成后，在主 goroutine 中 WaitGroup 返回返回。

  func main() {
   var wg sync.WaitGroup
 
  // 开N个后台打印线程
  for i := 0; i < 10; i++ {
  wg.Add(1)
 
   go func() {
   fmt.Println("你好, 世界")
   wg.Done()
   }()
  }
 
  // 等待N个后台线程完成
   wg.Wait()
  }
3. 在Go 1.7 以后引进的强大的Context上下文，实现并发控制
3.1 简介

在一些简单场景下使用 channel 和 WaitGroup 已经足够了，
但是当面临一些复杂多变的网络并发场景下 channel 和 WaitGroup 显得有些力不从心了。

比如一个网络请求 Request，每个 Request 都需要开启一个 goroutine 做一些事情，
这些 goroutine 又可能会开启其他的 goroutine，比如数据库和RPC服务。

所以我们需要一种可以跟踪 goroutine 的方案，才可以达到控制他们的目的，
这就是Go语言为我们提供的 Context，称之为上下文非常贴切，它就是goroutine 的上下文。

它是包括一个程序的运行环境、现场和快照等。每个程序要运行时，都需要知道当前程序的运行状态，
通常Go 将这些封装在一个 Context 里，再将它传给要执行的 goroutine 。
context 包主要是用来处理多个 goroutine 之间共享数据，及多个 goroutine 的管理。

3.2 package context

context 包的核心是 struct Context，接口声明如下：

// A Context carries a deadline, cancelation signal, and request-scoped values
// across API boundaries. Its methods are safe for simultaneous use by multiple
// goroutines.
type Context interface {
    // Done returns a channel that is closed when this `Context` is canceled
    // or times out.
    Done() <-chan struct{}
 
    // Err indicates why this Context was canceled, after the Done channel
    // is closed.
    Err() error
 
    // Deadline returns the time when this Context will be canceled, if any.
    Deadline() (deadline time.Time, ok bool)
 
    // Value returns the value associated with key or nil if none.
    Value(key interface{}) interface{}
}
Done() 返回一个只能接受数据的channel类型，当该context关闭或者超时时间到了的时候，该channel就会有一个取消信号
Err() 在Done() 之后，返回context 取消的原因。
Deadline() 设置该context cancel的时间点
Value() 方法允许 Context 对象携带request作用域的数据，该数据必须是线程安全的。
Context 对象是线程安全的，你可以把一个 Context 对象传递给任意个数的 gorotuine，
对它执行 取消 操作时，所有 goroutine 都会接收到取消信号。

一个 Context 不能拥有 Cancel 方法，同时我们也只能 Done channel 接收数据。
背后的原因是一致的：接收取消信号的函数和发送信号的函数通常不是一个。
一个典型的场景是：父操作为子操作操作启动 goroutine，子操作也就不能取消父操作。

3.4 context例子

当然，想要知道 Context 包是如何工作的，最好的方法是看一个例子。

func childFunc(cont context.Context, num *int) {
    ctx, _ := context.WithCancel(cont)
    for {
        select {
        case <-ctx.Done():
            fmt.Println("child Done : ", ctx.Err())
            return
        }
    }
}
 
func main() {
    gen := func(ctx context.Context) <-chan int {
        dst := make(chan int)
        n := 1
        go func() {
            for {
                select {
                case <-ctx.Done():
                    fmt.Println("parent Done : ", ctx.Err())
                    return // returning not to leak the goroutine
                case dst <- n:
                    n++
                    go childFunc(ctx, &n)
                }
            }
        }()
        return dst
    }
 
    ctx, cancel := context.WithCancel(context.Background())
    for n := range gen(ctx) {
        fmt.Println(n)
        if n >= 5 {
            break
        }
    }
    cancel()
    time.Sleep(5 * time.Second)
}

在上面的例子中，主要描述的是通过一个channel实现一个为循环次数为5的循环，  
在每一个循环中产生一个goroutine，每一个goroutine中都传入context，
在每个goroutine中通过传入ctx创建一个子Context,并且通过select一直监控该Context的运行情况，  

当在父Context退出的时候，代码中并没有明显调用子Context的Cancel函数，但是分析结果，
子Context还是被正确合理的关闭了，这是因为，所有基于这个Context或者衍生的子Context都会收到通知，
这时就可以进行清理操作了，最终释放goroutine，这就优雅的解决了goroutine启动后不可控的问题。

3.5 Context 使用原则

不要把Context放在结构体中，要以参数的方式传递
以Context作为参数的函数方法，应该把Context作为第一个参数，放在第一位。
给一个函数方法传递Context的时候，不要传递nil，如果不知道传递什么，就使用context.TODO
Context的Value相关方法应该传递必须的数据，不要什么数据都使用这个传递
Context是线程安全的，可以放心的在多个goroutine中传递

```

### go分布式锁有几种
```go
1、进程内加锁

想要得到正确的结果的话，要把对计数器（counter）的操作代码部分加上锁：
// ... 省略之前部分
var wg sync.WaitGroup
var l sync.Mutex
for i := 0; i < 1000; i++ {
	wg.Add(1)
	go func () {
		defer wg.Done()
		l.Lock()
		counter++
		l.Unlock()
	}()
}
wg.Wait()
println(counter)
// ... 省略之后部分
这样就可以稳定地得到计算结果了：
❯❯❯ go run local_lock.go
1000

2、trylock

在某些场景，我们只是希望一个任务有单一的执行者。而不像计数器场景一样，所有goroutine都执行成功。
后来的goroutine在抢锁失败后，需要放弃其流程。这时候就需要trylock了。

trylock顾名思义，尝试加锁，加锁成功执行后续流程，如果加锁失败的话也不会阻塞，
而会直接返回加锁的结果。在Go语言中我们可以用大小为1的Channel来模拟trylock：

package main
import (
"sync"
)
type Lock struct {
	c chan struct{}
}
// NewLock generate a try lock
func NewLock() Lock {
	var l Lock
	l.c = make(chan struct{}, 1)
	l.c <- struct{}{}
	return l
}
 
// Lock try lock, return lock result
func (l Lock) Lock() bool {
	lockResult := false
	select {
	case <-l.c:
		lockResult = true
	default:
	}
	return lockResult
}
 
// Unlock , Unlock the try lock
func (l Lock) Unlock() {
	l.c <- struct{}{}
}
因为我们的逻辑限定每个goroutine只有成功执行了 Lock  才会继续执行后续逻辑，
因此在 Unlock  时可以保证Lock结构体中的channel一定是空，从而不会阻塞，也不会失败。
上面的代码使用了大小为1的channel来模拟trylock，理论上还可以使用标准库中的CAS来实现相同的功能且成本更低，
读者可以自行尝试。

在单机系统中，trylock并不是一个好选择。因为大量的goroutine抢锁可能会导致CPU无意义的资源浪费。
有一个专有名词用来描述这种抢锁的场景：活锁。

活锁指的是程序看起来在正常执行，但实际上CPU周期被浪费在抢锁，而非执行任务上，从而程序整体的执行效率低下。
活锁的问题定位起来要麻烦很多。所以在单机场景下，不建议使用这种锁。

3、基于Redis的setnx  
在分布式场景下，我们也需要这种“抢占”的逻辑，这时候怎么办呢？我们可以使用Redis提供
的 setnx  命令：
package main
 
import (
"fmt"
"sync"
"time"
 
"github.com/go-redis/redis"
)
 
func incr() {
	client := redis.NewClient(&redis.Options{
		Addr:     "localhost:6379",
		Password: "", // no password set
		DB:       0,  // use default DB
	})
 
	var lockKey = "counter_lock"
	var counterKey = "counter"
	// lock
	resp := client.SetNX(lockKey, 1, time.Second*5)
	lockSuccess, err := resp.Result()
 
	if err != nil || !lockSuccess {
		fmt.Println(err, "lock result: ", lockSuccess)
		return
	}
 
	// counter ++
	getResp := client.Get(counterKey)
	cntValue, err := getResp.Int64()
	if err == nil {
		cntValue++
		resp := client.Set(counterKey, cntValue, 0)
		_, err := resp.Result()
		if err != nil {
			// log err
			println("set value error!")
		}
	}
	println("current counter is ", cntValue)
 
	delResp := client.Del(lockKey)
	unlockSuccess, err := delResp.Result()
	if err == nil && unlockSuccess > 0 {
		println("unlock success!")
	} else {
		println("unlock failed", err)
	}
}
func main() {
	var wg sync.WaitGroup
	for i := 0; i < 10; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			incr()
		}()
	}
	wg.Wait()
}
看看运行结果：
1.  ❯❯❯ go run redis_setnx.go
2.  <nil> lock result: false
3.  <nil> lock result: false
4.  <nil> lock result: false
5.  <nil> lock result: false
6.  <nil> lock result: false
7.  <nil> lock result: false
8.  <nil> lock result: false
9.  <nil> lock result: false
10.  <nil> lock result: false
11.  current counter is 2028
12.  unlock success!

通过代码和执行结果可以看到，我们远程调用 setnx  实际上和单机的trylock非常相似，
如果获取锁失败，那么相关的任务逻辑就不应该继续向前执行。

setnx  很适合在高并发场景下，用来争抢一些“唯一”的资源。比如交易撮合系统中卖家发起订单，
而多个买家会对其进行并发争抢。这种场景我们没有办法依赖具体的时间来判断先后，因为不管是用户设备的时间，
还是分布式场景下的各台机器的时间，都是没有办法在合并后保证正确的时序的。

哪怕是我们同一个机房的集群，不同的机器的系统时间可能也会有细微的差别。
所以，我们需要依赖于这些请求到达Redis节点的顺序来做正确的抢锁操作。
如果用户的网络环境比较差，那也只能自求多福了。

4、基于ZooKeeper

package main
 
import (
"time"
 
"github.com/samuel/go-zookeeper/zk"
)
 
func main() {
	c, _, err := zk.Connect([]string{"127.0.0.1"}, time.Second) //*10)
	if err != nil {
		panic(err)
	}
	l := zk.NewLock(c, "/lock", zk.WorldACL(zk.PermAll))
	err = l.Lock()
	if err != nil {
		panic(err)
	}
	println("lock succ, do your business logic")
 
	time.Sleep(time.Second * 10)
 
	// do some thing
	l.Unlock()
	println("unlock succ, finish business logic")
}
基于ZooKeeper的锁与基于Redis的锁的不同之处在于Lock成功之前会一直阻塞，
这与我们单机场景中的 mutex.Lock  很相似。

其原理也是基于临时Sequence节点和watch API，例如我们这里使用的是 /lock  节点。
Lock会在该节点下的节点列表中插入自己的值，只要节点下的子节点发生变化，就会通知所有watch该节点的程
序。

这时候程序会检查当前节点下最小的子节点的id是否与自己的一致。如果一致，说明加锁成功了。
这种分布式的阻塞锁比较适合分布式任务调度场景，但不适合高频次持锁时间短的抢锁场景。

按照Google的Chubby论文里的阐述，基于强一致协议的锁适用于 粗粒度  的加锁操作。这里的粗粒度指
锁占用时间较长。我们在使用时也应思考在自己的业务场景中使用是否合适。

5、基于etcd

etcd是分布式系统中，功能上与ZooKeeper类似的组件，这两年越来越火了。上面基于ZooKeeper我
们实现了分布式阻塞锁，基于etcd，也可以实现类似的功能：

package main
 
import (
"log"
 
"github.com/zieckey/etcdsync"
)
 
func main() {
	m, err := etcdsync.New("/lock", 10, []string{"http://127.0.0.1:2379"})
	if m == nil || err != nil {
		log.Printf("etcdsync.New failed")
		return
	}
	err = m.Lock()
	if err != nil {
		log.Printf("etcdsync.Lock failed")
		return
	}
 
	log.Printf("etcdsync.Lock OK")
	log.Printf("Get the lock. Do something here.")
 
	err = m.Unlock()
	if err != nil {
		log.Printf("etcdsync.Unlock failed")
	} else {
		log.Printf("etcdsync.Unlock OK")
	}
}
etcd中没有像ZooKeeper那样的Sequence节点。所以其锁实现和基于ZooKeeper实现的有所不同。
在上述示例代码中使用的etcdsync的Lock流程是：

1. 先检查 /lock  路径下是否有值，如果有值，说明锁已经被别人抢了
2. 如果没有值，那么写入自己的值。写入成功返回，说明加锁成功。写入时如果节点被其它节点写
入过了，那么会导致加锁失败，这时候到 3
3. watch  /lock  下的事件，此时陷入阻塞
4. 当 /lock  路径下发生事件时，当前进程被唤醒。检查发生的事件是否是删除事件（说明锁被持有
者主动unlock），或者过期事件（说明锁过期失效）。如果是的话，那么回到 1，走抢锁流程

```

### 负载均衡有几种方式
如果我们不考虑均衡的话，现在有n个服务节点，我们完成业务流程实际上只需要从这n个中挑出其中的
一个。有几种思路:  
1. 按顺序挑: 例如上次选了第一台，那么这次就选第二台，下次第三台，如果已经到了最后一台，
那么下一次从第一台开始。这种情况下我们可以把服务节点信息都存储在数组中，每次请求完成
下游之后，将一个索引后移即可。在移到尽头时再移回数组开头处。
2. 随机挑一个: 每次都随机挑，真随机伪随机均可。假设选择第 x 台机器，那么x可描述
为 rand.Intn()%n  。
3. 根据某种权重，对下游节点进行排序，选择权重最大/小的那一个。
当然了，实际场景我们不可能无脑轮询或者无脑随机，如果对下游请求失败了，我们还需要某种机制来
进行重试，如果纯粹的随机算法，存在一定的可能性使你在下一次仍然随机到这次的问题节点。 

4. 基于洗牌算法的负载均衡
在Go的标准库中实际上已经为我们内置了该算法:
 ```go
  func shuffle(n int) []int {
   b := rand.Perm(n)
   return b
  }
 ```

5. ZooKeeper 集群的随机节点挑选问题

本节中的场景是从N个节点中选择一个节点发送请求，初始请求结束之后，后续的请求会重新对数组洗
牌，所以每两个请求之间没有什么关联关系。因此我们上面的洗牌算法，理论上不初始化随机库的种子
也是不会出什么问题的。

但在一些特殊的场景下，例如使用ZooKeeper时，客户端初始化从多个服务节点中挑选一个节点后，是
会向该节点建立长连接的。之后客户端请求都会发往该节点去。直到该节点不可用，才会在节点列表中
挑选下一个节点。

在这种场景下，我们的初始连接节点选择就要求必须是“真”随机了。否则，所有客户
端起动时，都会去连接同一个ZooKeeper的实例，根本无法起到负载均衡的目的。如果在日常开发中，你的业务也是类似的场景，也务必考虑一下是否会发生类似的情况。为rand库设置种子的方法:
`rand.Seed(time.Now().UnixNano())`

### 向nil通道（channel）读写数据会panic吗？
```go
package main

1、//从一个nil通道读取报fatal error: all goroutines are asleep - deadlock!
func main1() {
   //var receiveChan <-chan interface{}
   //var sendChan chan<- interface{}
   //dataStream := make(chan interface{})
   //receiveChan = dataStream
   //sendChan = dataStream
   var dataStream chan interface{}
   <-dataStream
}

2、//向nil管道写入数据报fatal error: all goroutines are asleep - deadlock!
func main2() {
   var dataStream chan interface{}
   dataStream <- struct{}{}
}

3、//关闭nil关闭会报错panic: close of nil channel
func main() {
   var dataStream chan interface{}
   close(dataStream)
}

```

### 什么是协程泄露(Goroutine Leak)？
```go
Go的并发是以goroutine和channel的形式实现的。协程泄露是指goroutine创建后，长时间得不到释放，并且还在不断地创建新的goroutine协程，最终导致内存耗尽，程序崩溃。

常见的导致goroutine泄露的场景：

缺少接收器，导致发送阻塞
例如，启动n个协程去接收信道中的信息，但是信道并不会发送n次那么多信息。从而导致接收协程阻塞，不能退出。

package main
 
import (
	"fmt"
	"math/rand"
	"runtime"
	"sync"
	"sync/atomic"
	"time"
)
 
func random() int {
	n := rand.Intn(100)
	time.Sleep(time.Duration(n) * time.Millisecond)
	return n
}
func querySend() int {
	ch := make(chan int)
	go func() { ch <- random() }()
	go func() { ch <- random() }()
	return <-ch
}
func main() {
	for i := 0; i < 3; i++ {
		querySend()
		fmt.Println("在运行中的goruntines:", runtime.NumGoroutine())
	}
}
死锁(dead lock)
同一个goroutine中，使用同一个chnnel读写；
2个 以上的go程中， 使用同一个 channel 通信。 读写channel 先于 go程创建；
channel 和 读写锁、互斥锁混用；
func main2() {
	ch := make(chan int)
	ch <- 1 //这里一直阻塞，运行不到下面
	<-ch
}
无限死循环(infinite loops)
I/O 操作上的堵塞也可能造成泄露，例如发送请求到 API 服务器，而没有使用超时；或者程序单纯地陷入死循环中。

```

### Go中深拷贝和浅拷贝
```go
一、概念：
go语言的值类型复制都是深拷贝，引用类型一般都是浅拷贝。深浅拷贝的本质，就是看拷贝内容是数据还是数据的地址。

1）深拷贝（Deep Copy）：
拷贝的数据，拷贝时创建一个新对象，开辟一个新的内存空间，把原对象的数据复制过来，新对象修改数据时不会影响原对象的值。既然数据内存地址不同，释放内存地址时，需要分别释放。

2）浅拷贝（Shallow Copy）：
拷贝的是数据地址，拷贝时创建一个新对象，然后复制指向的对象的指针。此时新对象和原对象指向的地址都是一样的，因此，新对象修改数组时，会影响原来对象。

注意：值类型的数据拷贝默认都是深拷贝，引用类型的数据拷贝一般是浅拷贝。

二、演示：
示例1：深拷贝（拷贝数据）

type student struct {
	name string
	age  int
}
 
func main() {
	fmt.Println("演示浅拷贝,内存地址是相同的")
	stu1 := student{
		name: "深1",
		age:  1,
	}
	stu2 := stu1
	fmt.Printf("stu1的地址：%p,值：%v\n", &stu1, stu1)
	fmt.Printf("stu2的地址：%p,值：%v\n", &stu2, stu2)
	stu2.name = "深2"
	fmt.Printf("stu1的地址：%p,值：%v\n", &stu1, stu1)
	fmt.Printf("stu2的地址：%p,值：%v\n", &stu2, stu2)
}
结果：演示浅拷贝,内存地址是相同的
stu1的地址：0xc000004078,值：{深1 1}
stu2的地址：0xc000004090,值：{深1 1}
stu1的地址：0xc000004078,值：{深1 1}
stu2的地址：0xc000004090,值：{深2 1}
示例2：浅拷贝 （拷贝指针）

type student struct {
	name string
	age  int
}
 
func main() {
	fmt.Println("演示浅拷贝,内存地址是相同的")
	stu1 := new(student)
	{
		stu1.name = "浅1"
		stu1.age = 1
	}
	stu2 := stu1
	fmt.Printf("stu1的地址：%p,值：%v\n", stu1, stu1)
	fmt.Printf("stu2的地址：%p,值：%v\n", stu2, stu2)
	stu2.name = "浅2"
	fmt.Printf("stu1的地址：%p,值：%v\n", stu1, stu1)
	fmt.Printf("stu2的地址：%p,值：%v\n", stu2, stu2)
}
演示浅拷贝,内存地址是相同的
stu1的地址：0xc000004078,值：&{浅1 1}
stu2的地址：0xc000004078,值：&{浅1 1}
stu1的地址：0xc000004078,值：&{浅2 1}

```

### go中CAS
```go
CAS（compare and swap）

go中CAS操作具有原子性，在解决多线程操作共享变量安全上可以有效的减少使用锁所带来的开销，但是这是使用cpu资源做交换的

go中的Cas操作与java中类似，都是借用了CPU提供的原子性指令来实现。CAS操作修改共享变量时候不需要对共享变量加锁，而是通过类似乐观锁的方式进行检查，本质还是不断的占用CPU 资源换取加锁带来的开销（比如上下文切换开销）

原子操作主要由硬件提供支持，锁一般是由操作系统提供支持，比起直接使用锁，使用CAS这个过程不需要形成临界区和创建互斥量，所以会比使用锁更加高效。

从硬件层面来实现原子操作，有两种方式：

1、总线加锁：因为CPU和其他硬件的通信都是通过总线控制的，所以可以通过在总线加LOCK#锁的方式实现原子操作，但这样会阻塞其他硬件对CPU的访问，开销比较大。

2、缓存锁定：频繁使用的内存会被处理器放进高速缓存中，那么原子操作就可以直接在处理器的高速缓存中进行而不需要使用总线锁，主要依靠缓存一致性来保证其原子性下面一个例子使用CAS来实现计数器

var counter int32 = 0
 
func main() {
	wg := sync.WaitGroup{}
	wg.Add(2)
	go func() {
		defer wg.Done()
		for i := 0; i < 10; i++ {
			atomic.AddInt32(&counter, 1)
		}
	}()
	go func() {
		defer wg.Done()
		for i := 0; i < 10; i++ {
			atomic.AddInt32(&counter, 1)
		}
	}()
	wg.Wait()
	fmt.Println(counter)
}
结果：20
CAS的缺陷
1.循环开销大
可以看到，方法内部用不断循环的方式实现修改。如果CAS长时间一直不成功，可能会给CPU带来很大的开销。

2. 只能保证一个共享变量的原子操作
需要对多个共享变量操作时，循环CAS就无法保证操作的原子性。
解决方法：可以把多个变量放在一个对象里来进行CAS操作。

3. ABA问题
CAS需要在操作值的时候，检查值有没有发生变化，如果没有发生变化则更新，
但是如果一个值原来是A，变成了B，又变成了A，那么CAS进行检查的时候发现它的值没有发生变化，
但是实质上它已经发生了改变 。可能会造成数据的缺失

```

### 说一下乐观锁和悲观锁在go中如何使用
```go
乐观锁：乐观锁是一种乐观思想，即认为读多写少，遇到并发写的可能性低，
每次去拿数据的时候都认为别人不会修改，所以不会上锁，
但是在更新的时候会判断一下在此期间别人有没有去更新这个数据，
采取在写时先读出当前版本号，然后加锁操作（比较跟上一次的版本号，如果一样则更新），
如果失败则要重复读-比较-写的操作

var Rlock sync.RWMutex
 
func Read(wg *sync.WaitGroup) {
	defer wg.Done()
	Rlock.RLock()
	fmt.Println("开始读取")
	time.Sleep(time.Second)
	fmt.Println("读取成功")
	Rlock.RUnlock()
}
func main1() {
 
	var wg = sync.WaitGroup{}
	wg.Add(6)
	for i := 0; i < 5; i++ {
		go Read1(&wg)
	}
	go Write1(&wg)
	wg.Wait()
}
悲观锁：悲观锁是就是悲观思想，即认为写多，遇到并发写的可能性高，
每次去拿数据的时候都认为别人会修改，所以每次在读写数据的时候都会上锁，
这样别人想读写这个数据就会block直到拿到锁。

func Write1(wg *sync.WaitGroup) {
	defer wg.Done()
	Rlock.Lock()
	fmt.Println("开始写")
	time.Sleep(time.Second * 10)
	fmt.Println("写入成功")
	Rlock.Unlock()
}
 
func main1() {
 
	var wg = sync.WaitGroup{}
	wg.Add(6)
	for i := 0; i < 5; i++ {
		go Read1(&wg)
	}
	go Write1(&wg)
	wg.Wait()
}
自旋锁  
自旋锁原理非常简单，如果持有锁的线程能在很短时间内释放锁资源，
那么那些等待竞争锁的线程就不需要做内核态和用户态之间的切换进入阻塞挂起状态，
它们只需要等一等（自旋），等持有锁的线程释放锁后即可立即获取锁，
这样就避免用户线程和内核的切换的消耗。  

线程自旋是需要消耗 cup 的，说白了就是让 cup 在做无用功，如果一直获取不到锁，
那线程也不能一直占用 cup 自旋做无用功，所以需要设定一个自旋等待的最大时间。  

如果持有锁的线程执行的时间超过自旋等待的最大时间扔没有释放锁，
就会导致其它争用锁的线程在最大等待时间内还是获取不到锁，这时争用线程会停止自旋进入阻塞状态。
```

### 面试遇到的题总结
```go
1、下面代码，有几次错误
func main() {
	var x string = nil
	if x == nil {
		x = "default"
	}
	fmt.Println(x)
}
 
答：两次 var x string = nil和 if x == nil 
 
2、下面代码段输出什么？
 
type Person struct {
    age int
}
 
func main() {
    person := &Person{28}
 
    // 1. 
    defer fmt.Println(person.age)
 
    // 2.
    defer func(p *Person) {
        fmt.Println(p.age)
    }(person)  
 
    // 3.
    defer func() {
        fmt.Println(person.age)
    }()
 
    person.age = 29
}
答：29 29 28
 
3、下面这段代码输出什么？为什么？
type People interface {
    Speak(string) string
}
 
type Student struct{}
 
func (stu *Student) Speak(think string) (talk string) {
    if think == "speak" {
        talk = "speak"
    } else {
        talk = "hi"
    }
    return
}
 
func main() {
    var peo People = Student{}
    think := "speak"
    fmt.Println(peo.Speak(think))
}
答：编译错误Student does not implement People (Speak method has pointer receiver)，
值类型 Student 没有实现接口的 Speak() 方法，而是指针类型 *Student 实现该方法。
 
4、下面输出什么？
type Student struct {
	Name string
}
 
func main() {
	fmt.Println(&Student{Name: "xxx"} == &Student{Name: "xxx"})
	fmt.Println(Student{Name: "xxx"} == Student{Name: "xxx"})
}
答：指针是取地址
false
true
5、下面代码会报错吗？
func main() {
	fmt.Println([...]string{"1"} == [...]string{"1"})
	fmt.Println([]string{"1"} == []string{"1"})
}
答：数组只能与相同纬度⻓度以及类型的其他数组⽐较，切⽚之间不能直接⽐较。
```

### 说一下go的逃逸分析 
逃逸分析是Go语言中重要的优化阶段，用于标识变量内存应该被分配在栈区还是堆区。  
在传统的C或C++语言中，开发者经常会犯的错误是函数返回了一个栈上的对象指针，在函数执行完成，栈被销毁后，继续访问被销毁栈上的对象指针，导致出现问题。Go语言能够通过编译时的逃逸分析识别这种问题，自动将该变量放置到堆区，并借助Go运行时的垃圾回收机制自动释放内存。

编译器会尽可能地将变量放置到栈中，因为栈中的对象随着函数调用结束会被自动销毁，减轻运行时分配和垃圾回收的负担。

在Go语言中，开发者模糊了栈区与堆区的差别，不管是字符串、数组字面量，还是通过new、make标识符创建的对象，都既可能被分配到栈中，也可能被分配到堆中。分配时，遵循以下两个原则：  
◎ 原则1：指向栈上对象的指针不能被存储到堆中  
◎ 原则2：指向栈上对象的指针不能超过该栈对象的生命周期  
Go语言通过对抽象语法树的静态数据流分析（static data-flowanalysis）来实现逃逸分析，这种方式构建了带权重的有向图。简单的逃逸现象举例如下：  
```go
var z *int
func eacape()  {
	a:=1
	z=&a
}
```
在上例中，变量z为全局变量，是一个指针。在函数中，变量z引用了变量a的地址。如果变量a被分配到栈中，那么最终程序将违背原则2，即变量z超过了变量a的生命周期，因此变量a最终将被分配到堆中。可以通过在编译时加入-m=2标志打印出编译时的逃逸分析信息。

如下所示，表明变量a将被放置到堆中。


在下例中，虽然z引用了变量a的地址，但是由于变量z并没有超过变量a的声明周期，因此变量a与变量z都不需要逃逸。
```go
func f() int {
	a:=1
	z:=&a
	return *z
}
```

### 
```go

```



### 
```go

```


### 说一下go中的CSP