# 概览

### ZVChain 测试网 RPC 服务

ZVChain 对外提供 RPC 服务，用于查询链的相关信息，开发者可以根据 ZVChain 提供的 API 来构建第三方插件和开发 App。



##### 访问域名

ZVChain 提供如下域名，开发者可以任意选择一个域名进行访问：

> node1.zvchain.io
>
> node2.zvchain.io
>
> node3.zvchain.io
>
> node4.zvchain.io
>
> node5.zvchain.io
>
> 访问端口均为 8101



##### HTTP 参数

header 的 Content-Type 设置为 application/json

body 格式如下：

```json
{
 "method": "rpc method name",
 "params": "rpc parameter",
 "jsonrpc": "2.0",
 "id": "1"
 }
```



# RPC服务

### 1.余额查询

##### 根据账户地址查询该账户的余额

方法：`Gzv_balance`

参数：66位的账户地址

返回值：`result`中  `data`即为账户余额




### 2.块查询

##### 根据块高度查询该块的详细信息

方法：`Gzv_getBlockByHeight`

参数：块高度

返回值：`result` 中  `data` 即为块的详细信息

| **字段**     | **含义**       |
| ------------ | -------------- |
| height       | 块高度         |
| hash         | 块hash         |
| pre_hash     | 前一块hash     |
| castor       | 出块者地址     |
| group_id     | 验证组的组地址 |
| prove        | 出块凭证       |
| total_qn     | 累积权重       |
| qn           | 权重值         |
| transactions | 交易信息       |
| txs          | 交易数量       |
| state_root   | 状态树树根     |
| tx_root      | 交易树树根     |
| receipt_root | 收据树树根     |
| prove_root   |                |
| random       | 随机数         |



##### 根据块 hash 的详细信息

方法：`Gzv_getBlockByHash`

参数：块 hash

返回值：`result` 中  `data` 即为块的详细信息




### 3.块高度查询

##### 查询当前链的块高度

方法：`Gzv_blockHeight`

参数：无

返回值：`result` 中 `data` 即为当前链的块高度




### 4.组高度查询

##### 查询当前链的组高度

方法：`Gzv_groupHeight`

参数：无

返回值：`result` 中 `data` 即为当前链的组高度




### 5.nonce查询

##### 查询当前帐号的转账次数

方法：`Gzv_nonce`

参数：帐号地址

返回值：`result` 中 `data` 即为当前账户的转账次数




### 6.转账

方法：`Gzv_tx`

参数：交易的 json 串

```json
{
"Target":"0xed890e78fc5d07e85e66b7926d8370c095570abb5259e346438abd3ea7a56a8a",
"Value":5.5,
"Gas":100,
"GasPrice":100,
"TxType":0
"Nonce":1,
"Data":""
"Sign":"0xbe21483869c6a0ea1a5d316e149e2741d74c27212fe165603b3abb383e1f07d36efc9e08a5a1848bff00577498cc5ea7ae08ac07b96e913de95f2170420f36a400"
}"
```

```json
{\"target\":\"0xed890e78fc5d07e85e66b7926d8370c095570abb5259e346438abd3ea7a56a8a\",\"value\":1000000000,\"gas\":100,\"gasprice\":100,\"tx_type\":0,\"nonce\":2,\"data\":\"\",\"sign\":\"0xbe21483869c6a0ea1a5d316e149e2741d74c27212fe165603b3abb383e1f07d36efc9e08a5a1848bff00577498cc5ea7ae08ac07b96e913de95f2170420f36a400\"}"
```

`target`： 收款地址；

`value`：转账金额 单位为 ZV；

`gas`：gas limit；

`gasPirce`：gas pice 大小决定了交易是否能够被优先执行；

`txType`：交易类型，转账的交易类型为 0；

`nonce`：该帐号的转账计数，每转帐一次，该帐号 nonce+1；

`data`：交易的数据，转账交易为空；

`sign`：付款方签名；

返回值：`result` 中 `data` 即为该交易的 hash；




### 7.交易查询

##### 根据交易hash查询交易信息

方法：`Gzv_transDetail`

参数：交易 hash

返回值：`result` 中 `data` 即为该交易的详细信息

`source` 为付款方

`target` 为收款方

`value` 为转账金额，单位为RA




### 8.部署合约

方法：`Gzv_tx`

参数：交易的 json 串

```json
{
"Target":"0",
"Value":5.5,
"Gas":100,
"GasPrice":100,
"TxType":1
"Nonce":1,
"Data":"{code:"contract code",contract_name:"contract name"}"
"Sign":"0xbe21483869c6a0ea1a5d316e149e2741d74c27212fe165603b3abb383e1f07d36efc9e08a5a1848bff00577498cc5ea7ae08ac07b96e913de95f2170420f36a400"
}
```

部署合约其实是一中特殊的转账交易，`target` 为 0，`txType` 为 1，`data` 为合约内容，合约内容中 `code` 为合约代码，`contract_name` 为合约名字

```json
{\"target\":\"0\",\"value\":1000000000,\"gas\":500000,\"gasprice\":1,\"tx_type\":1,\"nonce\":2,\"data\":\"{\\\"code\\\":\\\"test contract code\\\\n\\\",\\\"contract_name\\\":\\\"test contract name\\\"}\",\"sign\":\"0x6e6bf40f098b2fdea71a26d7037875cd2a6f5f30644d272d6be033f7bb5c72c2764ce4e01fdb16d4c0bff73f2b57c97b0bad5376cc9169059d6eeba61ec6245100\"}
```

返回值：`data` 中的 `Contract Address` 即为合约地址




### 9.查看合约内容

方法：`Gzv_viewAccount`

参数：合约地址

返回值：返回中的 `data` 即为合约数据



# 本地钱包服务

### 1.GZV 控制台启用 RPC 服务

启动命令

```shell
gzv console -r <rpcport>
```

若不指定 `r` 参数，则不会启动 RPC 服务:

![clip_image001](media/rpc/clip_image001.png)



##### 目前支持的 RPC 接口：

###### 1. 交易签名接口

接口：http://127.0.0.1:8800 

方法：  POST                

Body：

```json
{
	"method": "GZVWallet_signData",//方法名，固定
	"params": //参数列表
		["source地址",
		"target地址",
		"source账号密码",  
		转账金额,（ZV单位，支持浮点数）
		gaslimit,
		"gasprice",（必须指定单位,如10kRA)
		交易类型 //0=普通转账交易，1=创建合约，2=call合约，3=分红交易
		nonce,
		data 
		],
	"jsonrpc": "2.0",
	"id": 1
} 
```



请求示例：

```json
{
        "method": "GZVWallet_signData",
        "params": ["0xb055a3ffdc9eeb0c5cf0c1f14507a40bdcbff98c03286b47b673c02d2efe727e",
               "0xf77fa9ca98c46d534bd3d40c3488ed7a85c314db0fd1e79c6ccc75d79bd680bd",
               "123",
               0.1,
               100,
               "1RA",
               0,
               1,
               ""
        ],
        "jsonrpc": "2.0",
        "id": 1
}
```



返回结果示例：

```json
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "message": "success",
        "status": 0,
        "data": {
            "target": "0xf77fa9ca98c46d534bd3d40c3488ed7a85c314db0fd1e79c6ccc75d79bd680bd",
            "value": 100000000,
            "gas": 100,
            "gasprice": 1,
            "tx_type": 0,
            "nonce": 1,
            "data": "",
            "sign": "0x180de856d17e0f041c090e8129b87547ac2b5f2e8c0b1cbe1583de0cb2b6b8244e6c6e60b7418e76d288c1b3b869760db2314abff6606bfc9597aa06a5ff089b00"
        }
    }
}
```