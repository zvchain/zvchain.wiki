# 基本操作

### 1. 启动钱包程序

将 `GZV` 程序包下载到本地并解压后，您将得到一个 `gzv_***` 文件夹，以mac为例，包含如下图所示五个文件：
![folder](media/15471830377437/folder.jpg)
运行终端（Terminal），并进入 `gzv_mac` 文件夹所在的目录：

```
cd /xx/xxx/gzv_mac
```

![cd](media/15471830377437/cd.jpg)
运行 `wallet.sh` 即可进入钱包程序（windows用户请直接运行wallet.bat文件），请在终端中输入:

```
./wallet.sh
```

![wallet](media/15471830377437/wallet.jpg)

### 2. 查看帮助信息

进入钱包程序后，您可以使用 `help` 命令查看钱包程序的所有命令及其用法，请在终端里输入:

```
help
```

![help](media/15471830377437/help.jpg)

### 3. 退出钱包程序

您可以使用 `exit` 命令退出钱包程序，请在终端里输入:

```
exit
```

![exit](media/15471830377437/exit.jpg)


# 账户操作

### 1. 创建账户

在终端中输入 `newaccount` 命令即可创建新账户（普通账户及矿工账户）：

创建普通账户：

```
newaccount -password xxxx
```

![newaccount_not_miner](media/15471841862874/newaccount_not_miner.jpg)
创建矿工账户：

```
newaccount -miner -password xxxx
```

![newaccount](media/15471841862874/newaccount.jpg)

#### Tips：

- 您可以创建多个账户，如果想参与挖矿，请务必创建一个矿工账户；
- `xxxx` 代表您的密码，后续转账、解锁账户等操作均需输入该密码，请牢记该密码；
- 返回消息中，`"data"` 一栏后的字符串为您的钱包地址（不含引号）；
- 账户的私钥信息存放在生成的 `keystore` 目录下，如果需要在其他电脑上使用该帐号，需要将该目录拷贝至对应位置；

### 2. 查询本地账户列表

在终端中使用 `accountlist` 命令即可查询本地存储的所有账户：

```
accountlist
```

![accountlist](media/15471841862874/accountlist.jpg)

#### Tips：

- 该操作会显示本地存储的所有账户地址，包含普通账户和矿工账户；

### 3. 删除账户

使用 `delaccount` 命令即可删除当前已解锁的账户：

```
delaccount
```

![delaccount](media/15471841862874/delaccount.jpg)

#### Tips：

- 因用户私钥只保存在本地，如您未备份 `keystore` 文件夹且未记录自己账户的私钥，账户一旦删除将无法恢复；

### 4. 导出账户私钥

使用 `exportkey` 命令即可导出已解锁的指定账户的私钥：

```
exportkey -addr xxxx
```

#### Tips：
- `xxxx` 代表账号地址；
- 请谨慎保管私钥信息，一旦被他人知晓有账户被盗风险；


### 5. 导入账户私钥

使用 `importkey` 命令可导入私钥对应的帐户信息：

```
importkey -password xxxx -miner -privatekey %私钥信息%
```
#### Tips：
- `xxxx` 代表您的密码，后续转账、解锁账户等操作均需输入该密码，请牢记该密码；

# 交易相关操作

### 1. 连接节点

在终端中使用 `connect` 命令可以连接到节点：

```
connect -host https://api.jokechain.cc:8101 
```

> 主网节点列表：
> 
> https://api.jokechain.cc:8101
>
> https://api.ghostminer.in:8101
>
> https://api.firepool.pro:8101

> 测试网节点 URL 列表：
> 
> http://node1.zvchain.io:8101
>
> http://node2.zvchain.io:8101
>
> http://node3.zvchain.io:8101
>
> http://node4.zvchain.io:8101
>
> http://node5.zvchain.io:8101

#### Tips：

- 执行查询余额、转账、查询链信息时均需连接到节点；
- 你在测试过程中可以自由选择连接至 node1 至 node5 五个节点中的任意一个，只需替换上述命令中对应的节点URL 即可；

### 2. 申请代币

通过社群联系 ZVchain 的运营同学，提交您的账户地址。

收到并核实您的账户地址后，我们将给您发送 501ZVC 用于测试。

申请成功后，您可以在 ZVchain 区块浏览器中查询账户余额。![brower](media/15471898748716/brower.jpg)

您也可以通过下一节介绍的 `balance` 命令通过终端查询您的账户余额。

### 3. 查询余额

在终端中使用 `balance` 命令可以查询给定账户的余额：

```
balance -addr 0xXXXXXXXXXXXXXXXXXXXXXXX
```

![balance](media/15471864169490/balance.jpg)

#### Tips：

- 查询账户余额前，请确保您已经连接到某一节点；
- `0xXXXXXXXXXXXXXXXXXXXXXXX` 代表您的账户地址；
- 返回消息中，`“data”` 一栏的数值代表您的账户余额；
- 新建账户的余额为 0；

### 4. 解锁账户

为保证您的账户安全，进行重要操作时需先解锁账户。

在终端中使用 `unlock` 命令可以解锁给定账户：

```
unlock -addr 0xXXXXXXXXXXXXXXXXXXXXXXX
```

![unlock](media/15471864169490/unlock.jpg)

#### Tips：

- `0xXXXXXXXXXXXXXXXXXXXXXXX` 代表您的账户地址；
- 为确保您的账户安全，每次解锁将持续 2 分钟，超时将自动锁定；
- 转账、查看账户详细信息、删除账户等操作前须解锁账户；

### 5. 转账

在终端中使用 `sendtx` 命令可以执行转账操作：

```
sendtx -to 0xXXXXXXXXXXXXXXXXXXXXXXX -value 转账金额  -gasprice GAS 价格
```

![transfer](media/15471864169490/transfer.jpg)

#### Tips：

- 转账前，请确保您已经连接到某一节点；
- 转账为重要操作，请先使用 `unlock` 命令解锁转出账户；
- `0xXXXXXXXXXXXXXXXXXXXXXXX` 代表目标地址，即接收转账的账户地址；
- 请在 `转账金额` 和 `GAS 价格` 处填入具体数字；
- GAS 价格最小值为 1RA, 10<sup>9</sup>RA=10<sup>6</sup>kRA=10<sup>3</sup>mRA=1ZVC


# 查看链信息

以下为通过终端查看链信息的说明，查看链信息前，请确保您已连接到某一节点。

我们提供图形化的区块浏览器，可以提供更好的体验，请访问：

[ZVchain 浏览器](https://explorer.zvchain.io/#/)

### 1. 查看块信息

通过 `block` 命令，您可以查看某一区块的详细信息，其中：

已知某一块的哈希值（hash），查询块信息：

```
block -hash 块哈希值
```

![block_by_hash](media/15471889227224/block_by_hash.jpg)
给定块高度（block height），查询块信息：

```
block -height 块高度
```

![block_by_height](media/15471889227224/block_by_height.jpg)

### 2. 查看组信息

通过 `groupheight` 命令，您可以查看当前最高组信息：

```
groupheight
```

![groupheight](media/15471889227224/groupheight.jpg)

### 3. 查看交易信息

通过 `tx` 命令，您可以查看某一交易的详细信息：

```
tx -hash 交易 HASH
```

![tx](media/15471889227224/tx.jpg)
