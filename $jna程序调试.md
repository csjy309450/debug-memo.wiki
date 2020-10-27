<h1 id="1">$jna程序调试</h1>

在一些使用场景下，java程序需要调用c/c++编写的动态库。方法与很多，比较主流比较好用的是采用jna这种方案。jna的原理是在jni的基础上将常用的c/c++语法元素进行封装，自动完成java编写的接口申明代码和c/c++代码的映射。

java程序是纯粹的应用层程序，java的调试器也是纯粹的应用层调试器，基本不涉及操作系统内部的特性，这点与c/c++的调试器不同。而java程序乃至所有跨语言调用c/c++动态库的程序中，调用的原理都是利用动态库显式加载技术，即使用LoadLibrary()加载dll到进程空间，再调用GetProcAddress()查找函数的地址。也就说无论使用哪种高级语言java\python\lua，调用dll的方式本质上与c/c++调用dll没有太大区别，这就意味着高级语言的调试器不能天然支持dll内部的断点调试和dump调试。

也因此，跨语言调用dll时，开发、测试具有如下复杂性：
- 用户较难直接确认高级语言传入函数的参数与真实传入c/c++函数的参数是否对应正确
- 当程序因为dll的接口崩溃时，崩溃问题的定位和排查

本Trick介绍使用windbg调试java中的jna加载的dll的方法，以解决上述问题。

每一个java程序，实际上就是启动一个jvm虚拟机进程解释翻译执行 xxx.class 代码，进程名 java.exe 或 javaw.exe。dll的显示加载也是由此进程完成。因此要在java中调试dll接口只需要启动windbg附加到对应的 java.exe 进程上即可。

附加到java程序后，通过lm可以查看已经加载的模块，如下：

<img src="images/Lark20201027101715.png" alt="Lark20201027101715" style="zoom:80%;" />

<img src="images/Lark20201027101820.png" alt="Lark20201027101820" style="zoom:80%;" />

注意，一般一个进程只能被一个c/c++调试器附加，但是在jna的调试场景中，java的调试器是一个应用层的程序，因此允许java开启调试模式的同时，使用 windbg 附加 java.exe 进程。

为了断点到dll的接口上，需要在windbg中配置dll的pdb路径。

加载dll符号后，可以通过lm确认，然后 <b>x /D /f \<xxx\>!*</b> 查看dll的符号

接着打断点 <b>bp \<xxx\>!\<func\></b>

然后在java代码中调用jna接口的语句也打上断点，启动java调试运行。

首先程序会在java jna接口调用处中断，查看参数情况，然后windbg附加当前 java.exe，设置dll函数断点，继续运行，windbg就会中断在dll的接口调用处，检查参数情况，如下图：

![1603720039932](images/1603720039932.png)

[TODO 20201027] 增加jna Pointer 相关问题排查的Case