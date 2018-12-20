Welcome to the VNT wiki!

主要使用以下几个分支：
- master: libsnark五大gadget完成的分支，包含subgadget
- az： 使用cgo连接go-ethereum和libsnark的分支
- at： 在az分支的基础上，修改测试过程中遇到的问题后，新形成的分支
- value_256bits： 实现libsnark中mint_gadget中value从64bits到248bits的修改
- final：在at分支的基础上，删除打印语句和无关packages后，形成的最终提交版分支