#账户操作

###1. 创建账户
在终端中输入 `newaccount` 命令即可创建新账户（普通账户及矿工账户）：

创建普通账户：
```
newaccount -password xxxx
```
![newaccount_not_miner](../../media/15471841862874/newaccount_not_miner.jpg)
创建矿工账户：

```
newaccount -miner -password xxxx
```
![newaccount](../../media/15471841862874/newaccount.jpg)

####Tips：
- 您可以创建多个账户，如果想参与挖矿，请务必创建一个矿工账户；
- `xxxx` 代表您的密码，后续转账、解锁账户等操作均需输入该密码，请牢记该密码；
- 返回消息中，`"data"` 一栏后的字符串为您的钱包地址（不含引号）；
- 账户的私钥信息存放在生成的 `keystore` 目录下，如果需要在其他电脑上使用该帐号，需要将该目录拷贝至对应位置；



###2. 查询本地账户列表
在终端中使用 `accountlist` 命令即可查询本地存储的所有账户：
```
accountlist
```
![accountlist](../../media/15471841862874/accountlist.jpg)
####Tips：
-	该操作会显示本地存储的所有账户地址，包含普通账户和矿工账户；



###3. 删除账户
使用 `delaccount` 命令即可删除当前已解锁的账户：
```
delaccount
```
![delaccount](../../media/15471841862874/delaccount.jpg)

####Tips：

- 因用户私钥只保存在本地，如您未备份 `keystore` 文件夹，账户一旦删除将无法恢复；

