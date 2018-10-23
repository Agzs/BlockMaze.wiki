StateTrie key-sha3  value rlp

TransactionTrie
ReceiptsTrie
```
//叶子节点(Leaf) 扩展节点(Extention) 分支节点(Branch)
// MPT-node分为4种类型
type (
	fullNode struct { //分支节点  fullNode本身不再需要额外key变量
		Children [17]node // Actual trie node data to encode/decode (needs custom encoder)
		flags    nodeFlag
	}
	shortNode struct { //shortNode.Val的类型来对应到底是叶子节点(valueNode)还是扩展节点(fullNode)
		Key []byte
		Val node
		//扩展节点，Val指向分支节点或者叶子节点
		//叶子节点，Val为rlp编码数据，key为该数据的hash
		flags nodeFlag
	}
	hashNode  []byte //fullNode或者shortNode对象的RLP哈希值
	valueNode []byte //叶子节点 不带子节点
)
```
```
type Trie struct {
	db           *Database   //lecelDB做KV存储
	root         node        //当前根节点
	originalRoot common.Hash //启动加载时候的hash，可以从db中恢复出整个trie

	// Cache generation values.
	// cachegen increases by one with each commit operation.
	// new nodes are tagged with the current generation and unloaded
	// when their generation is older than than cachegen-cachelimit.
	cachegen, cachelimit uint16 // cachegen 缓存生成值，每次Commit会+1
}
```

