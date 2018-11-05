golang的cgo支持调用C++的方法:extern "C"

c.h c.c封装了c++代码

https://www.cnblogs.com/sohoer2003/p/4329085.html
```
#pragma once

#ifdef __cplusplus
extern "C" {
#endif
void test();
#ifdef __cplusplus    
}
#endif 
```
需要被go调用的函数声明写入   extern "C"
```
package main
// #cgo LDFLAGS: -L . -lc_test -lstdc++ 
// #cgo CFLAGS: -I ./
// #include "c.h"
import "C"
  
func main(){      
    C.test()     
}
```
#cgo LDFLAGS:需要链接的库路径
#cgo CFLAGS: c文件所在位置

```
/*
#cgo LDFLAGS: -L/usr/local/lib -L../../build/src -lmyshare -lsnark -stdc++ -lgmp -lgmpxx
#cgo CFLAGS: -I ../
#include "wraplibsnark.hpp"
*/
```
-lsnark是libsnark的动态库 -lmyshare是封装接口后的动态库  -lgmp -lgmp++一定要加（原因在于内部引用类这两个库 可从cmakelist看出）  (此方法来自云象  使用libsnark.so来自zokrates拷贝  源libsnark进行了修改 不适用于该项目开发)

```
该方法需修改cmakelist，将所有cmakelist.txt中static改为shared

/*
#cgo LDFLAGS: -L/usr/local/lib -lzk_wrap -lzm -lff -lsnark -lstdc++  -lgmp -lgmpxx
#include "../wraplibsnark.hpp"
*/
```
-lzk_wrap -lzm -lff -lsnark均需添加到/usr/local/lib中