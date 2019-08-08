#交易相关操作
###1. 连接节点
在终端中使用 `connect` 命令可以连接到测试网节点：
```
connect -host node1.zvchain.io
```
![connect](../../media/15471864169490/connect.jpg)
> 节点 URL 列表：
>
> node1.zvchain.io
>
> node2.zvchain.io
>
> node3.zvchain.io
>
> node4.zvchain.io
>
> node5.zvchain.io

####Tips：

- 执行查询余额、转账、查询链信息时均需连接到节点；
- 你在测试过程中可以自由选择连接至 node1 至 node5 五个节点中的任意一个，只需替换上述命令中对应的节点URL 即可；

###2. 申请代币
通过社群联系 ZVchain 的运营同学，提交您的账户地址。

收到并核实您的账户地址后，我们将给您发送 501ZVC 用于测试。

申请成功后，您可以在 ZVchain 区块浏览器中查询账户余额。![brower](../../media/15471898748716/brower.jpg)

您也可以通过下一节介绍的 `balance` 命令通过终端查询您的账户余额。

###3. 查询余额
在终端中使用 `balance` 命令可以查询给定账户的余额：
```
balance -addr 0xXXXXXXXXXXXXXXXXXXXXXXX
```
![balance](../../media/15471864169490/balance.jpg)
####Tips：
-	查询账户余额前，请确保您已经连接到某一节点；
-	`0xXXXXXXXXXXXXXXXXXXXXXXX` 代表您的账户地址；
-	返回消息中，`“data”` 一栏的数值代表您的账户余额；
-	新建账户的余额为 0；

###4. 解锁账户
为保证您的账户安全，进行重要操作时需先解锁账户。

在终端中使用 `unlock` 命令可以解锁给定账户：

```
unlock -addr 0xXXXXXXXXXXXXXXXXXXXXXXX
```
![unlock](../../media/15471864169490/unlock.jpg)
####Tips：
- `0xXXXXXXXXXXXXXXXXXXXXXXX` 代表您的账户地址；
- 为确保您的账户安全，每次解锁将持续 2 分钟，超时将自动锁定；
- 转账、查看账户详细信息、删除账户等操作前须解锁账户；

###5. 转账
在终端中使用 `sendtx` 命令可以执行转账操作：

```
sendtx -to 0xXXXXXXXXXXXXXXXXXXXXXXX -value 转账金额  -gasprice GAS 价格
```
![transfer](../../media/15471864169490/transfer.jpg)
####Tips：
-	转账前，请确保您已经连接到某一节点；
-	转账为重要操作，请先使用 `unlock` 命令解锁转出账户；
-	`0xXXXXXXXXXXXXXXXXXXXXXXX` 代表目标地址，即接收转账的账户地址；
-	请在 `转账金额` 和 `GAS 价格` 处填入具体数字；
-	GAS 价格最小值为 1RA, 10<sup>9</sup>RA=10<sup>6</sup>kRA=10<sup>3</sup>mRA=1ZVC