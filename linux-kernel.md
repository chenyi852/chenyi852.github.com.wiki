## linux kernel
### Time
xtime就是 wall time  
```c
tv_sec //Read from CMOS 
tv_nsec // updated in the timer
```

### fastpath and slowpath  
在TCP中，fastpath指的是不经过查表，直接转发路径  
自然slowpath指的是需要需要查路由表等，对包进行处理后才能转发