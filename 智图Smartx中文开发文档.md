Smartx-dotnet Development Document

## 1.1交易所接口

可以在任意的smartx节点中运行接口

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

例子：

https://wallet.smartx.one/satrpc/?v=1.0.0&cmd=callFun&consAddress=iSA5ABcCBfr5DTFYoxyNPnLSckoWz4KSk&data=name()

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

例子：

https://wallet.smartx.one/satrpc/?v=1.0.0&cmd=gettransfers&address=fXDMHPEaxv6udVLBuBmjLKPscbNskTBXd&index=0&token=iSA5ABcCBfr5DTFYoxyNPnLSckoWz4KSk

### 1.1.8查询交易信息
{cmd=TransferState,hash=xxxxxxxxx}
查询到交易返回信息
如果返回信息里面height>0，代表信息交易成功。
如果返回信息里面height=0，代表信息交易失败。
丢失或者未完成返回空
交易发送2分钟后还是返回空代表交易已经丢失。
注意：交易时间约为1分钟。所以在2分钟内交易返回空，可能代表交易未完成。

例子：

https://wallet.smartx.one/satrpc/?v=1.0.0&cmd=TransferState&hash=edc81933a79706a0e4971f83672f7cd063eb03de9b18beac6de940e61dd37009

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

例子:

https://wallet.smartx.one/satrpc/?v1.0.0&cmd=Transfer&type=transfer&hash=1eae44a31242e0652abbe3f97700e5632fb3a2d35ab4f38bab9ae9fb6e2fdefa&nonce=46&addressIn=fXDMHPEaxv6udVLBuBmjLKPscbNskTBXd&addressOut=SmSzHLGiU1LebriTB6nTRFPRjh9assNxp&amount=33.5845&data=&depend=&timestamp=1618299280797&sign=1367ac6c3ea63cd31cc39f642ebb5df63062afb6ec192240431938f05c90769205b1f6e52f232088763faafa61e176681c8d8af953d353c1be6b76e3acd9d503725f0e5441d677c2d012c8d934da3d79350cec02448347e14cf300e1f15df9c7&remarks=

rel:失败原因 ：
-1、节点无出块权限
-2、验签错误
-3、余额小于0.002,无法扣除手续费
-4、转出账户不存在
-5、转出余额不足
-6、小数点后位数超过8
-7、节点拥堵
-8、出入地址相同
-9、交易已存在
-10、转出地址无效
-11、交易包大小超过限制

### 1.1.12发送代币交易
1.获取nonce值

2.填写信息，发送交易

{cmd=transfer,type=contract,hash=xxxxx,nonce=xx,addressIn=发送地址,addressOut=代币合约地址,amount=,data=,depend=,timestamp=世界时间,sign=xxxx}
注意：代币交易与普通交易的区别

1.addressOut是代币合约地址不是接收地址

2.amount不需要填写,用空字符串

3.data需要填写，格式为data(“接收地址”,”数量”)。注意字符串里面需要带双引号

4.type是contract

例子：

https://wallet.smartx.one/satrpc/?v1.0.0&cmd=transfer&type=contract&hash=d41b4cb4e78d923f9255652f653db865fd0e030d3b9cceb9f434f0f2ae768e34&nonce=47&addressIn=fXDMHPEaxv6udVLBuBmjLKPscbNskTBXd&addressOut=Qz9h3zz7dpwPgvMukpy8cTXPq7yNFoKmq&amount=&data=transfer("dzY6xwsjF8WKS9xQn7x5D8SLL53PDbeX4","2")&depend=&timestamp=1618300612894&sign=1501cc1b4d7524721dbed943b7d4467795fa2f996fc3a9975ae6c267afc98b76f6bb8f3c63e5279a2c4a36295a7fecbd1dcb6ced42e73feea59eba7a14fc0703725f0e5441d677c2d012c8d934da3d79350cec02448347e14cf300e1f15df9c7&remarks=

### 1.1.13创建钱包
1.得到源代码wallet.js
https://github.com/mangodager/smartx-dotnet/blob/master/wwwroot/js/wallet.js

2.创建公私钥对及地址、私钥

wallet.js 中函数

创建公私钥对

Var Keypair = Wallet.CreateKeyPair(randomText);函数创建并返回公私钥对

获取地址

Var address = Wallet.ToAddress(Keypair.publicKey);函数获取地址

获取私钥

Var privateKey = Wallet.GetMnemonicWord(KeyPair);获取私钥

私钥获取公私钥对

Var Keypair =Wallet.ImportKeyPair(privateKey)

## 1.2其他接口

### 1.2.1获取全网信息
{cmd=global-info}
成功返回当前高度、全网难度、全网算力
例子：

https://wallet.smartx.one/satrpc/?v=1.0.0&cmd=global-info

### 1.2.2获取矿池节点信息
{cmd=rules}
成功返回矿池节点信息
失败返回空

例子：

https://wallet.smartx.one/satrpc/?v=1.0.0&cmd=rules

### 1.2.3获取在线备用矿池信息
{cmd=node,get=all}
成功返回在线节点信息数组
失败返回空数组

例子：

https://wallet.smartx.one/satrpc/?cmd=Node&get=all

### 1.2.4获取在线矿池节点信息
{cmd=state,style=2}
成功返回矿池节点信息
失败返回空数组

例子：

https://wallet.smartx.one/satrpc/?v=1.0.0&cmd=Stats&style=2

### 1.2.5获取矿工信息
{cmd=miner,Address=xxxx,transferIndex=0,transferColumn=10,minerIndex=0,minerColumn=10}
成功返回矿工信息
失败返回错误的矿工信息

例子：

https://wallet.smartx.one/satrpc/?v=1.0.0&cmd=miner&Address=fXDMHPEaxv6udVLBuBmjLKPscbNskTBXd&transferIndex=0&transferColumn=10&minerIndex=0&minerColumn=10

## 1.3矿池质押接口
### 1.3.1获取全部质押合约信息
{cmd=rules}
成功返回全部矿池节点质押信息

例子：

https://wallet.smartx.one/satrpc/?v=1.0.0&cmd=rules

年化：25228800/资金池 *100%

### 1.3.2获取地址质押合约信息
{cmd=GetLiquidity,Address=xxxx,Factory=Z7JGya4MY9XX16TUWvQd4Xa6ysFoZuPjK,Pair=PledgePair}
成功返回地址质押信息
失败或者没有质押返回空键值对

例子：

https://wallet.smartx.one/satrpc/?v=1.0.0&cmd=GetLiquidity&Address=fXDMHPEaxv6udVLBuBmjLKPscbNskTBXd&Factory=Z7JGya4MY9XX16TUWvQd4Xa6ysFoZuPjK&Pair=PledgePair

年化：同全部质押信息获取
占比：address的凭证/总凭证
我的资金：占比*资金池

### 1.3.3获取地址在某个质押合约的信息
{cmd=callFun,consAddress=合约地址, 
data=liquidityOf ("钱包地址","Z7JGya4MY9XX16TUWvQd4Xa6ysFoZuPjK")}

例子：

https://wallet.smartx.one/satrpc/?v=1.0.0&cmd=callfun&consAddress=gdnw9zpxekX2bRRH1i1Ws689efi83nS1S&data=liquidityOf("fXDMHPEaxv6udVLBuBmjLKPscbNskTBXd","Z7JGya4MY9XX16TUWvQd4Xa6ysFoZuPjK")

提示：钱包地址可填空，返回结果相当于在合约无数据。这样可查询合约数据

### 1.3.4获取地址在某个质押合约的信息
{cmd=callFun,consAddress=合约地址, 
data=liquidityOf ("钱包地址","Z7JGya4MY9XX16TUWvQd4Xa6ysFoZuPjK")}

例子：

https://wallet.smartx.one/satrpc/?v=1.0.0&cmd=callfun&consAddress=gdnw9zpxekX2bRRH1i1Ws689efi83nS1S&data=liquidityOf("fXDMHPEaxv6udVLBuBmjLKPscbNskTBXd","Z7JGya4MY9XX16TUWvQd4Xa6ysFoZuPjK")

提示：钱包地址可填空，返回结果相当于在合约无数据。这样可查询合约数据


### 1.3.5获取地址在某个质押合约的解除信息，用来进行取回判断
{cmd=callFun,consAddress=合约地址,data=allowance("钱包地址")}

https://wallet.smartx.one/satrpc/?v=1.0.0&cmd=callfun&consAddress=gdnw9zpxekX2bRRH1i1Ws689efi83nS1S&data=allowance("fXDMHPEaxv6udVLBuBmjLKPscbNskTBXd")


### 1.3.6添加质押合约
添加质押合约是发送一笔代币转账。
{cmd=transfer,type=contract,hash=xxxxx,nonce=xx,addressIn=发送地址,addressOut=代币合约地址,amount=,data=addLiquidity("添加金额","添加金额"),depend=,timestamp=世界时间,sign=xxxx}

例子：

https://wallet.smartx.one/satrpc/?v=1.0.0&cmd=transfer&type=contract&hash=84eb890273e6edda8e18be95129238622f1cd10a8a6e4c78b0e3dfda28d751cc&nonce=111&addressIn=fXDMHPEaxv6udVLBuBmjLKPscbNskTBXd&addressOut=VMHhAAYjvG4WiwTBkZpwD9qXJEMHavVAn&amount=&data=addLiquidity("100000","100000")&depend=&timestamp=1620703664343&sign=7b5bd02c23117152babc67ec2b0a408a0f74b12b97b21e1315f7156116138b83c44411eddc538c621915f311ddda21d4555d4fc2b98f4a594ffa1889ba333d0a725f0e5441d677c2d012c8d934da3d79350cec02448347e14cf300e1f15df9c7&remarks=


### 1.3.7转移质押合约
转移质押合约是发送一笔代币转账。
{cmd=transfer,type=contract,hash=xxxxx,nonce=xx,addressIn=发送地址,addressOut=转出代币合约地址,amount=,data=diversionLiquidity("转移的凭证数量","转移至的合约地址"),depend=,timestamp=世界时间,sign=xxxx}

例子：

https://wallet.smartx.one/satrpc/?v=1.0.0&cmd=Transfer&type=contract&hash=85e11278544ffb03848cd09c6d118385359a122261aaa31d2592900215d5381e&nonce=112&addressIn=fXDMHPEaxv6udVLBuBmjLKPscbNskTBXd&addressOut=VMHhAAYjvG4WiwTBkZpwD9qXJEMHavVAn&amount=&data=diversionLiquidity("1","oMA8jZMP59uo6YrwNsJCiiCsYdGhDBNCC")&depend=&timestamp=1620704539357&sign=140f6b6bf4f91a5093e4788e8f0b8bdc71b5368bbdb38b3dbccfd944a094621b5ce2ec0af4d0faafd5445d171e1e5e52021fbfa6dbc89f286477fcd17a2afa0d725f0e5441d677c2d012c8d934da3d79350cec02448347e14cf300e1f15df9c7&remarks=


### 1.3.8取回质押合约

解除质押合约是发送一笔代币转账。
{cmd=transfer,type=contract,hash=xxxxx,nonce=xx,addressIn=发送地址,addressOut=合约地址,amount=,data=removeLiquidity("要取回份额"),depend=,timestamp=世界时间,sign=xxxx}

例子：

https://wallet.smartx.one/satrpc/?v=1.0.0&cmd=Transfer&type=contract&hash=7fd2c8ace2f193c912f76dadf0b6937dd3d63f8a69db34ca336dc3ed0db3a9ad&nonce=114&addressIn=fXDMHPEaxv6udVLBuBmjLKPscbNskTBXd&addressOut=VMHhAAYjvG4WiwTBkZpwD9qXJEMHavVAn&amount=&data=removeLiquidity("1")&depend=&timestamp=1620706105751&sign=dc52ac4288f2cb949d2344e63a7d3b231d519ce94719b3266e185bd0e1f6f51146eb29923854db48012473857fb6189c64974325b4235f1ec74dd12d3ab7a609725f0e5441d677c2d012c8d934da3d79350cec02448347e14cf300e1f15df9c7&remarks=


## 1.4智图钱包DAPP网页API
下载SmartXSDK

### 1.4.1授权接口
获取授权与用户地址

SmartXSDK.getAuth(saveInfo);

这个函数自己定义一个写在页面里面

SaveInfo(info){

          this.info = info;

          if(info.checkInfo==="getAuth"){

            this.address=info.address;保存数据使用

          }

          if(info.checkInfo==="sendTran"){

            this.hash=info.hash;保存数据使用

            this.tranHash.push(info.hash);

          }

}


### 1.4.2支付接口

返回交易hash，根据hash判断交易是否成功

SmartXSDK.sendPostMessageTran(receiver,amount,remarks);

receiver:接收地址，

amount:交易金额，

remarks：备注信息。

