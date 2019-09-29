# The Basics

### 1. Launch the Wallet

Download and extract the `GZV` program to a local directory, you'll get a `gzv_mac` folder, which contains the following files:

![folder](media/15471830377437/folder.jpg)

Launch your preferred terminal, and go to the `gzv_mac` directory:

```
cd /xx/xxx/gzv_mac
```

![cd](media/15471830377437/cd.jpg)

Run `wallet.sh` in terminal to launch the wallet program:

```
./wallet.sh
```

![wallet](media/15471830377437/wallet.jpg)

### 2. View Help

Once you are in the Wallet program, you can use the help command to view all available commands and their usages in the terminal:

```
help
```

![help](media/15471830377437/help.jpg)

### 3. Exit the Wallet

Use the `exit` command to quit the program:

```
exit
```

![exit](media/15471830377437/exit.jpg)



# Account

### 1. Create a New Account

In the terminal, use the `newaccount` command to create a new account (general account or miner's account):

Create a general account:

```
newaccount -password xxxx
```

![newaccount_not_miner](media/15471841862874/newaccount_not_miner.jpg)
Create a miner's account：

```
newaccount -miner -password xxxx
```

![newaccount](media/15471841862874/newaccount.jpg)

#### Tips：

- You can create multiple accounts, be sure to create a miner's account if you wish to join the TestNet mining;
- `xxxx` stands for your password, please safely keep your password as it will be required for token transfer, unlocking accounts and other sensitive operations;
- In the return message, the string shown after `"data"` is your wallet address;
- The private keys of your accounts are stored in the `keystore` folder, if you wish to use your account on another device, simply copy this folder to the corresponding path;

### 2. View the Local Account-list

Use the `accountlist` command to view all accounts stored on this device：

```
accountlist
```

![accountlist](media/15471841862874/accountlist.jpg)

#### Tips：

- All local accounts will be listed, including general accounts and miner's accounts;

### 3. Delete an Account

Use the `delaccount` command to delete the currently unlocked account：

```
delaccount
```

![delaccount](media/15471841862874/delaccount.jpg)

Tips：

- Your private keys are stored on your local device only, hence, deleted accounts cannot be recoverd if you don't have a backup of the current `keystore` folder;



# Transaction

### 1. Connect to a Node

Use the `connect` command to connect to a node:

```
connect -host https://api.jokechain.cc:8101 
```
> MainNet Node List：
> 
> https://api.jokechain.cc:8101
>
> https://api.ghostminer.in:8101
>
> https://api.firepool.pro:8101
> 
> TestNet Node List：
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

- Please connect to a node before checking the balance, transferring tokens or viewing information of the blockchain;
- You can choose from a total of 5 nodes, ranging from node1 to node5, simply replace the number in the previous command;

### 2. Apply for Test Tokens

Please contact our operations specialists and submit your account address.
Once we've received and verified your address, we'll send you 510ZV for testing purpose.
You can use the ZVChain Explorer to check your balance.

![brower](media/15471898748716/brower.jpg)

You can also use the `balance` command to check your balance in terminal.

### 3. Check Your Balance

Use the `balance` command to check your balance in terminal:

```
balance -addr 0xXXXXXXXXXXXXXXXXXXXXXXX
```

![balance](media/15471864169490/balance.jpg)

#### Tips：

- Make sure you're connected to a node before checking the balance;
- `0xXXXXXXXXXXXXXXXXXXXXXXX` stands for your address；
- In the return message, your balance is indicated after `"data"`;
- The balance of any new account is 0;

### 4. Unlock an Account

To secure your account, password is required before sensitive operations.
Use the `unlock` command to unlock a given account:

```
unlock -addr 0xXXXXXXXXXXXXXXXXXXXXXXX
```

![unlock](media/15471864169490/unlock.jpg)

#### Tips：

- `0xXXXXXXXXXXXXXXXXXXXXXXX` stands for your address；
- To guarantee account security, your account will only remain unlocked for 2 mintues, and will be automatically locked afterwards;
- You account must be unlocked before transferring tokens, viewing account details or deleting account;

### 5. Transfer

Use the `sendtx` command to transfer tokens to a receiving address:

```
sendtx -to 0xXXXXXXXXXXXXXXXXXXXXXXX -value TRANSFER AMOUNT  -gasprice GAS AMOUNT
```

![transfer](media/15471864169490/transfer.jpg)

#### Tips：

- Please make sure you're connected to a node;
- Token transfer is a sensitive operation, please unlock your account first;
- `0xXXXXXXXXXXXXXXXXXXXXXXX` stands for the target address, that is, the address of the receiving account;
- Please fill in specific numbers in `TRANSFER AMOUNT` and `GAS AMOUNT`;
- The minimum gas price is 1RA, 10<sup>9</sup>RA=10<sup>6</sup>kRA=10<sup>3</sup>mRA=1ZV



# View Blockchain Information

Below is the guide for using terminal commands to view blockchain information. Before viewing, please make sure you're connected to a node.

We also provide ZVChain Explorer with user-friendly interface for better user experience, please visit:

[ZVChain Explorer](https://explorer.taschain.cn/#/)

### 1. View Block Information

With the `block` command, you can look up the details of a specific block:

To view the details of a block with its block hash, run:

```
block -hash  BLOCK HASH
```

![block_by_hash](media/15471889227224/block_by_hash.jpg)

 To view the details of a block at a given block height, run:

```
block -height BLOCK HEIGHT
```

![block_by_height](media/15471889227224/block_by_height.jpg)

### 2. View Group Information

With the `groupheight` command, you can check the details of a group at a given group height:

```
groupheight GROUP HEIGHT
```

![groupheight](media/15471889227224/groupheight.jpg)

### 3. View Transaction Information

With the `tx` command, you can check the details of a specific transaction with its Tx hash:

```
tx -hash TX HASH
```

![tx](media/15471889227224/tx.jpg)