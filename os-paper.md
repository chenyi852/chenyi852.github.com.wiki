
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
*　内核从阻塞队列中将backup　process 调度到运行状态．
* backup process backup user process.
* backup process 进入阻塞状态，然后继续等待下一次服务请求．

capability问题

Task Recovery
Recovery　的过程与back up 相反
* 1 clears the error permission about the task, including recycle of permission in the cspace, 
* 2 release of the reserved area of the virtual address space, and release of communication endpoints and other generated kernel objects.
* 3 regenerate the user process using the established checkpoint, copy the backup permissions to the destination cspace again.
* 4 generate the user process using the established checkpoint, copy the backup permissions to the destination cspace again.
* 5 the content of the local backup page are rewritten into the destination vspace, and the saved register bank is rewritten into the TCB of the tsk through seL4_TCB_WriteRegisters().
*6 seL4_TCB_Resume() is used to restore the running of the user task to complete the restart of critical task.

