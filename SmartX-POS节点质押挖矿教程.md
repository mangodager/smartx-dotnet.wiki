### 一、smartx pos挖矿必备条件
1. 服务器拥有公网IP
2. 钱包sat币大于100w
3. Smart1.3版本，区块同步到最新高度
4. 对外开放58601端口（云防火墙和服务器自身防火墙均开放）
### 二、挖矿配置
1、下载安装smart程序，方法两种
+ 编译安装教程见《Smartx源码编译和同步分布式账本教程》   https://smartx.one/archives/4182
+ 直接下载解压使用二进制包 https://github.com/mangodager/smartx-dotnet/releases/tag/1.3 

2、启动挖矿程序smartx-dotnet.Bat

3、将数据同步至最新，可以通过https://pool.smartx.one查看最新高度。

4、修改配置文件
将挖矿程序安装目录下的Data/Config/RelayNetwork.json文件中NodeSession的值修改为122.10.161.138:58601，并重启挖矿程序。

5、用浏览器访问http://本机IP地址:8101 （建议谷歌），并切换到【节点】选项卡，查看node中是否有自己的地址，如果有证明pos已运行正常。如果没有需要排查网络是否正常，防火墙是否关闭等

6、发起质押（前提是钱包中已经有大于100w币），点击【节点】页面中的console按钮，弹出控制台，command选择beruler，控制台回显质押信息。

7、再次查看【节点】选项卡，可以在rules中看到自己的钱包，表示pos质押已开始

8、查看【钱包】选项卡，输入自己的钱包地址，会查询到出块信息，或者查看自己的testnet.smartx.one钱包，也可以看到出块信息

图文教程详见：https://juejin.im/post/6889343364592828424
