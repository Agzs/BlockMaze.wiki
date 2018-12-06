主要思想是先进行转账，然后更新账户余额，两个操作通过零知识证明确保无关联性。

将原来的单笔转账交易拆解成逻辑上的多笔交易，消除交易双方的关联性，然后使用零知识证明交易间存在关联性；

* Mint交易将明文的VNT余额转换为零知识余额
* Send交易将待转金额从A账户中扣除，转到一个随机地址上
* Update交易更新A账户余额
* Deposit交易将随机地址上的余额转入B账户名下，并更新余额
* Redeem：该操作将零知识余额转化为明文VNT余额。

### (一) 设计方案要点：
* 账户模式下采用MPT树记录最新的账户余额，与以太坊相同。账户余额有两种形式，第一种是明文形式的余额，任何人可见；第二种是零知识余额，只有账户所有人可见。
* 明文形式的VNT余额，包括矿工的奖励，可以转化为零知识余额。
* 余额与序列号关联，每次转账或收款，余额序列号将更新；序列号作为防止双花的关键手段。
* 从账户余额转出资金的交易，以及将收到的款项合并到当前余额的操作，都使用零知识证明完成。
* 转账时使用随机化的接收地址，防止收款账户被识别出来。

### (二) 详细方案：
####  Mint: 该操作将明文VNT余额转化为零知识余额。
假定账户A的VNT余额要转化为零知识余额，使用Mint进行转化：
```
          TxMint=(nonce, addr_A, value, sn_A_old, cmt_A, proof_m, sig_A).
```
其中各参数释义如下：
* nonce为随机数
* addr_A为A的账户地址
* `value`为被转化的VNT币值
* `sn_A_old`为A账户未执行`mint`操作前最新的序列号
* `cmt_A=SHA256(value_old+value | sn_A' | r_A')`为账户零知识余额,`r_A`为随机数
* `proof`为zk-SNARK零知识证明, 证明如下内容:
   ```
   cmt_A_old == SHA256(value_old | sn_A_old | r_A_old)
   cmt_A == SHA256(value_old+value | sn_A' | r_A')
   value < balance_A
   ```
* `sig`为A的数字签名。

最终，Mint操作后：
```
            Mint前账户A的余额情况：{balance_A, cmt_A_old};
            Mint后账户A的余额情况：{balance_A-value, cmt_A}
```

#### Send: 该操作为零知识余额转账操作。
假定账户A, B当前的零知识余额为cmtA, cmtB: 
```
                cmtA=SHA256(valueA | snA | rA)
                cmtB=SHA256(valueB | snB | rB)
```
A和B的公私钥分别是`(skA, pkA)`和`(skB, pkB)`. 
A对B进行转账，操作如下：
1. A选择一个随机数`sA`, 其对应的公钥为`R=sA*P`, `P`为区块链所使用的椭圆曲线的生成元；
2. 使用`Diffie-Hellman`密钥交换计算可得随机化公私钥为`(H(sA•pkB)+skB, H(sA•pkB)P+pkB) = (H(skB•R)+skB, H(skB•R)P+pkB) = (skB’, pkB’)`;
3. A产生转账交易:
```
                TxSend=(snA, cmts, R, auxA, proofs)
```
其中各参数释义如下：
* `cmts= SHA256(values | pkB’ | sns | rs | snA)`为新产生的余额。
* `R`为A选择的随机数的的公钥。
* `auxA=Enc_pkB' (values | sns | rs | snA)`为交易双方共享参数，用于接收方计算`cmts`。 
* `proofs`证明如下内容（灰色底色变量为隐藏变量，即witness）：
1) `cmtA=SHA256(valueA | snA | rA)`，并且snA所对应的账户余额valueA大于values；
2) `cmts=SHA256(values | pkB’ | sns | rs | snA)`。注意在这里pkB’未泄露给任何人，属于保密信息。然后，cmts使用默克尔树进行组织处理，记录在以rtcmt为树根的默克尔树上(记录在区块头部)。
>> Note: 转账交易产生后，A将该交易的hash通过链下告知B。转账交易记录在区块链上后，由于A的账户余额序列号已经被公开，不允许再使用（可看作被锁定），A需使用Update操作，根据TxSend使用一个新的序列号关联、更新自己的账户余额。

#### Update: 该操作让转账人(A)更新自己的余额，解锁账户余额。
对于记录在区块链上的转账交易`TxSend=(snA, cmts, R, auxA proofs)`, A作为转账人产生证明`proofu`,证明如下内容：
1) 存在一个`cmts=SHA256(values | pkB’ | sns | rs | snA)`记录在以`rtcmt`为根的默克尔树上，此处的参数为交易发起方(A)生成TxSend所缓存的参数；
2) A当前的账户余额为`cmtA=SHA256(valueA | snA | rA)`；注意cmts和cmtA之间使用了同样snA；
3) 更新后的账户余额为`cmt’A=SHA256(valueA-values | sn’A | r’A)`；

更新操作交易具体内容为：
```
              TxUpdate=(rtcmt, cmt’A, pkA, proofu)
```
最终矿工验证通过后将A的余额更新为`cmt’A`.

>> Note: 上述交易cmts通过snA关联cmtA，然后通过cmtA和cmts之间的value确定更新后的余额cmt’A.其中通过默克尔树隐藏了到底是哪个cmts，同时snA也隐藏起来，保护转账人的隐私。

#### Deposit: 该操作将接收到的款项存入收款人(B)的账户中。
B对于记录在区块链上的转账交易`TxSend=(snA, cmts, auxA, proofs)`, B作为收账人计算`skB’=H(skB•R)+skB, pkB’=H(skB•R)P+pkB)`; 然后使用`skB’`解密`Dec_skB' (auxA)=(values | sns | rs | snA)`，最后利用以上参数产生证明`proofd`, 证明如下内容：
1) 存在一个`cmts=SHA256(values | pkB’ | sns | rs | snA)`记录在以rtcmt为根的默克尔树上；
2) B当前的账户余额为`cmtB=SHA256(valueB | snB | rB)`；
3) 更新后的账户余额为`cmt’B=SHA256(valueB+values | sn’B | r’B)`；

存款操作交易具体内容为：
```
                    TxDeposit=(rtcmt, snB, cmt’B, pkB, pk’B, sigB, proofd)
```

最终矿工验证proofd的合法性，验证`sigB`是相对于公钥`pk’B`的合法签名，验证通过后将B的余额更新为`cmt’B`.

>> Note: 上述交易中，`cmts`中包含`pkB’`，收款人需产生对应的合法签名`sigB`才能将该款项存入B的账户中，并且`pkB’`仅限使用一次，即公布后不可再次使用。

* Redeem：该操作将零知识余额转化为明文VNT余额。
假定账户A的零知识余额转化为VNT余额，使用Redeem进行转化：
```
                    TxRedeem=(nonce, addr_A, sn_A_old, cmt_A, value, proof, sig).
```
其中各参数释义如下：
* nonce为随机数
* addr_A为A的账户地址
* `value`为明文的VNT币
* `sn_A_old`为A账户未执行`mint`操作前最新的序列号
* `cmt_A=SHA256(value_old+value | sn_A' | r_A')`为账户零知识余额,`r_A`为随机数
* `proof`为zk-SNARK零知识证明, 证明如下内容:
   ```
   cmt_A_old == SHA256(value_old | sn_A_old | r_A_old)
   cmt_A == SHA256(value_old-value | sn_A' | r_A')
   value < value_old
   ```
* `sig`为A的数字签名。

该Redeem操作将A的零知识余额转化为明文余额. proof为zk-SNARK证明，证明是value对应于cmt的零知识余额。

最终，Redeem操作后：
```
            Redeem前账户A的余额情况：{balance_A, cmt_A_old};
            Redeem后账户A的余额情况：{balance_A+value, cmt_A}
```

### (三) 简要分析：
#### 链上交易信息：
1) Mint: 将明文余额转化成零知识余额，这部分余额金额可见
2) Send: 可见信息为`TxSend=( snA, cmts, R, auxA,, proofs)`，其中`snA`是A的账户序列号，虽然该账户的零知识余额`cmtA=SHA256(valueA | snA | rA)`公开，但是局外人无法得知到底是哪一个账户的cmt对应snA(因为需要知道rA)。
3) Update: 可见信息为`TxUpdate=(rtcmt, cmt’A, pkA, proofu)`，其中rtcmt是公开的所有cmt构成的默克尔树的根，因此矿工或局外人仅知道A(pkA)的余额因为某个转账cmts减少了相应的金额，但是无法得知到底是哪一个转账交易cmts。
4) Deposit: 可见信息为`TxDeposit=(rtcmt, snB, cmt’B, pkB, pk’B, sigB, proofd)`，其中rtcmt是公开的所有cmt构成的默克尔树的根，因此矿工或局外人仅知道B(pkB)的余额因为某个转账cmts增加了相应的金额。
5) Redeem：将零知识余额转化成明文余额，这部分余额金额可见

#### (四) 小结：
* 在每个区块需要增加由cmts（由Send操作产生）构成的默克尔树，参考Zerocash的实现机制，其主要目的是隐藏更新、存入账户时cmts与转账人、收款人之间的关联关系；
* 需要产生多种不同的零知识证明: proof_s, proof_u, proof_d.等与之对应的，系统中需要增加多种不同的交易类型。
* 客户端(数字钱包)需要存储账户的序列号snA和随机数rA.
