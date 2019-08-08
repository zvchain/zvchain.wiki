#查看链信息
以下为通过终端查看链信息的说明，查看链信息前，请确保您已连接到某一节点。

我们提供图形化的区块浏览器，可以提供更好的体验，请访问：

[ZVchain 浏览器](https://explorer.zvchain.io/#/)

###1. 查看块信息
通过 `block` 命令，您可以查看某一区块的详细信息，其中：

已知某一块的哈希值（hash），查询块信息：
```
block -hash 块哈希值
```
![block_by_hash](../../media/15471889227224/block_by_hash.jpg)
给定块高度（block height），查询块信息：

```
block -height 块高度
```
![block_by_height](../../media/15471889227224/block_by_height.jpg)
###2. 查看组信息
通过 `groupheight` 命令，您可以查看当前最高组信息：
```
groupheight
```
![groupheight](../../media/15471889227224/groupheight.jpg)

###3. 查看交易信息
通过 `tx` 命令，您可以查看某一交易的详细信息：
```
tx -hash 交易 HASH
```
![tx](../../media/15471889227224/tx.jpg)