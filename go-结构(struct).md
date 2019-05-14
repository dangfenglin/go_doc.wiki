# go struct
## struct的特点
* Go 语言中数组可以存储同一类型的数据,但在结构体中我们可以为不同项定义不同的数据类型。
* 结构体是由一系列具有相同类型或不同类型的数据构成的数据集合。
* 用来自定义复杂数据结构
* struct里面可以包含多个字段（属性）
* struct类型可以定义方法，注意和函数的区分
* struct类型是值类型
* struct类型可以嵌套
* GO语言没有class类型，只有struct类型
## 定义结构体
结构体定义需要使用 type 和 struct 语句。struct 语句定义一个新的数据类型，结构体有中有一个或多个成员。type 语句设定了结构体的名称。结构体的格式如下：  
type struct_variable_type struct {  
   member definition;  
   member definition;  
   ...
   member definition;  
}  
## 一旦定义了结构体类型，它就能用于变量的声明，语法格式如下：
variable_name := structure_variable_type {value1, value2...valuen}  
或  
variable_name := structure_variable_type { key1: value1, key2: value2..., keyn: valuen} 

struct定义的三种形式：  
a: 　　var stu Student  
b:　　var stu *Student = new(Student)  
c:　　var stu *Student = &Student{}  
## 访问结构体成员
如果要访问结构体成员，需要使用点号 . 操作符，格式为：  
结构体.成员名" 
## 结构体作为函数参数  
你可以像其他数据类型一样将结构体类型作为参数传递给函数。并以以上实例的方式访问结构体变量
## 结构体指针
你可以定义指向结构体的指针类似于其他指针变量，格式如下：  
var struct_pointer *Books  
以上定义的指针变量可以存储结构体变量的地址。查看结构体变量地址，可以将 & 符号放置于结构体变量前：  
struct_pointer = &Book1;  
使用结构体指针访问结构体成员，使用 "." 操作符：  
struct_pointer.title;  
## 匿名字段
结构体里的字段可以只有类型名，而没有字段名，这种字段称为匿名字段。匿名字段可以是一个结构体、切片等复合类型，也可以是 int 这样的简单类型。但建议不要把简单类型作为匿名字段。
## 继承  
一个结构体嵌到另一个结构体，称作组合  
匿名和组合的区别：  
* 如果一个struct嵌套了另一个匿名结构体，那么这个结构可以直接访问匿名结构体的方法，从而实现继承  
* 如果一个struct嵌套了另一个【有名】的结构体，那么这个模式叫做组合  
* 如果一个struct嵌套了多个匿名结构体，那么这个结构可以直接访问多个匿名结构体的方法，从而实现多重继承  