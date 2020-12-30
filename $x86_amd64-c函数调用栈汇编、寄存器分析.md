<h1 id="1">$x86_amd64 c函数调用栈汇编、寄存器分析</h1>

<img src="images/clip_image001.png" alt="clip_image001" style="zoom:80%;" div align=left />

 以函数为例

<img src="images/clip_image002.png" alt="img" style="zoom:80%;" div align=left />

<img src="images/clip_image003.png" alt="img" style="zoom:75%;" div align=left />

使用 **b *func** 将断点打在汇编层函数入口，如果不加*则会中断在源码层的函数入口处，反汇编后看不到函数参数相关的汇编操作

<img src="images/clip_image001-1609333484393.png" alt="clip_image001-1609333484393" style="zoom:80%;" div align=left />

<img src="images/clip_image002-1609333484393.png" alt="clip_image002-1609333484393.png" style="zoom:80%;" div align=left />

<img src="images/clip_image003-1609333484393.png" alt="clip_image003-1609333484393.png" style="zoom:80%;" div align=left />

<img src="images/1609333581521.png" alt="1609333581521" style="zoom:80%;" div align=left />

<img src="images/1609333588850.png" alt="1609333588850" style="zoom:80%;" div align=left />

<img src="images/1609333594984.png" alt="1609333594984" style="zoom:80%;" div align=left />

<img src="images/1609333601993.png" alt="1609333601993" style="zoom:80%;" div align=left />

<img src="images/1609333607474.png" alt="1609333607474" style="zoom:80%;" div align=left />

<img src="images/1609333612986.png" alt="1609333612986" style="zoom:70%;" div align=left />

示例：

<img src="images/1609333625528.png" alt="1609333625528" style="zoom:100%;" div align=left />

start 启动程序，断点在main()

<img src="images/1609333637426.png" alt="1609333637426" style="zoom:100%;" div align=left />

断点在fun2()

<img src="images/1609333646913.png" alt="1609333646913" style="zoom:100%;" div align=left />

<img src="images/1609333651187.png" alt="1609333651187" style="zoom:100%;" div align=left />

使用**start**执行程序，断点会停在main函数栈建立完成之后，即0x4005f6,而从0x400600~0x40062c之间的指令则是构造函数func6的参数列表，根据amd64架构的规范，整数、指针从左到右依次放入r9d, r8d, ecx/rcx, edx/rdx, esi/rsi, edi/rdi六个寄存器，浮点数则从左至右依次放入xmm1, xmm0

<img src="images/1609333660721.png" alt="1609333660721" style="zoom:100%;" div align=left />

注：蓝色框是在缓存main()的参数，放到栈上，使用户能够像访问局部变量一样访问参数
然后使用si单步执行汇编指令，直到 callq 前，打印下寄存器

<img src="images/1609333670666.png" alt="1609333670666" style="zoom:90%;" div align=left />

黄色为保存参数的寄存器
接下来，再输入指令si，执行callq指令跳转到func6函数内，反汇编和寄存器如下，

<img src="images/1609333680722.png" alt="1609333680722" style="zoom:100%;" div align=left />

通过对比callq前后的寄存器状态，发现rsp(栈顶指针)发生变化，查看当前栈顶。
附：当断点在main函数中时，rbp中指针指向0x0000000000,这表明main函数为最底层的函数栈

<img src="images/1609333690561.png" alt="1609333690561" style="zoom:100%;" div align=left />

栈顶为函数返回地址（函数返回后下一条指令的地址），因此可以确定callq指令完成的操作除了跳转到函数的代码段，还入栈了函数返回地址

<img src="images/1609333699450.png" alt="1609333699450" style="zoom:100%;" div align=left />

函数栈示意图，

<img src="images/1609333707625.png" alt="1609333707625" style="zoom:70%;" div align=left />

函数返回时，即将调用retq指令时，rsp始终指向要ret的地址。因为，刚进入函数代码段时，rsp也是指向ret地址，为了保持栈平衡，push和pop必须相同。
函数返回前，返回值先保存在eax寄存器