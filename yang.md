测试1：

在节点A执行send操作后，在update之前，不能执行redeem操作：  
ABC三个节点互连：  
①，节点A mint  
②，A给B进行send操作，同时C挖矿，miner.start(),proof验证成功。  
③，节点A进行redeem操作，操作失败。cannot send RedeemTx after sendTx  
***
测试2：  
在节点A执行send操作后，在update之前，不能再次执行Mint操作：  
ABC三个节点互连：  
①，节点A mint  
②，A给B进行send操作，同时C挖矿，miner.start(),proof验证成功。  
③，节点A进行Mint操作，操作失败。cannot send MintTx after sendTx  
***
测试3：  
常规正确步骤测试，成功！  
ABCD四个节点互连，A作为矿工不参与交易：  
①，BCD执行均Mint操作，同时，A挖矿，proof验证成功。  
②，