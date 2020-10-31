### 一、smartx pos挖矿必备条件
1. 服务器拥有公网IP
2. 钱包sat币大于100w
2. Smart1.3版本，区块同步到最新高度
### 二、挖矿配置
1、下载安装smart程序，方法两种
+ 编译安装教程见《Smartx源码编译和同步分布式账本教程》   https://smartx.one/archives/4182
+ 直接下载解压使用二进制包 https://github.com/mangodager/smartx-dotnet/releases/tag/1.3 

2、启动挖矿程序smartx-dotnet.Bat，如下图所示：

![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/d2e80753e9404c14a8bb94b819a0bfcf~tplv-k3u1fbpfcp-watermark.image)

3、将数据同步至最新，可以通过https://pool.smartx.one查看最新高度。
![](https://p6-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/eced0e370ae047a98937130896d99e7c~tplv-k3u1fbpfcp-watermark.image)

4、修改配置文件
将挖矿程序安装目录下的Data/Config/RelayNetwork.json文件中NodeSession的值修改为122.10.161.138:58601，并重启挖矿程序，修改如下图所示：
![](https://p1-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/c58b76dcada94a1da9cba0a8e3d3442a~tplv-k3u1fbpfcp-watermark.image)

5、用浏览器访问http://本机IP地址:8101 （建议谷歌），并切换到【节点】选项卡，查看node中是否有自己的地址，如果有证明pos已运行正常。如果没有需要排查网络是否正常，防火墙是否关闭等
![](https://p9-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/4a5d05a41dfc45a0a347dc5ed9a95f28~tplv-k3u1fbpfcp-watermark.image)

6、发起质押，点击【节点】页面中的console按钮，弹出控制台，command选择beruler
![](https://p9-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/bf046971348842edbd35b6401d867d84~tplv-k3u1fbpfcp-watermark.image)

点击后，控制台显示如下，提示质押发起成功。
![](https://p9-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/2546ef637a684f00b04a2b404df63073~tplv-k3u1fbpfcp-watermark.image)

7、再次查看【节点】选项卡，可以在rules中看到自己的钱包，表示pos质押已开始
![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/213067893d9e42c4b2485ad3ab952332~tplv-k3u1fbpfcp-watermark.image)

8、查看【钱包】选项卡，输入自己的钱包地址，会查询到出块信息。
![](https://p6-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/0d31e8f9ae84423db2e0f541a6fdc0bd~tplv-k3u1fbpfcp-watermark.image)

或者查看自己的testnet.smartx.one钱包，也可以看到出块信息
![](https://p1-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/9e26866d87d443e09310e33f41de7c75~tplv-k3u1fbpfcp-watermark.image)

