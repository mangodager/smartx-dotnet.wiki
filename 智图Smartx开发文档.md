Smartx-dotnet Development Document

## 交易所接口
### 1.1.1 获取地址SAT交易数据列表
{cmd=transaction,address=xxxx,index=x}
成功返回带交易数据的数组。
失败或者无交易返回空数组。
例子：
https://wallet.smartx.one/satrpc/?v=1.0.0&cmd=transactions&address=fXDMHPEaxv6udVLBuBmjLKPscbNskTBXd&index=0

### 1.1.2查询地址的所有代币交易
{cmd=contract,address=xxx,index=x}
成功返回带有代币交易数据的数组。
失败或者无交易返回空数组。
例子：
https://wallet.smartx.one/satrpc/?v=1.0.0&cmd=contract&address=fXDMHPEaxv6udVLBuBmjLKPscbNskTBXd&index=0

### 1.1.3查询代币的简称
{cmd=callFun,consAddress=xxx,data=symbol()}
conAddress 是代币合约地址
成功返回代币简称。
失败或者无结果返回错误。
例子：
https://wallet.smartx.one/satrpc/?v=1.0.0&cmd=callFun&consAddress=iSA5ABcCBfr5DTFYoxyNPnLSckoWz4KSk&data=symbol()

### 1.1.4查询代币的总量
{cmd=callFun,consAddress=xxx,data=totalSupply()}
conAddress 是代币合约地址
成功返回代币总量。
失败或者无结果返回错误。
例子：
https://wallet.smartx.one/satrpc/?v=1.0.0&cmd=callFun&consAddress=iSA5ABcCBfr5DTFYoxyNPnLSckoWz4KSk&data=totalSupply()

### 1.1.5查询代币的全称
{cmd=callFun,consAddress=xxx,data=name()}
conAddress 是代币合约地址
成功返回代币全称。
失败或者无结果返回错误。
例子：https://wallet.smartx.one/satrpc/?v=1.0.0&cmd=callFun&consAddress=iSA5ABcCBfr5DTFYoxyNPnLSckoWz4KSk&data=name()

### 1.1.6查询地址所有币种余额
{cmd=getproperty,address=xxxx}
{"1":"SAT:281131.81851183:","2":"WF:666:Qz9h3zz7dpwPgvMukpy8cTXPq7yNFoKmq","3":"sETH:42270.0035:RtB92Jk6G6BSrqw42X9vvnJUKRS5y8bFz"}
1.为SAT主币余额。后面的为代币余额
例子：
https://wallet.smartx.one/satrpc/?v=1.0.0&cmd=GetProperty&address=fXDMHPEaxv6udVLBuBmjLKPscbNskTBXd

### 1.1.7查询地址的某种代币的所有交易
{cmd=gettransfers,address=xxx,index=第n笔交易,token=代币地址}
成功返回带有代币交易数据的数组。
失败或者无交易返回空数组。
例子：https://wallet.smartx.one/satrpc/?v=1.0.0&cmd=gettransfers&address=fXDMHPEaxv6udVLBuBmjLKPscbNskTBXd&index=0&token=iSA5ABcCBfr5DTFYoxyNPnLSckoWz4KSk

### 1.1.8查询交易信息
{cmd=TransferState,hash=xxxxxxxxx}
查询到交易返回信息
如果返回信息里面height>0，代表信息交易成功。
如果返回信息里面height=0，代表信息交易失败。
丢失或者未完成返回空
交易发送2分钟后还是返回空代表交易已经丢失。
注意：交易时间约为1分钟。所以在2分钟内交易返回空，可能代表交易未完成。
例子：https://wallet.smartx.one/satrpc/?v=1.0.0&cmd=TransferState&hash=edc81933a79706a0e4971f83672f7cd063eb03de9b18beac6de940e61dd37009

### 1.1.9根据高度获取出块信息
{cmd=getnearblock,browserIndex=xxxx}(browserIndex代表高度)
成功返回包括该高度在内的20高度块信息 。0会从当前高度开始返回20个高度块
失败返回空数组
例子：
https://wallet.smartx.one/satrpc/?v=1.0.0&cmd=getnearblock&browserIndex=59956

### 1.1.10根据hash获取区块信息
{cmd=block-by-hash,hash=xxxxxxxx}
成功返回块信息
失败返回false
注：如果想查询交易具体在那个区块，首先获取交易所在高度，然后获取高度+1的区块hash，然后利用此hash，查询出此主块所有的链接块的hash，然后再遍历所有链接区块的信息的交易，就能知道交易打包在哪个块。
例子：
https://wallet.smartx.one/satrpc/?v=1.0.0&cmd=block-by-hash&hash=00000000d1c11eea5fbf587d51293350b238b76cb671afcd860b9182fb814c3c

### 1.1.11发送普通SAT交易
#### 1.1.11.1获取nonce值
{ cmd=genonce,address=xxxx}
成功返回nonce值
失败或者无交易历史返回nonce值0
例子：
https://wallet.smartx.one/satrpc/?v1.0.0&cmd=getnonce&address=fXDMHPEaxv6udVLBuBmjLKPscbNskTBXd

#### 1.1.11.2填写信息,发送交易
{cmd=transfer,type=transfer,hash=xxxxx,nonce=xx,addressIn=发送地址,addressOut=接收地址,amount=交易金额,data=,depend=,timestamp=世界时间,sign=xxxx}
发送交易成功返回success值true代表入链了
发送交易失败返回success值false 代表交易未入链，rel值代表失败原因。

注意：
1.普通交易data和depend 空字符串即可
2.nonce值获取之后要加一
3.nonce值是交易成功后面才会增加，如果需要连续转账需要在本地记录nonce值	的变化，然后每次交易入链成功后进行添加。
4.timestamp世界时间戳
5.信息填写如下图。remarks为备注信息可填写。最后按照transferdata发送。

![](http://106.75.144.161/txhash.png)

