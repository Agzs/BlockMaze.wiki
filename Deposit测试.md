传入数据需满足：v = v_old + v_s
***

v_old/value_old:转换前零知识余额对应的明文余额

v_s/value_s:需要被转换的明文余额

v/value：转换后零知识余额对应的明文余额


***

理想测试
```
uint64_t value = uint64_t(264); 
uint64_t value_old = uint64_t(255); 
uint64_t value_s = uint64_t(9);
```
结果：Verifying deposit proof successfully!!!
***
v > v_old + v_s
```
uint64_t value = uint64_t(264); 
uint64_t value_old = uint64_t(250); 
uint64_t value_s = uint64_t(9);
```
结果：generate deposit proof fail!!!
***
v < v_old + v_s
```
uint64_t value = uint64_t(261); 
uint64_t value_old = uint64_t(255); 
uint64_t value_s = uint64_t(9);
```
结果：generate deposit proof fail!!!
***
v_old=0
```
uint64_t value = uint64_t(264); 
uint64_t value_old = uint64_t(0); 
uint64_t value_s = uint64_t(264);
```
结果：Verifying deposit proof successfully!!!
***
v_s=0
```
uint64_t value = uint64_t(264); 
uint64_t value_old = uint64_t(264); 
uint64_t value_s = uint64_t(0);
```
结果：generate deposit proof fail!!!
***
v_s = 0 v_old = 0 v=0
```
uint64_t value = uint64_t(0); 
uint64_t value_old = uint64_t(0); 
uint64_t value_s = uint64_t(0);
```
结果：generate deposit proof fail!!!

***
生成proof
***
理想测试
```
uint256 cmtS = note_s.cm();
uint256 cmtB_old = note_old.cm();
uint256 cmtB = note.cm();
uint256 rt = wit.root();
auto path = wit.path();
```
结果：
