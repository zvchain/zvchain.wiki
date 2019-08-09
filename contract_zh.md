# 智能合约概述

### 1.账户

两类账户（它们共用同一个地址空间）： 外部账户 由公钥-私钥对（也就是人）控制； 合约账户 由和账户一起存储的代码控制.
外部账户的地址是由公钥决定的，而合约账户的地址是在创建该合约时确定的（这个地址通过合约创建者的地址和从该地址发出过的交易数量计算得到的，也就是所谓的“nonce”）
无论帐户是否存储代码，这两类账户对 TVM 来说是一样的。
每个账户都有一个键值对形式的持久化存储。其中 key 和 value 的长度都是256位，我们称之为 存储 。
此外，每个账户有一个代币余额（ balance ），余额会因为发送包含代币的交易而改变。

### 2.交易

交易可以看作是从一个帐户发送到另一个帐户的消息。它能包含数据和ZV币。

如果目标账户含有代码，此代码会被执行，并以 payload 作为入参。

如果目标账户是零账户，此交易将创建一个新合约 。

合约地址是通过合约创建者的地址和从该地址发出过的交易数量(nonce)计算得到的。这个用来创建合约的交易的 payload 会被转换为 TVM 字节码并执行。执行的输出将作为合约代码被永久存储。这意味着，为创建一个合约，你不需要发送实际的合约代码，而是发送能够产生合约代码的代码。

### 3.发布合约

### 4.调用合约



# 虚拟机

### 1.与标准Python差异

##### ZV虚拟机，是轻量级的Python解释器，并且针对智能合约使用场景，做了针对性优化、裁剪、改动。

###### 禁止使用float类型

禁止声明和定义float类型，除法使用"地板除"策略。

```python
# 标准Python
foo = 0.123 # foo = 0.123
foo = 1/2 # foo = 0.5
foo = 1//2 # foo = 0
# TvmPython
foo = 0.123 # Error
foo = 1/2 # foo = 0
foo = 1//2 # foo = 0
```

###### 禁止使用IO相关功能。io module

###### 禁止使用线程功能。threading module

###### 禁止使用eval、exec功能。

###### 禁止使用网络相关功能。sockect module

###### 禁止使用os module。



### 2.Gas体系

##### Tvm合约的运行资源，使用Gas机制，执行合约时需要预付Gas。

###### Gas表

|             | Gas               | 单位 |
| ----------- | ----------------- | ---- |
| 执行时间    | 1                 | 微秒 |
| 写入Block   | 1.9073486328125   | byte |
| 内存使用    | 0.03814697265625  | byte |
| 写入日志    | 0.095367431640625 | byte |
| 写入stateDB | 0.3814697265625   | byte |
| 交易        | 1000.54321289062  | Gas  |



### 3.生命周期

_\_init\_\_ 方法只在合约部署时执行一次，合约调用时不会被执行。



### 4.内置变量

##### 合约运行时虚拟机内置的全局变量，携带当前调用的环境信息等。

###### this

\[str\] this 当前合约地址

###### msg

\[class\] msg 合约运行时信息

\[byte\] msg.data 调用合约时的附加信息

\[int\] msg.value 调用合约时，向合约转账的金额

\[str\] msg.sender 合约的调用者



### 5.ABI

描述合约的接口，包含可调用接口，可调用接口参数的个数、类型，合约调用过程中产生的事件。

##### 可调用接口

使用了@register.public**装饰器装饰的类成员函数，才可以被外部调用，且在输出的ABI文件里会对可调用接口进行描述。

##### 事件

```python
class Foo(object):
    def __init__(self):
        self.counter = 0
        
    @register.public(int)
    def add(self, number):
    	self.counter += number
    
```



### 6.ERC20

```python
from clib.zv_runtime.address_zv import Address
from lib.base.event import Event
from lib.base.utils_zv import *


class TokenERC20(object):
    def __init__(self):
        self.name = ""
        self.symbol = ""
        self.totalSupply = 0

        self.balanceOf = {}
        self.allowance = {}

    def _transfer(self, _from, _to, _value):
        if _to not in self.balanceOf:
            self.balanceOf[_to] = 0
        if _from not in self.balanceOf:
            self.balanceOf[_from] = 0
        # 接收账户地址是否合法
        require(Address(_to).invalid())
        # 账户余额是否满足转账金额
        require(self.balanceOf[_from] >= _value)
        # 检查转账金额是否合法
        require(_value > 0)
        # 转账
        self.balanceOf[_from] -= _value
        self.balanceOf[_to] += _value
        Event.emit("Transfer", _from, _to, _value)

    def transfer(self, _to, _value):
        self._transfer(msg.sender, _to, _value)

    def transfer_from(self, _from, _to, _value):
        require(_value <= self.allowance[_from][msg.sender])
        self.allowance[_from][msg.sender] -= _value
        self._transfer(_from, _to, _value)
        return True

    def approve(self, _spender, _value):
        if msg.sender not in self.allowance:
            self.allowance[msg.sender] = {}
        self.allowance[msg.sender][_spender] = _value
        Event.emit("Approval", msg.sender, _spender, _value)
        return True

    def approveAndCall(self, _spender, _value, _extraData):
        spender = Address(_spender)
        if self.approve(_spender, _value):
            spender.call("receive_approval", msg.sender, _value, this, _extraData)
            return True
        else:
            return False

    def burn(self, _value):
        #检查账户余额
        require(self.balanceOf[msg.sender] >= _value)
        self.balanceOf[msg.sender] -= _value
        self.totalSupply -= _value
        Event.emit("Burn", msg.sender, _value)
        return True

    def burnFrom(self, _from, _value):
        # if _from not in self.balanceOf:
        #     self.balanceOf[_from] = 0
        #检查账户余额
        require(self.balanceOf[_from] >= _value)
        require(_value <= self.allowance[_from][msg.sender])
        self.balanceOf[_from] -= _value
        self.allowance[_from][msg.sender] -= _value
        self.totalSupply -= _value
        Event.emit("Burn", _from, _value)
        return True
```



### 7.Event



### 8.合约数据存储

合约类的成员变量和值，会被永久存储到数据库中，合约执行前会恢复对应的值。

合约存储分为基础类型和map类型

- ##### 基础类型

  基础类型为**int**、**bool**、**str**，成员变量名长度需 **<= 32**

- ##### map类型

  map类型存储成员名长度需 **<= 45**，且key值只能使用**str**类型

  map类型存储支持嵌套，嵌套类型 **<=5** 层

  map类型存储需要使用**ZvCollectionStorage**类

```python
class Foo(object):
	def __init__(self):
        # 基础类型存储
        self.a = {"1":2,"2":3} # Error
        self.b = (1,2,3) # Error
        self.c = [1,2,3,4] # Error
        self.d = 1
		self.e = "abc"
		self.f = True
        # map类型存储
        self.g = ZvCollectionStorage()
        self.g[1] = "abc" # Error
        self.g["1"] = "abc"
		self.g["key1"] = "abc"
		self.g["key2"] = True
```



# SDK

### 1.api-account

**引入账户内置包**

```python
import account
```



**获取账户余额**

参数：账户地址

```python
account.get_balance(str) int
```



**合约转账**

参数：账户地址，金额

```python
account.transfer(str, int)         
```



**调用合约**

参数：合约地址，函数名，ABI

返回：调用结果

```python
account.contract_call(str, str, str)                     
```



### 2.api-block

**引入区块内置包**

```python
import block
```



**获取指定区块的区块哈希**

参数：区块编号

返回：区块哈希

```python
block.blockhash(int) str
```



**获取当前区块的矿工的地址**

返回：账户地址

```python
block.coinbase() str
```



**获取当前区块的难度值**

返回：难度值

```python
block.difficulty() int
```



### 3.api-time

**引入时间内置包**

```python
import time
```



**获取当前区块时间戳（同block.timestamp）**

返回：时间戳

```python
time.time() int
```



**一年的时间（365天），365 * 24 * 60 * 60**

```python
time.Year
```



**一个月的时间（30天），30 * 24 * 60 * 60**

```python
time.Month
```



**一个小时，60 * 60**

```python
time.Hour
```



**一周的时间，7 * 24 * 60 * 60**

```python
time.Week
```



**一天的时间，24 * 60 * 60**

```python
time.Day
```



**一分钟的时间，60**

```python
time.Minute
```



**一秒钟的时间**

```python
time.Second
```



**从0000-01-01到某时间的天数，可用于计算日期差**

```python
time.ymd2ord(year=2018, month=1, day=1)
```





# 智能合约示例

### 1.代币

```python
from lib.base.utils_zv import *
from lib.base.event import Event
from lib.erc20.token_erc20_zv import TokenERC20

# def tokenRecipient(_sender, _value, _tokenContract, _extraData):
#     require(_tokenContract == tokenContract);
#     require(tokenContract.transferFrom(_sender, address(this), 1));
#     uint256 payloadSize;
#     uint256 payload;
#     assembly
#     {
#     payloadSize: = mload(_extraData)
#     payload: = mload(add(_extraData, 0x20))
#     }
#     payload = payload >> 8 * (32 - payloadSize);
#     info[sender] = payload;

#
#


class BalanceDict():
    def __init__(self):
        self.data = {}

    def __getitem__(self, item):
        if item not in self.data:
            self.data[item] = 0
        return self.data[item]

    def __setitem__(self, key, value):
        self.data[key] = value

    def __delitem__(self, key):
        del self.data[key]

class MyAdvancedToken(TokenERC20):

    def __init__(self):
        super(MyAdvancedToken, self).__init__()

        self.sell_price = 100
        #Storage.register("sell_price")
        self.buy_price = 100

        self.frozenAccount = {}
        self.owner = ""

        self.sell_price = 100
        self.buy_price = 100
        self.name = "ZV"
        self.symbol = "%"
        self.totalSupply = 1000000
        self.balanceOf[msg.sender] = self.totalSupply
        self.owner = msg.sender

    def apply(self):
        pass

    # @property
    # def sell_price(self):
    #     self._sell_price = Storage.get("sell_price")
    #     return self._sell_price
    #
    # @sell_price.setter
    # def sell_price(self, value):
    #     self._sell_price = value
    #     Storage.put("sell_price", self._sell_price)
    #
    # @sell_price.deleter
    # def sell_price(self):
    #     Storage.delete("sell_price")
    #     self._sell_price = 0

    # def _transfer(self, _from, _to, _value):
    #     require(_to.invalid)
    #     if _from not in self.balanceOf:
    #         self.balanceOf[_from] = 0
    #     require(self.balanceOf[_from] >= _value)
    #     require(_value > 0)
    #     # require((_from not in self.frozenAccount) or (not self.frozenAccount[_from]))
    #     # require((_to not in self.frozenAccount) or (not self.frozenAccount[_to]))
    #     self.balanceOf[_from] -= _value
    #     if _to not in self.balanceOf:
    #         self.balanceOf[_to] = 0
    #     self.balanceOf[_to] += _value
    #     Event.emit("Transfer", _from, _to, _value)

    def mint_token(self, target, minted_amount):
        check_owner()
        if target not in self.balanceOf:
            self.balanceOf[target] = 0
        self.balanceOf[target] += minted_amount
        self.totalSupply += minted_amount
        Event.emit("Transfer", 0, this, minted_amount)
        Event.emit("Transfer", this, target, minted_amount)

    def freeze_account(self, target, freeze):
        check_owner()
        self.frozenAccount[target] = freeze
        Event.emit("FrozenFunds", target, freeze)

    def set_prices(self, new_sell_price, new_buy_price):
        check_owner()
        self.sell_price = new_sell_price
        self.buy_price = new_buy_price

    def buy(self):
        # 在call前已经完成扣款
        amount = msg.value / self.buy_price
        self._transfer(this, msg.sender, amount)

    def sell(self, amount):
        require(this.balance() >= amount * self.sell_price)
        self._transfer(msg.sender, this, amount)
        msg.sender.transfer(amount * self.sell_price)

    # def test(self):
    #     print("test")



# if __name__ == '__main__':
#     a = compile("a = 1",mode="single", filename="s.py")
#     print(a.co_code.decode("utf-8"))
```



### 2.猜拳

```python
from clib.zv_runtime import glovar
import block
import account

class ContractFingerGuessing():
    def deploy(self):
        self.games = {}

    @register.public(str, str, str)
    def make_gestures(self, session, account, gestures):
        if !self.games.has_key(session):
            self.games[session] = {}
        if len(self.games[session].items()) < 2:
            self.games[session].account.gestures = gestures
    
    @register.public(str)
    def game_result(self, session):
        if self.games.has_key(session):
            gestures_list = self.games[session].items()
            if len(gestures_list) == 2:
                a = gestures_list[0][1].gestures
                b = gestures_list[1][1].gestures
                if (a == "rock" && b == "scissors") || (a == "scissors" && b == "paper") || (a == "paper" && b == "rock"):
                    self.games[session].winner = gestures_list[0][0]
                else:
                    self.games[session].winner = gestures_list[1][0]
```



### 3.众筹

```python
from clib.zv_runtime import glovar
import account
import block

class CrowdFunding():
    def deploy(self):
        self.funding_goal = 10000
        self.funding = 0
        self.max_block_number = block.number() + 1000
        self.vote_dict = {}
        self.on_sale = True
        self.owner = glovar.msg.sender
 
    @register.public()
    def sale(self):
        if self.max_block_number < block.number():
            self.on_sale = False
        if not self.on_sale:
            raise Exception("not on sale")
        value = glovar.msg.value
        sender = glovar.msg.sender
        self.funding = self.funding + value
        if self.funding > self.funding_goal:
            value = self.funding_goal-self.funding
            self.on_sale = False
            account.transfer(sender, value)
            return
        balance = self.vote_dict.get(sender, 0)
        self.vote_dict[sender] = balance + value
        print(self.vote_dict)
 
    @register.public(str)
    def withdraw(self, addr):
        if self.owner != glovar.msg.sender:
            return
        if not self.on_sale and self.funding >= self.funding_goal:
            account.transfer(addr, self.funding)
 
    @register.public()
    def failed(self):
        if not self.on_sale and self.funding < self.funding_goal and self.funding >= account.get_balance(glovar.this):
            for k, v in self.vote_dict.items():
                account.transfer(k, v)
```

