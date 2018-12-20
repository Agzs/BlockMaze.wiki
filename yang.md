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
在节点执行完某个操作后，退出控制台，再进去，接着下一步操作。  
ABCD四个节点互连，A作为矿工不参与交易：  
①，BCD执行均Mint操作，同时，A挖矿，proof都验证成功。 
②，exit 退出控制台，再进入。  
③，接着分别执行B send给C，C send给D,D send给B，同时A挖矿。  
④，exit 退出控制台，再进入。  
⑤，接着分别给 B C D执行update 操作，proof验证成功。  
***
测试4：  
常规正确步骤测试，成功！  
ABCD四个节点互连，A作为矿工不参与交易：  
①，BCD执行均Mint操作，同时，A挖矿，proof都验证成功。  
②，分别执行B send给C，C send给D,D send给B，同时A挖矿。  
③，节点C执行update操作，验证成功，执行deposite操作，验证成功。  
④，再次给C执行deposit操作，操作失败即正确结果。  
⑤，B再给C send一次，A挖矿，proof验证成功。  
⑥，同时，给节点C mint ，节点D update 。验证成功。