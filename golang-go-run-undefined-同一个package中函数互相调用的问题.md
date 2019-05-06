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