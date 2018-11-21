传入数据需满足：v = v_old + v_s && v_s < b

***

v_old/value_old:转换前零知识余额对应的明文余额

v_s/value_s:需要被转换的明文余额

v/value：转换后零知识余额对应的明文余额

b/balance：转换前账户的明文余额

***

理想测试
```
uint64_t value = uint64_t(13); 
uint64_t value_old = uint64_t(6); 
uint64_t value_s = uint64_t(7);
uint64_t balance = uint64_t(30);
```
结果：Verifying mint proof successfully!

***
v > v_old + v_s
```
uint64_t value = uint64_t(13); 
uint64_t value_old = uint64_t(6); 
uint64_t value_s = uint64_t(6);
uint64_t balance = uint64_t(30);
```
结果：generate mint proof fail!!!
***
v < v_old + v_s
```
uint64_t value = uint64_t(12); 
uint64_t value_old = uint64_t(6); 
uint64_t value_s = uint64_t(7);
uint64_t balance = uint64_t(30);
```
结果：generate mint proof fail!!!
***
v_old=0
```
uint64_t value = uint64_t(13); 
uint64_t value_old = uint64_t(0); 
uint64_t value_s = uint64_t(13);
uint64_t balance = uint64_t(30);
```
结果：Verifying mint proof successfully!
***
v_s=0
```
uint64_t value = uint64_t(13); 
uint64_t value_old = uint64_t(13); 
uint64_t value_s = uint64_t(0);
uint64_t balance = uint64_t(30);
```
结果：Verifying mint proof successfully!
***
v_s = 0 v_old = 0 v=0
```
uint64_t value = uint64_t(0); 
uint64_t value_old = uint64_t(0); 
uint64_t value_s = uint64_t(0);
uint64_t balance = uint64_t(30);
```
结果：Verifying mint proof successfully!
***
v_s > b
```
uint64_t value = uint64_t(13); 
uint64_t value_old = uint64_t(6); 
uint64_t value_s = uint64_t(7);
uint64_t balance = uint64_t(1);
```
结果：generate mint proof fail!!!
***
v_s = b
```
uint64_t value = uint64_t(13); 
uint64_t value_old = uint64_t(6); 
uint64_t value_s = uint64_t(7);
uint64_t balance = uint64_t(7);
```
结果：generate mint proof fail!!!
***
对于负数情况，因为补码问题有时也会是对的
```
uint64_t value = uint64_t(8); 
uint64_t value_old = uint64_t(-18446744073709551610); 
uint64_t value_s = uint64_t(2);
uint64_t balance = uint64_t(-18446744073709551610);  
```
结果：Verifying mint proof successfully!

因为-18446744073709551610补码为6 且2<6，2+6=8

但是，由于value_s 和 balance为所有人都知道的参数变量，所以该问题可以避免。
***
利用以下初始值能验证mint proof成功
```
uint256 sn_old = uint256S("123456");
uint256 cmtA_old = note_old.cm();
uint256 cmtA = note.cm();
uint64_t value = uint64_t(13); 
uint64_t value_old = uint64_t(6); 
uint64_t value_s = uint64_t(7);
uint64_t balance = uint64_t(30);
```
结果：Verifying mint proof successfully!!!
***
现改变sn_old（变为wrong_sn_old）再来验证proof
```
uint256 wrong_sn_old = uint256S("666");
uint256 cmtA_old = note_old.cm();
uint256 cmtA = note.cm();
uint64_t value = uint64_t(13); 
uint64_t value_old = uint64_t(6); 
uint64_t value_s = uint64_t(7);
uint64_t balance = uint64_t(30);
```
结果：Verifying mint proof unsuccessfully!!!
***
现改变cmtA_old（变为wrong_cmtA_old）再来验证proof
```
uint256 sn_old = uint256S("123456");
uint256 wrong_cmtA_old = note.cm();
uint256 cmtA = note.cm();
uint64_t value = uint64_t(13); 
uint64_t value_old = uint64_t(6); 
uint64_t value_s = uint64_t(7);
uint64_t balance = uint64_t(30);
```
结果：Verifying mint proof unsuccessfully!!!
***
现改变cmtA（变为wrong_cmtA）再来验证proof
```
uint256 sn_old = uint256S("123456");
uint256 cmtA_old = note_old.cm();
uint256 wrong_cmtA = note_old.cm();
uint64_t value = uint64_t(13); 
uint64_t value_old = uint64_t(6); 
uint64_t value_s = uint64_t(7);
uint64_t balance = uint64_t(30);
```
结果：Verifying mint proof unsuccessfully!!!
***