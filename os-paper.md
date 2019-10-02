
[Towards Fault-Tolerant Task Backup and Recovery in the seL4 Microkernel](https://ieeexplore.ieee.org/document/8377732)

#### 总结
基于SEL4做task backup.
有两种策略:
1 Active backup strategy
* 设置timer, call seL4_Wait()等待 timer中断 异步通知backup process保存用户进程的context. call seL4_tCB_Suspend()阻塞task thread.
* 备份register group, runtime stack and the virtual address space.
* call seL4_IRQHandler_Ack() 通知kernel中断已经处理完成

2 Passive backup strategy
backup thread不会主动backup,而是等待user process 通知来backup.
* backup process需要实现相应的函数,系统调用 call seL4_Wait 阻塞等待user process 发来的命令
* user process 需要插入调用backup的点 call  seL4_Send, 操作是同步的, 因此可以阻塞.
*　内核
* 

