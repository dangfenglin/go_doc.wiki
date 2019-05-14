在 Go 程序运行时（runtime）实现了一个小型的任务调度器。这套调度器的工作原理类似于操作系统调度线程，Go 程序调度器可以高效地将 CPU 资源分配给每一个任务。同样的，Go 地中也可以通过 runtime.GOMAXPROCS() 函数做到，格式为：  
runtime.GOMAXPROCS(逻辑CPU数量)

这里的逻辑CPU数量可以有如下几种数值：  
* （< 1）：不修改任何数值。  
* （= 1）：单核心执行。  
* （> 1）：多核并发执行。  

一般情况下，可以使用 runtime.NumCPU() 查询 CPU 数量，并使用 runtime.GOMAXPROCS() 函数进行设置，例如：  
runtime.GOMAXPROCS(runtime.NumCPU()) 

总结  
* go 运行后默认会开启4个线程;  
* 如果配置了最大CPU使用数N, 则无论创建多少协程, 最多使用的线程数量不会超过N;  
* go创建的线程数量与runtime.GOMAXPROCS(6) 有关, 且会岁协程数量增加动态增加线程(上限为配置的数量);  
* 为了go的最有性能, 最大处理器使用数量应该为CPU的数量, 即runtime.GOMAXPROCS(runtime.NumCPU()), 超过这个值, 则随着协程的增加, 线程的数量也会大于CPU的数量, 这样反而在协程切换时会需要CPU进行线程的切换, 影响性能;  
* 默认情况下, go会启动与CPU数相等的计算线程为协程工作(可能还有额外的线程);  
