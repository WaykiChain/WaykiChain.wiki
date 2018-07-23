### 运行环境：
最好使用64位 ubuntu 14.04, 不然可能出现一些问题。
Linux 运行环境准备，需要的运行环境和比特币的一样，如下运行如下命令去准备运行环境
```
$sudo apt-get install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils python3

$sudo apt-get install libboost-system-dev libboost-filesystem-dev libboost-chrono-dev libboost-program-options-dev libboost-test-dev libboost-thread-dev

$sudo apt-get install software-properties-common
    sudo add-apt-repository ppa:bitcoin/bitcoin
    sudo apt-get update
sudo apt-get install libdb4.8-dev libdb4.8++-dev
```
### 编译：
1. 源代码是开源的，请从该网站下载源代码：https://github.com/WaykiChain/WaykiChain
1. 编译步骤：
* 进入WaykiChain/linux_shell文件夹，运行 ```$sh ./linux.sh ```
* 进入WaykiChain文件夹，运行 ```$sh ./autogen-coin-man.sh coin``` (主链)
* 进入WaykiChain/share文件夹，运行 ```$sudo chmod +x ./genbuild.sh```
* 进入WaykiChain文件夹， 运行 ```$make ```
* 进入WaykiChain/src 文件夹: coind 就是可执行文件，拷贝到自己部署的文件夹下

### 常见问题和解决方案
|问题|解决方案|
|---|---|
|Makefile:1318: *** missing separator.  Stop |编辑```src/Makefile``` 在1318行，删除前面的空格替换为tab输入 |
|如果遇到 ```warning: #warning _FORTIFY_SOURCE requires compiling with optimization (-O) [-Wcpp]```|修改 ./Makefile 和 ./src/Makefile， 找到```CC = gcc``` 修改为改为： ```CC = gcc  -std=gnu++11```|
