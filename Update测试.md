传入数据需满足：v = v_old - v_s  v_s < v_old
***

v_old/value_old:转换前零知识余额对应的明文余额

v_s/value_s:需要被转换的明文余额

v/value：转换后零知识余额对应的明文余额

***
理想测试：
```
uint64_t value = uint64_t(13); 
uint64_t value_old = uint64_t(20); 
uint64_t value_s = uint64_t(7);
```
结果：Verifying redeem proof successfully!
***
v > v_old - v_s
```
uint64_t value = uint64_t(14); 
uint64_t value_old = uint64_t(20); 
uint64_t value_s = uint64_t(7);
```
结果：generate redeem proof fail!
***
v < v_old - v_s
```
uint64_t value = uint64_t(12); 
uint64_t value_old = uint64_t(20); 
uint64_t value_s = uint64_t(7);
```
结果：generate redeem proof fail!
***
v_s = 0
```
uint64_t value = uint64_t(12); 
uint64_t value_old = uint64_t(12); 
uint64_t value_s = uint64_t(0);
```
结果：Verifying redeem proof successfully!
***
v_s = 0 v_old = 0 v=0
```
uint64_t value = uint64_t(0); 
uint64_t value_old = uint64_t(0); 
uint64_t value_s = uint64_t(0);
```
结果：generate redeem proof fail!
***
v_s = v_old
```
uint64_t value = uint64_t(0); 
uint64_t value_old = uint64_t(12); 
uint64_t value_s = uint64_t(12);
```
结果：generate redeem proof fail!
***
v_s > v_old
```
uint64_t value = uint64_t(-1); 
uint64_t value_old = uint64_t(12); 
uint64_t value_s = uint64_t(13);
```
结果：generate redeem proof fail!
***
