传入数据需满足：v_s < v_old
***

v_old/value_old:转账人转换前零知识余额对应的明文余额

v_s/value_s:需要被转换的明文余额
***

理想测试
```
uint64_t value_old = uint64_t(20); 
uint64_t value_s = uint64_t(7);
```
结果：Verifying send proof successfully!
***
v_s = v_old
```
uint64_t value_old = uint64_t(20); 
uint64_t value_s = uint64_t(20);
```
结果：generate send proof fail!
***
v_s > v_old
```
uint64_t value_old = uint64_t(10); 
uint64_t value_s = uint64_t(20);
```
结果：generate send proof fail!
***
v_s =0
```
uint64_t value_old = uint64_t(20); 
uint64_t value_s = uint64_t(0);
```
结果：Verifying send proof successfully!
***
v_s=0 v_old=0
```
uint64_t value_old = uint64_t(0); 
uint64_t value_s = uint64_t(0);
```
结果：generate send proof fail!
***

