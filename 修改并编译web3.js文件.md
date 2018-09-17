go-ethereum的js交互是靠[web3.js](https://github.com/ethereum/web3.js)实现的。

`web3.js`文件在`go-ethereum/internal/jsre/deps/`目录下，修改完该文件后，需要打包，放到Go Ethereum里测试,以下就是编译过程说明：

1. 安装go-bindata
```
go get -u github.com/jteeuwen/go-bindata/...
```
配置`GOPATH`后，上述指令可在`Home`目录下执行，执行完该指令，将编译出`go-bindata`可执行文件了，位于`gopath/bin`目录下。

2. 编译web3.js
```
cd go-ethereum/internal/jsre/deps
go-bindata -nometadata -pkg deps -o bindata.go bignumber.js web3.js
```
该指令位于同目录下的`deps.go`的倒数第二行

3. 查看版本
```
运行geth命令行
web3.version.api
```
显示`web3.js`版本为`v0.20.1`，更多操作可参考[JavaScript API](https://github.com/ethereum/wiki/wiki/JavaScript-API)

3. 运行geth
```
编译go-ethereum
运行geth命令行，调用新修改添加的接口函数，比如某个交易
web3.version.api
```
显示`web3.js`版本为`v0.20.1`，更多操作可参考[JavaScript API](https://github.com/ethereum/wiki/wiki/JavaScript-API)


4. 参考

[JavaScript API中文文档](http://web3.tryblockchain.org/Web3.js-api-refrence.html)

[以太坊 web3.js 打包编译发布过程](https://blog.csdn.net/zhuweiqin2937/article/details/82532257)

[以太坊官方文档](https://github.com/ethereum/wiki/wiki)