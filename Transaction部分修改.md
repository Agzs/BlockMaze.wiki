```
eth.sendMintTransaction()
↓↓↓
func SendMintTransaction()    internal/ethapi/api.go
↓↓↓
args.toTransaction() //原字段写入
tx.SetTxCode()       //新添加字段Code写入
↓↓↓
func SetTxCode()   core/types/transaction.go

Transaction struct--txdata struct--code uint8(新添加字段Code)
```
```
eth.getTransaction()
↓↓↓
func GetTransactionByHash()   internal/ethapi/api.go
↓↓↓
ReadTransaction()
newRPCTransaction()
↓↓↓
tx.GetTxCodeStr()  core/types/transaction.go

RPCTransaction struct --code string(新添加字段Code)
```