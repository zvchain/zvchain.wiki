# 准备工作

[查看gzv挖矿程序参数详解](https://github.com/zvchain/zvchain/wiki/miner_params_and_config_zh#miner启动参数详解)

### 特别说明：一个ip启动多个挖矿节点可能会有通讯异常，请知晓

### 1. 启动钱包程序

将 `GZV` 程序包下载到本地并解压后，您将得到一个 `gzv_***` 文件夹，根据平台不同，文件夹名略有差异，解压后的文件包含gzv, miner.sh/miner.bat, wallet.sh/wallet.bat，测试网还包含配置文件genesis_group.info，zv.ini。

运行终端（Terminal），并进入 `gzv_mac` 文件夹所在的目录：

```
cd /xx/xxx/gzv_mac
```

![cd](media/15471830377437/cd.jpg)
mac/linux用户运行 `wallet.sh` 即可进入钱包程序（windows用户请运行wallet.bat文件），请在终端中输入:

```
./wallet.sh
```

![wallet](media/15471830377437/wallet.jpg)

### 2. 创建矿工账户

在终端中输入 `newaccount` 命令即可创建矿工账户：

```
newaccount -miner -password xxxx
```

![newaccount](media/15471841862874/newaccount.jpg)

#### Tips：

- `xxxx` 代表您的密码，后续转账、解锁账户等操作均需输入该密码，请牢记该密码;
- 返回消息中，`“data”` 一栏后的字符串为您的钱包地址（不含引号）；
- 账户的私钥信息存放在生成的 `keystore` 目录下，如果需要在其他电脑上使用该帐号，需要将该目录拷贝至对应位置；

### 3. 退出钱包程序

使用 `exit` 命令退出钱包程序，请在终端里输入:

```
exit
```

![exit](media/15471830377437/exit.jpg) 



# 成为矿工

### 1. 角色说明

ZVchain矿工有两种角色：`提案矿工` 和 `验证矿工`。

提案矿工负责出块，验证矿工以组的形式负责对提案矿工出的块进行合法验证，获得的收益。

### 2. 启动挖矿脚本

a. windows用户请进入gzv_windows目录，把miner.bat文件中1%修改为准备工作中创建账户的密码后保存，然后启动miner.bat程序同步数据

b. Mac/linux请运行终端（Terminal），并进入 `gzv_mac/gzv_linux` 文件夹所在的目录：

```
cd /xx/xxx/gzv_mac
```

![cd](media/15471830377437/cd.jpg)

然后运行 `miner.sh`：

```
./miner.sh xxxx
```

#### Tips：

- `xxxx` 代表您的密码

### 3. 等待账本同步

运行对应的矿工程序后，系统会自动同步账本，请等待同步完成。
![wait_sync](media/15471825620690/wait_sync.jpg)

### 4. 手动质押 

账本同步完成后，手工质押，具体请参考[矿工操作](#矿工操作) 的"手动矿工质押"部分。

#### Tips：

- 申请提案节点可不用等数据同步完成直接质押，申请验证矿工请一定确保数据同步完成后再申请质押，否则有账号质押状态冻结风险

### 5. 开始挖矿

质押代币成功，且账本同步完成后，系统会自动接入ZV测试网进行挖矿。

待程序执行一段时间之后，您可以在 [ZVchain区块浏览器](https://explorer.zvchain.io/#/) 中输入自己的矿工地址，查看自己的挖矿参与情况及账户余额。



# 矿工操作

如果您不是很明确知道以下操作的含义，请咨询我们。

以下操作均在 `GZV` 程序中执行，您可以通过终端运行 `wallet.sh` （windows用户wallet.bat）来启动 `GZV` 程序。

> 注意：执行以下操作前，请确认已经连接（connect）节点，并解锁（unlock）需要操作的目标账户。



### 1. 查看交易是否已成功执行

在进行以下每一步操作后，您可以使用 `receipt` 命令查看每一步操作的执行情况。

```
receipt -hash 交易哈希
```

![sc0](media/minerop/sc0.jpg)

命令参数：

- `-hash`: 所查询交易的交易哈希值；

返回说明：

- Receipt的status字段：1或其他非0值-执行失败，0-执行成功

### 2. 手动矿工质押

您需要使用 `stakeadd` 命令，完成 ZV 质押，以加入挖矿。

```
stakeadd -type 矿工类型 -value 质押金额 -gaslimit 5000
```

![src1](media/minerop/src1.jpg)

命令参数：

- `-gaslimit`: GAS 设置，默认3000;
- `-gasprice`: GAS 价格，默认500RA，必须带单位RA, kRA, mRA, ZVC，单位不区分大小写;
- `-type`: 申请类型，0=验证节点，1=提案节点，默认0；
- `-value`: 质押金额，默认500ZVC，不可带单位，必须是ZVC；
- `-target` : 被质押的矿工地址，默认为unlock矿工地址；



### 3. 退出挖矿

如果您希望终止挖矿，请可以使用 `minerabort` 命令申请退出。

```
minerabort -type 申请类型
```

![sc2](media/minerop/sc2.jpg)

命令参数：

- `-gaslimit`: GAS 设置，默认3000；
- `-gasprice`: GAS 价格，默认500RA，必须带单位RA, kRA, mRA, ZVC，单位不区分大小写；
- `-type`: 申请类型，0=验证节点，1=提案节点，默认0；



### 4. 查询矿工信息

您可以通过 `minerinfo` 命令查询矿工详情，包括当前矿工身份，及挖矿退出进度等。

```
minerinfo -addr 矿工地址
```

![sc4](media/minerop/sc4.jpg)

命令参数：

- `-addr`: 矿工地址；
- `-detail`:  all表示所有，给定地址时展示给定地址对应的质押信息详情；

### 5. 减少质押

如果您有已质押的数量想退出一部分，您可以通过 `stakereduce` 命令

```
stakereduce -target 矿工地址 -type 申请类型 -value 取消质押金额 -gaslimit 5000
```

![src2](media/minerop/src2.jpg)
命令参数：

- `-gaslimit`: GAS 设置，默认3000；
- `-gasprice`: GAS 价格，默认500RA，必须带单位RA, kRA, mRA, ZVC，大小写不敏感；
- `-target`: 被质押的矿工地址，默认为unlock矿工地址；
- `-type`: 申请类型，0=验证节点，1=提案节点，默认0；
- `-value`: 取消质押数量，默认0；

### 6. 质押退回

成功减少质押，且等候两天后，您可以使用 `stakerefund` 命令申请退回已经被减少的矿工质押至账号内。

```
stakerefund -type 申请类型
```

![src3](media/minerop/src3.jpg)

命令参数：

- `-gaslimit`: GAS 设置，默认3000；
- `-gasprice`: GAS 价格，默认500RA，必须带单位RA, kRA, mRA, ZVC，大小写不敏感；
- `-target`: 退回被质押的矿工地址，默认为unlock矿工地址；
- `-type`: 申请类型，0=验证节点，1=提案节点，默认0；

### 7. 查看验证节点组相关信息

您可以使用 `groupcheck` 命令查看确认验证节点所在的组信息情况

```
groupcheck -addr 矿工地址
```

![groupcheck](media/minerop/groupcheck.jpg)

命令参数：

- `-addr`: 矿工地址；

###### Tips：

- current_group_routine标识当前验证节点是否正处于建组过程中，selected为true表示被选中
- joined_living_groups标识当前验证节点已加入的有效组


# 主网自动更新程序使用说明

自动更新程序包含在主网包gzv_***_v1.0.6.zip及以后的版本里，Mac/Linux为updater文件，windows为updater.exe文件，使用自动更新程序方法如下：

### 1. Mac/Linux用户请在终端运行 `./updater`

### 2. Windows用户请直接双击`updater.exe`文件，或命令行执行`updater.exe`

> 注意：执行自动更新操作前，请确认已停止挖矿程序，否则可能更新文件无法替换成功，或者替换了但是跑的程序并不是替换后的最新版。

> 说明：下载的最新包在update目录，被替换掉的文件备份在backup目录



# 常见问题答疑

ZVChain 区块链浏览器地址:https://explorer.zvchain.io/#/

### Q. ZVChain 挖矿需要怎样的配置要求?是 GPU 或 CPU 挖矿吗?

**A:**  ZVChain采用的是POS共识机制，所以不拼算⼒，对电脑配置没有过高的要求，早期普通电脑即可挖矿。但随着数据的累积，我们建议硬件及网络配置的情况如下:

1. CPU主频 ≧ 2.1GHz

2. 可用内存 ≧ 4G

3. 可⽤硬盘空间 ≧ 500G 

4. ⽹络带宽 ≧ 50Mbps

    

### Q:ZVChain 支持哪些系统?有什么要求?

**A:**  根据自己的操作系统，可至 ZVChain 官网下载对应程序，包含 Linux、macOS、Windows。其中 Windows ⽤户要求 64 位以上操作系统。



### Q：ZVChain的验证矿工及提案矿工有什么区别？

**A:**  ZVChain为POS共识机制，故质押多少对出块几率的影响较大。其中提案矿工质押越大，被选中的几率更高，收益也更大；相比而言，验证矿工质押的影响相对小一些，对于新人矿工可先行选择做验证矿工进行币的早期积累。其中程序中type 0=验证矿工，type 1=提案矿工。



### Q：ZVChain一个块的奖励有多少？

**A:**  ZVChain的挖矿奖励会根据块高进行调整，不做固定收益。矿工可至“区块链浏览器”查看每个块的奖励。



### Q：ZVChain后期挖矿大概会占用多少内存？

**A:**  前期交易量少的情况2g以内即可，当交易量增加时内存会不断增加，预计在8g以内。



### Q：一台电脑可以同时开多个挖矿程序吗？

**A:**  可以。条件是： 需在不同工作目录使用不同账号进行挖矿。但请注意，当电脑配置或网络不佳时，开多个可能效果更差；另外，启动节点时需加端口号参数把端口号错开。
1. mac/linux修改文件miner.sh在`./gzv miner***` 这行后面加端口号（具体值请自行错开），类似：

`./gzv miner --chainid 1 --password 12345 --port 8102`

2. windows修改文件miner.bat在`gzv.exe miner **`这行加端口号，具体值请自行错开，类似：

`gzv.exe miner --chainid 1 --password 12345 --port 8102`

`pause`

 

### Q：多台电脑同时挖一个地址可以吗？

**A:**  不可以，启动便会提示错误。

 

### Q：我如何可以查看挖矿收益？

**A:**  收益查看方式可在区块链浏览器输入地址进行查看，也可以使用balance命令进行余额查询。

 

### Q：为什么我的账户会被冻结？应该如何解冻？

**A:**  查询矿工信息"miner_status"显示状态为“frozen“即为账户已被冻结，常见的冻结原因：

1. 是因为“没完成同步”就进行了质押，这样会在建组时候被判定为不在线而被冻结；
2. 账号余额留的太少不够建组交易费的，建议用户账号保留0.5个ZVC；
3. 网络不佳，即“向你发出建组请求时未及时响应”导致冻结；

冻结之后的操作方法如下：

1. 等待一个小时后先minerabort暂停挖矿，恢复矿工状态至“prepared”，
2. stakeadd （已经质押500个的，不增加质押的可以直接设置-value 0个币）进行重新激活矿工状态至“normal”。

**Tips:**  发送暂停挖矿和增加质押时请确保本地数据同步已完成，否则可能建组响应不及时被再次冻结。

 

### Q：为什么交易成功了但是对应数据没变？

**A:**  请先用 “tx -hash 交易地址 -executed” 查询发送交易是否已经上链，然后确认上链后交易执行的结果具体成功还是失败。有些特殊交易有时间限制，执行时请特别注意，如：

1. 矿工账号冻结一小时后才能操作minerabort暂停挖矿，在一小时内所有矿工质押相关操作均不被允许执行；
2. 矿工质押减少命令stakereduce执行成功的2天后才能执行stakerefund把减少的质押回退账号；
3. 验证节点要所有活跃组均退出后才能stakereduce所有质押币值。

 

### Q：发送交易报“tx exist in *”类型错误如何处理？

**A:**  交易发命令时请指定gaslimit与gasprice值，如果还报重复，请修改gaslimit或gasprice的值再次发送（如 gaslimit 和 gasprice 尾数进行调整，加1或者减1，重新再发，这样就可以避免了）。

 

### Q：矿工正常（normal）状态下如何退回所有的质押？

**A:**  请按下面步骤执行：

1. 先执行minerabort暂停挖矿;
2. 然后“ stakereduce -target 矿工地址 -type 申请类型 -value 取消质押金额 -gaslimit 5000 ” 进行减少质押（注意验证矿工的质押若全部退回需保证其加入的验证组均已解散失效）。
3. 最后等待2天后执行 “stakerefund -type 申请类型” 退回质押金额到账户。

**Tips：**  注意每一步的操作请使用tx命令查询交易具体执行结果，确保之前步骤都执行成功后再执行下一步。

 

### Q：我是验证矿工，为什么我没有收益？

**A:**  请按下面步骤检查确认节点是否正常：

1. 首先使用minerinfo查询账号矿工状态是否正常；
2. 其次使用groupcheck查询确认节点账号是否已加入验证组，且有效的工作组；
3. 确认自己所在组是否已经在工作了（节点所在组的生效高度work_height和解散高度dismiss_height）；
4. 最后确认自己节点网络通讯是否都正常，目前每个块选取验证组前51%响应的验证矿工进行奖励，其中竞争验签的矿工收益与网速有直接关系。
5. 最后先通过ZVChain浏览器现行查看目前竞争情况，可以质押中位数、质押平均数作为参考项。以验证矿工为例，在PoS挖矿机制中质押越多则进组概率越高，若一直未能进组则需考虑增加质押。而一旦进组，组员仅有51%才能获得验证奖励，故需要保持网络良好，抢夺验证机会

 

### Q：为什么我启动挖矿后本地一直不同步块高，显示"your router does not support NAT traversal, please upgrade your router."错误信息？
**A:**  块高无法同步，且显示红框中提示则表示您的路由器不支持NAT穿透，建议更换路由器。其中ZVChain支持市面上大部分路由器，故建议使用常见路由器，小众路由器可能出现NAT无法穿透的情况