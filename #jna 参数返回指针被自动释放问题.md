<h1 id="1">#jna 参数返回指针被自动释放问题</h1>

<h2>1-1 现象描述<1></h2>

启动java SFBE服务之后，feedback，执行10分钟左右，停止服务，结果就在调用Free接口时，程序崩溃。从崩溃堆栈看不出什么所以然，因为函数栈帧被破坏的很彻底，只知道时在反初始化接口中崩溃的。

<h2>1-2 排查记录</h2>

<h3>1-2-1 问题复现</h3>

分别启动服务运行20秒和10分钟，发现运行20秒没有崩溃，但是运行时间长久Free时必崩

<h3>1-2-2 猜测&验证</h3>

信息太少，反初始化接口中会引起崩溃的多半是内存释放，而释放内存导致的崩溃问题，多半是访问越界、重复释放。

因为java调用dll（显示）和c++正常调用dll（隐式）方式不同，一开始是猜测是否因为dll存在显式调用兼容性问题，验证方法是写了一个显示调用的demo，运行了很长一段时间30分钟，然后关闭，人家好好的 T_T。说明dll本身引发崩溃的可能性较小。

然后因为dll中好几个接口是会返回指针的，而且指针指向的内存是dll分配的，用户是不允许去释放的。但是我们知道jna的Pointer对象内部是分为托管和非托管内存的，托管内存GC会自动去释放一些引用失效的内存。如果dll返回的内存Pointer引用计数器为0，就会被释放掉，因此可能导致访问已释放的内存。

既然猜测与jna非法释放dll内部分配的内存有关，那么先查看代码中有哪些内存是由SFBE返回的。两个地方，一是 SFB_Easy_Get_Context() 会返回上下对象的指针，二是 SFB_Easy_Init_Step2() 接口返回句柄数组指针。分析代码后发现，句柄指针是临时变量，很有可能在函数执行完之后被GC回收，于是导致该内存被释放两次。

```java
/*问题代码<1>*/
// <code-1> 第一个返回指针代码
s_ctx=s_sfbeDllInterface.SFB_Easy_Get_Context();

// <code-2> 第二个返回指针代码
PointerByReference handles=new PointerByReference(Pointer.NULL);
ret=s_sfbeDllInterface.SFB_Easy_Init_Step2(1,s_handles);
if(ret!=__SfbeDllInterface.SMT_FB_ERRORCODE.SMT_FB_SUCCESS){
__LogWrapper.error("CallSFB_Easy_Init_Step2()failed("+ret+")");
returnfalse;
}
s_handle=handles.getValue().getPointer(0);
```

<h3>1-2-3 解决方案</h3>