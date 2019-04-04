Go 语言拥有一套单元测试和性能测试系统,性能测试系统可以给出代码的性能数据，帮助测试者分析性能问题。  
# go test 工具  
go test 子命令是go语言包的测试驱动程序，在一个包目录中,以_test.go结尾的文件不是go build命令编译的目标,而是go test编译的目标。  
在*_test.go文件中,三种函数需要特殊对待。功能测试函数，基准测试函数，实例函数。
* 功能测试函数以Test前缀命名的函数，用来检测一些程序逻辑的正确性,go test 运行测试函数，并且报告结果是PASS还是FALL。  
* 基准测试函数的名称以Benchmark开头,用来测试某些操作的性能,go test 汇报操作的平均执行时间。  
* 实例函数的名称以Example开头,用来提供机器检测过的文档。   
go test工具扫描*_test.go文件来寻找特殊函数,并生成以个临时的main包来调用他们，然后编译和运行，并汇报结果，最后清空临时文件。   
# 单元测试或者功能测试  
* 文件名必须是_test.go结尾。    
* 必须import testing这个包。  
* 测试格式：func TestXxx (t *testing.T)，所有的测试用例函数必须是Test开头，可选的后缀名称必须以大写字母开头。  
* 测试函数TestXxx()的参数是testing.T，我们可以使用该类型来记录错误或者是测试状态。Log和Logf方法用于日志输出，默认只输出错误日志，如果要输出全部日志需要使用-v标识运行go test命令。函数中通过调用testing.T的Error, Errorf, FailNow, Fatal, FatalIf方法，说明测试不通过，调用Log方法用来记录测试的信息。Fail标记用例失败，但继续执行当前用例。FailNow标记用例失败并且立即停止执行当前用例，继续执行下一个（默认按书写顺序）用例。Error等价于Log加Fail，Errorf等价于Logf加Fail。SkipNow标记跳过并停止执行该用例，继续执行下一个用例。Skip等价于Log加SkipNow，Skipf等价于Logf加SkipNow，Skipped返还用例是否被跳过。  
* 测试用例会按照源代码中写的顺序依次执行。  
* 测试用例文件使用 go test 指令来执行，没有也不需要 main() 作为函数入口。所有在以_test结尾的源码内以Test开头的函数会自动被执行。  
* 测试用例可以不传入 *testing.T 参数。  
* 单元测试使用 go test 命令启动，例如：go test helloworld_test.go。  
* 选项-v可以输出包中每个测试用例的名称和执行时间，显示详细的流程。例如：go test -v helloworld_test.go。  
* 选项-run的参数是一个正则表达式。例如:go test -v -run="French|Canal",  go test -v -run TestA select_test.go 。  
* 我们必须重新使用不带开关的go test 来运行一次整个测试套件。  
* 随机测试，随机测试不确定性，遇到失败，一定要记录足够信息便于重现问题。  
# 基准测试,Benchmark函数  
# Example函数，示例函数 
* 它们的名字以Example开头，没有参数也没有结果。 
* 作为文档，用来提供机器检查过的文档。  
* 它们可以通过go test运行的可执行测试,命令行下，使用go test或go test example_test.go命令即可启动测试。 
* 提供手动实验代码。







