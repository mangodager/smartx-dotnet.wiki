Smartx-dotnet Development Document

## 交易所接口
### 1.1.1 获取地址SAT交易数据列表
{cmd=transaction,address=xxxx,index=x}
成功返回带交易数据的数组。
失败或者无交易返回空数组。

例子：

https://wallet.smartx.one/satrpc/?v=1.0.0&cmd=transactions&address=fXDMHPEaxv6udVLBuBmjLKPscbNskTBXd&index=0
