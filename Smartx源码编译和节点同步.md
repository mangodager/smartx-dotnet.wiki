# 第一步 在github上下载smartx源码并解压  
官网下载地址：https://github.com/mangodager/smartx-dotnet.git  
![smartx源码下载](https://github.com/mysmartx/smartx/blob/main/1smartx源码下载.jpg?raw=true)  
下载后完成解压。  
# 第二步 安装visual studio 2019  
官网下载地址：https://visualstudio.microsoft.com/zh-hans/downloads  
![visual studio 2019下载](https://github.com/mysmartx/smartx/blob/main/vs2019下载.jpg?raw=true)  
下载完成后双击启动  
1.在以下界面.NET桌面开发 2右侧默认勾选组件 3选择全部下载后在安装 4点击【安装】  
![vs组件勾选](https://github.com/mysmartx/smartx/blob/main/vs组件勾选.jpg?raw=true)  
# 第三步 安装ASP.NET Core 3.1  
 下载地址：https://dotnet.microsoft.com/download/dotnet-core/3.1  
![下载asp.net core 3.1](https://github.com/mysmartx/smartx/blob/main/下载netcore.jpg?raw=true)  
电脑是64位的选择x64下载，32位的选择x86下载,下载后双击安装直到完成  
# 第四步 visual studio加载smartx源码并编译  
启动visual studio2019 点击下图红色区域  
![打开vs](https://github.com/mysmartx/smartx/blob/main/打开vs2019.jpg?raw=true)  
选择smartx源码解压后的SmartX.sln文件  
![打开sln文件](https://github.com/mysmartx/smartx/blob/main/打开源码的SmartX.sln文件.jpg?raw=true)  
注意查看vs左下角加载情况，确认加载完成后点击【生成】-【生成解决方案】  
![生成解决方案](https://github.com/mysmartx/smartx/blob/main/生成解决方案.jpg?raw=true)  
在vs下方查看生成日志，确认全部生成成功，编译完成。  
编译成功后源码文件夹的Bin目录会自动更新github的最新源代码，稍后会使用到该Bin文件夹。  
# 第五步 下载必装组件  
下载地址1：https://wwa.lanzous.com/iVR1rhooeuj  
下载地址2：https://pan.baidu.com/s/1IODbEOQfa3NGxly3bbEjtQ 提取码：8888  
完成第三步ASP.NET Core 3.1安装的只需要安装运行库合基，若没有执行第三步两个组件都需要安装。  
![组件](https://github.com/mysmartx/smartx/blob/main/两个组件.jpg?raw=true)
# 第六步 下载节点数据同步软件  
下载smartx-dotnet alpha-1.2.zip
下载地址1：https://github.com/mangodager/smartx-dotnet/releases/tag/1.2  
![节点同步软件](https://github.com/mysmartx/smartx/blob/main/下载节点软件.jpg?raw=true)  
下载地址2：https://wwa.lanzous.com/iVcHOhonuwb  
下载地址3：https://pan.baidu.com/s/1IODbEOQfa3NGxly3bbEjtQ 提取码：8888  
节点软件下载后解压，里面也有一个Bin文件夹，我们将第四步编译的Bin文件夹覆盖此处的Bin文件夹。
# 第七步 启动节点服务  
右键以管理员身份运行命令提示符  
![管理员身份启动命令提示符](https://github.com/mysmartx/smartx/blob/main/管理员启动命令符.jpg?raw=true)   
切换到节点同步软件所在路径，例如  
进入e盘，输入e: 按enter键  
进入e盘下的名字为3的文件夹,输入 cd 3   按enter键  
进入smartx-dotnet-alpha-1.2的文件夹输入cd smartx-dotnet-alpha-1.2 按enter键  
启动smartx-dotnet.Bat，输入smartx-dotnet.Bat  按enter键  
![敲命令进入启动路径](https://github.com/mysmartx/smartx/blob/main/敲命令进入启动路径.jpg?raw=true)  
接下来输入密码（自己设置） 要记住！！！    
![设置密码](https://github.com/mysmartx/smartx/blob/main/设置密码.jpg?raw=true)  
输入密码按enter键按,再输入一次密码，按enter后再输入一个random word随机数，随机数不需要记住，输完随机数按enter键  
已经开始启动了，height是当前同步的高度，让它一直运行就可以了  
![启动了](https://github.com/mysmartx/smartx/blob/main/启动了.jpg?raw=true)  
![同步中](https://github.com/mysmartx/smartx/blob/main/同步中.jpg?raw=true)  
节点服务启动后会在Data目录下自动生成新的钱包文件wallet.json，如果你想用自己原有的地址，将已有的钱包文件放在Data目录下，按上述命令启动就可以了。
钱包文件是相当于私钥，任何时候都不能丢失！！！  
启动时以下错误要避免  
1.没有右键以管理员身份启动命令提示符，会有下图错误  
![常见错误1](https://github.com/mysmartx/smartx/blob/main/常见错误1.jpg?raw=true)  
2.没有安装ASP.NET Core 3.1组件，会有下图错误  
![常见错误2](https://github.com/mysmartx/smartx/blob/main/常见错误2.jpg?raw=true)  
3.端口被占用，会有下图错误  
![常见错误3](https://github.com/mysmartx/smartx/blob/main/常见错误3.jpg?raw=true)  
接下来我们到控制台查看本地节点的同步数据  
打开命令提示符，输入ipconfig 查看自己的ip地址  
![查看本机ip](https://github.com/mysmartx/smartx/blob/main/查看本机ip.jpg?raw=true)  
例如我的ip是192.168.0.109在浏览器输入http://192.168.0.109:8101 ，输入你设置的密码，在区块栏目里就能看到自己节点同步的实时数据了。  
8101是节点默认端口，如想修改其他端口可以在Data\Config 下的RelayNetwork.json里修改HttpRpc配置的端口号就可以了。  
![输入密码](https://github.com/mysmartx/smartx/blob/main/输入密码.jpg?raw=true)  
![区块查看](https://github.com/mysmartx/smartx/blob/main/区块查看.jpg?raw=true)







 







  