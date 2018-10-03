### Build Environment：
* For now, it is best to build under Ubuntu 14.04. Otherwise some unexpected problems might happen.

* Following prerequisite libraries/tools must be installed prior to the build process
```
$sudo apt-get install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils python3
$sudo apt-get install libboost-system-dev libboost-filesystem-dev libboost-chrono-dev libboost-program-options-dev libboost-test-dev libboost-thread-dev
$sudo apt-get install software-properties-common
    sudo add-apt-repository ppa:bitcoin/bitcoin
    sudo apt-get update
$sudo apt-get install libdb4.8-dev libdb4.8++-dev
```
### Build steps
1. Get the source code：```git clone https://github.com/WaykiChain/WaykiChain```
1. Detailed steps：
* Enter ./WaykiChain/linux_shell and run ```$sh ./linux.sh ```
* Enter ./WaykiChain and run ```$sh ./autogen-coin-man.sh coin``` (for mainnet)
* Enter ./WaykiChain/share and run ```$sudo chmod +x genbuild.sh```
* Enter ./WaykiChain and run ```$make ```
* Enter ./WaykiChain/src and you will find ```coind``` (the core executable) and just copy it to the target directory for deployment