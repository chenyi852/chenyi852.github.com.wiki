[ubuntu](#ubuntu) | [VIM](#vim) | [gcc](#gcc) | [ARM assembly](#ARM-assembly) | [Coding Style](#Coding-Style) | [github使用](#github使用) | [gitlab使用](#gitlab使用) | [网络](#网络) | [tools](#tools) | [Operating system](#Operating-system)| [hypervisor](#hypervisor) | [编程语言](#programming) | [latex](#latex) | [makefile](#makefile) | [gcc](#gcc) | [markdown](#markdown) | [Filesystem](#Filesystem) | [terminology](#terminology) | [qemu](#qemu) | [python](#python)|
## Linux
[sky linux blog](https://www.cnblogs.com/sky-heaven/default.html?page=2) | 
[老张的Linux blog](https://blog.51cto.com/12814931) | [linux kernel](linux-kernel) |
[Manpages of linux-manual-4.8 in Debian testing](https://manpages.debian.org/testing/linux-manual-4.8/index.html) |
[IBM core 文件格式](https://www.ibm.com/support/knowledgecenter/en/ssw_aix_72/filesreference/core.html) |
[Gregg - linux  performance ](http://www.brendangregg.com/Slides/LISA2019_Linux_Systems_Performance.pdf)
### 1-linux-package
[[linux-package-crontab]] | [tar分卷压缩与解压缩](https://wangying.sinaapp.com/archives/2574) | [dmidecode](https://linux.die.net/man/8/dmidecode) | [scp断点续传](https://blog.csdn.net/hepeng597/article/details/8960885) |
[strace的编译](https://blog.csdn.net/lile777/article/details/103611243)

### linux userspace API
[Linux应用层的定时器Timer使用详解](https://blog.csdn.net/wwwtovvv/article/details/8601528) |
[flock](https://dmorgan.info/posts/linux-lock-files/) | 
[sigsetjmp用法](https://blog.csdn.net/tujiaw/article/details/7230990) |

### CPU 相关
[指令重排序](https://www.jianshu.com/p/c6f190018db1)

### Android
[ueventd](https://blog.csdn.net/freshui/article/details/2132299)

### Memory management

[TLSF: a New Dynamic Memory Allocator for Real-Time Systems∗](http://www.gii.upv.es/tlsf/files/ecrts04_tlsf.pdf) | 
[内存分配掩码GFP](https://blog.csdn.net/farmwang/article/details/66975128)

### Filesystem
[[fs-discard-option]] |  [300来行代码带你实现一个能跑的最小Linux文件系统](http://news.eeworld.com.cn/mp/ymc/a71974.jspx) |
[Linux中通过inotify-tools实现监控文件变化](https://weizhimiao.github.io/2016/10/29/Linux%E4%B8%AD%E9%80%9A%E8%BF%87inotify-tools%E5%AE%9E%E7%8E%B0%E7%9B%91%E6%8E%A7%E6%96%87%E4%BB%B6%E5%8F%98%E5%8C%96/)

### scheduling
[Linux 调度器 BFS 简介](https://www.ibm.com/developerworks/cn/linux/l-cn-bfs/index.html) | 
[UFS: User Friendly Scheduler](https://search.proquest.com/openview/2fb683bfc95ceed66c17ce8d45bc0ed8/1?pq-origsite=gscholar&cbl=136092)

### driver
[bus, device, driver 三者之间的关系](https://blog.csdn.net/Tommy_wxie/article/details/8668185) | 
[linux 驱动 device，driver ，bus 关系](https://blog.csdn.net/yzrzxp/article/details/8099750)

### 维测工具
[火焰图性能优化](https://www.cnblogs.com/sky-heaven/p/11506580.html) |
[strace用法](https://math-linux.com/linux/tutorials/article/linux-how-to-use-strace-debugging-troubleshooting)

### gcc
[ARM 编译选项](https://gcc.gnu.org/onlinedocs/gcc/ARM-Options.html) |
[function attribute](https://gcc.gnu.org/onlinedocs/gcc-3.3/gcc/Function-Attributes.html#Function%20Attributes) | 
[type attribute](https://gcc.gnu.org/onlinedocs/gcc-3.3/gcc/Type-Attributes.html) | 
[gcc选项](https://www.cnblogs.com/cnland/archive/2013/02/08/2909248.html) | [路径搜索选项](https://gcc.gnu.org/onlinedocs/gcc/Directory-Options.html) | 
[Link Time Optimization](https://gnu.huihoo.org/gcc/gcc-4.6.0/gccint/LTO.html) |
[Using the __cleanup__ variable attribute in GCC](http://echorand.me/site/notes/articles/c_cleanup/cleanup_attribute_c.html)

ubuntu
---
[ubuntu下将应用程序快捷方式添加到启动器](https://blog.csdn.net/weixin_38437243/article/details/78259475) | 
[LINUX 下制作 WINDOWS U盘启动盘](https://withdewhua.space/2019/01/20/create-bootable-windows-usb-in-linux/) | 
[[ubuntu-control-panel]]

VIM
---
[VIM插件: CTRLP[文件搜索]](http://www.wklken.me/posts/2015/06/07/vim-plugin-ctrlp.html) | [ctrp-funky](https://github.com/tacahiroy/ctrlp-funky) | [ctrlp](https://github.com/ctrlpvim/ctrlp.vim) | [[vim-hotkey]] | [[vim-syntax]]  | [[vim-plugin]]

ARM assembly
---
[MEMORY INSTRUCTIONS: LOAD AND STORE](https://azeria-labs.com/memory-instructions-load-and-store-part-4/) | 
[ln_arm_load_store](https://people.cs.clemson.edu/~rlowe/cs2310/notes/ln_arm_load_store.pdf) | 
[The ARM scalable vector extension](https://alastairreid.github.io/papers/sve-ieee-micro-2017.pdf)

Coding Style
---
[Open vSwitch Coding Style](https://docs.openvswitch.org/en/latest/internals/contributing/coding-style/) |
[Coding Style](coding-style)

github使用
---
[github秘籍](https://github.com/tiimgreen/github-cheat-sheet/blob/master/README.zh-cn.md) | [如何把 GitHub 用作个人 wiki 知识库？](https://www.zhihu.com/question/27027157)

gitlab使用
---
[链接其他仓库](https://www.kancloud.cn/thinkphp/github-tips/37884)  

网络
----
[DPDK交流](http://sysight.com/) | [virtIO之VHOST工作原理简析](https://www.cnblogs.com/ck1020/p/7204769.html) | [linux 网络虚拟化： network namespace 简介](https://cizixs.com/2017/02/10/network-virtualization-network-namespace/) |
[虚拟机网卡和linux bridge上tap设备的关系](https://blog.csdn.net/xiakewudi/article/details/76851076) | 
[Linux虚拟网络设备之bridge(桥)](https://segmentfault.com/a/1190000009491002)

tools
---
[pdf comparing](http://www.qtrac.eu/diffpdf.html) |
[mobaxterm 插件](https://mobaxterm.mobatek.net/plugins.html)

Operating system 
---
[fuchsia简介](https://github.com/xuzhongxing/OSDT2018/blob/master/fuchsia-intro.pdf)  
[horizon os IPC](https://news.ycombinator.com/item?id=17534593)
[3ds IPC](https://www.3dbrew.org/wiki/IPC#Message_Structure) | 
[[os-paper]] | [A Software Cache Partitioning System for Hash-Based Caches](https://dl.acm.org/citation.cfm?id=3018113)

### hypervisor
[Deconstructing Xen](https://ipads.se.sjtu.edu.cn/_media/publications/nexen-ndss17.pdf) | 
[Optimizing the Design and Implementation
of the Linux ARM Hypervisor](https://www.usenix.org/system/files/conference/atc17/atc17-dall.pdf)

Security
---
[如何使用 GPG 安全傳遞加密信息](https://ky0n.xyz/use-gpg/)  

programming
---
[编程语言排名](https://www.tiobe.com/tiobe-index/)  | [二维数组与指针的联系与区别](https://blog.csdn.net/a3192048/article/details/80963841) | [C语言二维数组与指针的小结](https://blog.csdn.net/a3192048/article/details/80963841) | [C语言教程](https://riptutorial.com/c/topic/213/getting-started-with-c-language)

Latex
---
[ubuntu下latex中文环境配置](https://blog.csdn.net/u010801696/article/details/78849913) | [latex 句法](latex-syntax) |
[latex 安装](latex-installation)

### makefile

[makefile--参数传递、条件判断、include （五）](https://blog.csdn.net/huangyimo/article/details/79716069)  
[从头开始写项目Makefile（六）：参数传递、条件判断、include](https://blog.csdn.net/shallnet/article/details/37657597)  
[MakeFile中的变量定义](https://blog.csdn.net/wubin1124/article/details/4337794) | [Makefile的字符串处理](http://deanjai.blogspot.com/2008/02/subst-subst-subst-eeeefeet-on-street.html) |[[cmake_clip_from_net]] |


### markdown
[typora在windwos上的快捷键](https://blog.csdn.net/mrnoboday/article/details/89931297)  

### windows
[win10窗口无缘无故失去焦点的解决方法](http://www.xitongzu.com/jc/4745.html)

### terminology
[[terminology-technical]]

### qemu
[make qemu](https://blog.csdn.net/scarecrow_byr/article/details/51494020) | 
[QEMU WIKI](https://wiki.archlinux.org/index.php/QEMU_(%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87)) | 
[virtio学习](http://juniorprincewang.github.io/2018/03/01/virtio%E5%AD%A6%E4%B9%A0/) |
[基于virtio-serial的虚拟机和主机数据传输机制](https://blog.csdn.net/yzy1103203312/article/details/81661450) |
[QEMU模拟arm64 virt u-boot/linux](https://jgsun.github.io/2018/12/17/qemu-virt-arm64/)

### Python
#### Email
[Get only NEW Emails imaplib and python](https://stackoverflow.com/questions/13210737/get-only-new-emails-imaplib-and-python)|[Asyncio imap获取邮件python3](https://codeday.me/bug/20190302/747452.html)

### bash
[Bash读行不读取前导空格](https://cloud.tencent.com/developer/ask/91789) | 
[强大的grep用法详解:grep与正则表达式](https://blog.csdn.net/tenfyguo/article/details/6387786) |
[如何在Bash中的分隔符上分割字符串？](http://www.tracholar.top/2017/10/20/how-do-i-split-a-string-on-a-delimiter-in-bash/) | 
[shell脚本中echo显示内容带颜色](https://www.cnblogs.com/lr-ting/archive/2013/02/28/2936792.html)

### misc
[编程书籍](https://github.com/sjyuan-cc/programming-books)

### 梯子
[Ubuntu/Deepin下用Shadowsocks实现翻墙上网](http://dmlcoding.com/15198722438304.html)

### Tool
[git 全局钩子](https://www.liaohuqiu.net/cn/posts/git-global-hooks/)