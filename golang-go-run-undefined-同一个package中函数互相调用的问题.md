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
# command-line-arguments  
.\a.go:4:2: undefined: Test  