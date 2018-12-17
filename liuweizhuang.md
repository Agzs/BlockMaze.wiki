```
测试1：
ABCD四个节点互连：
Mint：A（Mint），B（Mint），C（Mint），D（Mint）
Send：然后A给B 发送Send交易，B miner.start(),proof验证成功。A给C发送Send交易，proof验证失败，并打印：cannot Send SendTx after send。B给C 发送Send交易，C miner.start(),proof验证成功。C给D 发送Send交易，D miner.start(),proof验证成功。
Update：ABC进行Update操作，并用另外一个节点挖矿，proof验证成功。
Deposit：BCD进行Deposit操作，并用另外一个节点挖矿，proof验证成功。
Redeem：ABC进行Redeem操作，并用另外一个节点挖矿，proof验证成功。
```
***
```
测试2：
ABCD四个节点互连：
Mint：A（Mint），B（Mint），C（Mint），D（Mint）
Send：然后A给B 发送Send交易，B miner.start(),proof验证成功。B给C 发送Send交易，C miner.start(),proof验证成功。C给D 发送Send交易，D miner.start(),proof验证成功。
Update：ABC进行Update操作，并用另外一个节点挖矿，顺序为A，proof验证成功，A再进行Update，打印：updateTx must after sendTx, but last tx is not a sendTx。B进行Update操作，proof验证成功，C进行Update操作，proof验证成功。

```
