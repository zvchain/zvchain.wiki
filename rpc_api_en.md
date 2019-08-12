# Overview

#### ZVChain TestNet RPC Services A

ZVChain provides external RPC services for blockchain information enquiry.

Developers can build third-party plug-ins and dApps based on the APIs provided by ZVChain.

##### Access Domain

ZVChain provides the following domains, and developers can use any of them to access:

> node1.zvchain.io
>
> node2.zvchain.io
>
> node3.zvchain.io
>
> node3.zvchain.io
>
> node5.zvchain.io
>
> port: 8101



##### HTTP Parameters

The header's `content-type` should be set to `application/json`

Following is the format for `body`:

```json
{
 "method": "rpc method name",
 "params":"rpc parameter",
 "jsonrpc": "2.0",
 "id": "1"
 }
```



# RPC Services

### 1.Balance Enquiry

##### Get Account Balance by Account Address

Method: `Gzv_balance`;

Parameter: 66-bit account address;

Return: the account balance is shown under  `result` - `data`;




### 2.Block Enquiry

##### Get Block Details by Block Height

Method: `Gzv_getBlockByHeight`;

Parameter: block height;

Return: block details are shown under `result`  -  `data` ;

| **Field Name** | **Definition**                       |
| -------------- | ------------------------------------ |
| height         | Block height                         |
| hash           | Block hash                           |
| pre_hash       | Hash of the previous block           |
| castor         | Account address of the block creator |
| group_id       | Group address of the verifier group  |
| prove          | Block proof                          |
| total_qn       | Cumulative weight                    |
| qn             | Weight value                         |
| transactions   | Transaction datails                  |
| txs            | Number of transactions               |
| state_root     | Root of the state tree               |
| tx_root        | Root of the transaction tree         |
| receipt_root   | Root of the receipt tree             |
| prove_root     |                                      |
| random         | Random number                        |



##### Get Block Details by Block Hash

Method: `GZzvgetBlockByHash`;

Parameter: block hash;

Return: block details are shown under `result`  -  `data` ;



### 3.Block Height Enquiry

##### Get the Block Height of the Current Chain

Method: `Gzv_blockHeight`;

Parameter: n/a;

Return: the current block height is shown under`result` - `data`;



### 4.Group Height Enquiry

##### Get the Group Height of the Current Chain

Method: `Gzv_groupHeight`

Parameter: n/a

Return: the group height is shown uder `result` - `data`;




### 5.Nonce Enquiry

##### Get the Number of Transfers Made by the Current Account

Method: `Gzv_nonce`;

Parameter: account address;

Return: the number of all transfers made by the current account is shown uder `result` - `data`;



### 6.Transfer

Method: `Gzv_tx`

Parameter: the json string of the transaction;

```json
{
"Target":"0xed890e78fc5d07e85e66b7926d8370c095570abb5259e346438abd3ea7a56a8a",
"Value":5.5,
"Gas":100,
"GasPrice":100,
"TxType":0,
"Nonce":1,
"Data":"",
"Sign":"0xbe21483869c6a0ea1a5d316e149e2741d74c27212fe165603b3abb383e1f07d36efc9e08a5a1848bff00577498cc5ea7ae08ac07b96e913de95f2170420f36a400"
}
```

```json
"{\"target\":\"0xed890e78fc5d07e85e66b7926d8370c095570abb5259e346438abd3ea7a56a8a\",\"value\":1000000000,\"gas\":100,\"gasprice\":100,\"tx_type\":0,\"nonce\":2,\"data\":\"\",\"sign\":\"0xbe21483869c6a0ea1a5d316e149e2741d74c27212fe165603b3abb383e1f07d36efc9e08a5a1848bff00577498cc5ea7ae08ac07b96e913de95f2170420f36a400\"}"
```

- `target`: receiving address;
- `value`: transfer amount (unit: ZV);
- `gas`: gas limit;
- `gasPirce`: gas price determines whether the transaction will be executed first;
- `txType`: transaction type, for transfer, the transaction type is 0;
- `nonce`: the number of transfers made by the account, with every transfer transaction, the nonce of the accont grows by 1;
- `data`: data of the transaction, for transfer it is left blank;
- `sign`: signature of the sender;



Return: the hash of the  transaction is shown under `result` - `data`;




### 7.Transaction Enquiry

##### Get Transaction Details by Transaction Hash

Method: `Gzv_getTransaction`

Parameter: transaction hash

Return: the details of the transaction is shown uder `result` - `data`, in which:

- `source` indicates the sender;
- `target` indicates the receiver;
- `value` indicates the transfer amount (unit: RA);



### 8.Contract Deployment

Method: `Gzv_tx`;

Parameter: the json string of the transaction;

```json
{
"Target":"0",
"Value":5.5,
"Gas":100,
"GasPrice":100,
"TxType":1,
"Nonce":1,
"Data":"{code:'contract code',contract_name:'contract name'}",
"Sign":"0xbe21483869c6a0ea1a5d316e149e2741d74c27212fe165603b3abb383e1f07d36efc9e08a5a1848bff00577498cc5ea7ae08ac07b96e913de95f2170420f36a400"
}
```

Contract deployment is a special kind of transaction, whose `target` is 0，`txType` is 1, and `data` carries the content of the contract ( in which  `code` carries the code of the contract and `contract_name` the contract name).

```json
"{\"target\":\"0\",\"value\":1000000000,\"gas\":500000,\"gasprice\":1,\"tx_type\":1,\"nonce\":2,\"data\":\"{\\\"code\\\":\\\"test contract code\\\\n\\\",\\\"contract_name\\\":\\\"test contract name\\\"}\",\"sign\":\"0x6e6bf40f098b2fdea71a26d7037875cd2a6f5f30644d272d6be033f7bb5c72c2764ce4e01fdb16d4c0bff73f2b57c97b0bad5376cc9169059d6eeba61ec6245100\"}"
```

Return: the contract address is shown under `data` - `Contract Address`;




### 9.View Contract Content

Method: `Gzv_explorerAccount`;

Parameter: contract address;

Return: the contract content is shown under `data`;




#  Local Wallet Service

#### Enable RPC Service in GZV Console

Use the following command to enable RPC service:

```shell
gzv console -r <rpcport>
```

If parameter  `r` is not specified,  RPC service will not be enabled:

![clip_image001](media/rpc/clip_image001.png)



##### Available RPC Interface

###### 1. Tx Signature Interface

Interface: http://127.0.0.1:8800 

Methood: POST              

Body:

```
{
	"method": "GZVWallet_signData",//method name, fixed
	"params": //list of parameters
		["source address",
		"target address",
		"source account and passwrod",  
		transfer amount, (Unit: ZV, floating-point numbers supported)
		gaslimit,
		"gasprice",（unit must be specified, e.g., 10kRA)
		transaction type //0 = general transfer transaction，1 = create a contract，2 = call a contract，3 = dividend transaction
		nonce,
		data 
		],
	"jsonrpc": "2.0",
	"id": 1
} 
```



Sample request:

```json
{
        "method": "GZvWallet_signData",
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



Sample return:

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