Go 语言提供了另外一种数据类型即接口，它把所有的具有共性的方法定义在一起，任何其他类型只要实现了这些方法就是实现了这个接口。  
interface(接口)是golang最重要的特性之一，Interface类型可以定义一组方法，但是这些不需要实现。并且interface不能包含任何变量。
简单的说：
* interface是方法的集合
* interface是一种类型，并且是指针类型
* interface的更重要的作用在于多态实现  

interface定义  
type  接口名称 interface {  
method1 (参数列表) 返回值列表  
method2 (参数列表) 返回值列表  
...  
}  
