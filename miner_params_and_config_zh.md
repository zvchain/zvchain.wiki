## miner启动参数详解



### 命令用法

```
gzv miner [<选项 参数>]
```

### miner命令选项

| 命令               | 解释                                                         |
| ------------------ | ------------------------------------------------------------ |
| `-h`, `--help`     | 帮助命令，同时也可以使用 `--help-long` 或者 `--help-man`<br><font color=green>*例：`--help`*</font> |
| `--config`         | 指定配置文件，默认读取当前目录下 `zv.ini` 文件,普通矿工保持默认即可。如想自定义挖矿配置，详见[配置文件参数详解](#配置文件参数详解)<br><font color=green>*例：`--config zv_new.ini`*</font> |
| `--pprof`          | gzv 程序的性能分析工具, 默认值为端口值为`23333`。矿工可通过访问 `localhost:23333/debug/pprof/` 来查看<br><font color=green>*例：`--pprof 12345`*</font> |
| `-k`, `--keystore` | 指定keystore文件，默认值为当前目录下名为 `keystore`的 文件夹<br><font color=green>*例：`--keystore keystore_new`*</font> |
| `--rpc`            | 选择rpc开放等级。共四个等级：`0`，`1`，`2`，`3`。高等级的向下兼容低等级的方法<br>`0`：默认值，默认只有本机可以访问，一般用来查看本机矿工挖矿程序运行状态<br>`1`：开放一般性的rpc服务，若要对外提供rpc服务，建议为该选项<br>`2`：针对区块链浏览器添加一些浏览器常用的方法<br>`3`：开发者等级，包含一些开发者常用的api<br><font color=green>*例：`--rpc 1`*</font> |
| `-o`, `--host`     | 挖矿监控/rpc服务host。默认值为`127.0.0.1`，当作为一个普通的矿工时保持该默认值即可。当需要提供rpc服务时需要手动指定为 `0.0.0.0`，并需要配合--rpc参数指定rpc开放等级<br><font color=green>*例：`--host 0.0.0.0`*</font> |
| `-p`, `--port`     | 挖矿监控/rpc服务port，默认值为 `8101`<br><font color=green>*例：`--port 8102`*</font> |
| `--cors`           | 跨域访问设置，默认值为`“”`，不允许访问，设置值为 `all` 则允许跨域访问<br><font color=green>*例：`--cors all`*</font> |
| `--privatekey`     | 可以直接输入私钥来启动挖矿程序而不需要keystore<br><font color=green>*例：`--privatekey 0xa665a45920422f9d417e4867efdc4fb8a04a1f3fff1fa07e998e86f7f7a27ae3`*</font> |
| `--password`       | keystore 文件的解密密码，默认值为`Zvc123`，如果指定 `--privatekey` 参数则可以忽略该参数<br><font color=green>*例：`--password ILoveZvc666!`*</font> |
| `--apply`          | 指定申请何种挖矿，`heavy` -> 提案矿工；`light` -> 验证矿工<br><font color=green>*例：`--apply heavy`*</font> |
| `--createaccount`  | 若keystore不存在时需要创建新账户时使用， 若存在keystore则忽略该命令<br><font color=green>*例：`--createaccount`*</font> |
| `--reset`          | 重置本地最高块的hash，后面加上目标区块的hash，一般用于硬分叉的场景<br><font color=green>*例：`--reset 0x3a0810a24caf2e4152e0f1983cbf6034173fc7afe26797a7ded718d297844489`*</font> |
| `--nat`            | 指定nat服务器的host，以便连接其他的节点，当指定`--test`时，会忽略该参数<br><font color=green>*例：`--nat nat.zvchain.io`*</font> |
| `--natport`        | 指定nat服务器的port，以便连接其他的节点，当指定`--test`时，会忽略该参数<br/><font color=green>*例：`--natport 3300`*</font> |
| `--test`           | 指定是否为测试模式,该模式下不连接任何在运行的网络，需要配合`--seed`参数使用，连入`--seed`参数指定的ip。当指定该参数时，会忽略`--nat`和`--natport`参数<br><font color=green>*例：`--test`*</font> |
| `--super`          | 需要结合`--test`和`--seed`参数使用，当指定该参数，会对外暴露`1122`端口，其他的节点会通过该端口连到本节点，默认为 `false`。<br><font color=green>*例：`--super`*</font> |
| `--seed`           | 网络初始化时连接的节点ip，当指定该参数时，需要配合`--test`参数使用。当指定的`--nat`和`--natport`时，会自动忽略该参数。<br><font color=green>*例：`--seed 127.0.0.1`*</font> |



### 配置文件参数详解

该配置文件对应上文中提到的 `--config` 参数对应的 `.ini` 文件

```ini
[gzv]
;指定的矿工地址，须在keystore中存在【不可忽略】
miner = zv123abc...

[chain]
;区块数据文件夹，默认值为当前目录下的 d_b
db_blocks = d_b

;验证节点发送组相关类型交易的gas price, 默认值为 2000
group_tx_gas_price = 2000

;验证节点发送组相关类型交易的gas limit, 默认值为 13000
group_tx_gas_limit = 13000

;提案节点设置允许打包的gas price 最小值
gasprice_lower_bound = 1

[consensus]
;创世组信息，默认值为 genesis_group.info
genesis_group_info = genesis_group.info
```



