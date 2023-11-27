###  linux下释放内存的命令 ，怎么样即可释放内存又影响主要业务程序来释放  
```
echo 3 > /proc/sys/vm/drop_caches
```