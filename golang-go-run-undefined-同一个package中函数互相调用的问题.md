go run undefined 同一个package中函数互相调用的问题
`同一个packge中(test)

a.go

package main

func main(){  
    Test()  
}  

b.go

package main

import "fmt"

func Test(){  
    fmt.Println("Hello gopher!")  
}  
`
编译的结果如下：

D:\goWork\src\test>go run a.go  
command-line-arguments  
.\a.go:4:2: undefined: Test    
正常来说同一个package下，函数是可以相互调用的，不应该报错， 出现这种问题的原因是没有对这个package整体进行编译， 也就是说只编译了部分：  
多个.go文件一起编译运行
D:\goWork\src\test>go run a.go b.go
Hello gopher!

修改：Configuration


把Run kind 改为 Directory
找到package包所在的路径， 同时为这个Configuration取一个名字
在左上角选中的的Configuration， 点击左侧的按钮运行
https://www.jianshu.com/p/86cb08c4a5fd
