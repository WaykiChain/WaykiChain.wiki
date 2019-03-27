### 运行环境
- 目前仅支持 Linux 系列 64 位系统，包含 Ubuntu 14.04、Ubuntu 16.06、Ubuntu 18.04、CentOS 7.x
- Linux 运行环境准备，需要的运行环境和比特币的一样，通过运行如下命令去准备运行环境

1. Ubuntu 14.04/16.04/18.04
```
$ sudo add-apt-repository ppa:bitcoin/bitcoin -y && apt-get update
$ sudo apt-get install -y build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils python3 libboost-system-dev libboost-filesystem-dev libboost-chrono-dev libboost-program-options-dev libboost-test-dev libboost-thread-dev software-properties-common libdb4.8-dev libdb4.8++-dev git
```

2. CentOS 7.x
```
$ sudo yum install -y epel-release
$ sudo yum install -y autoconf automake boost-devel libdb4-cxx libdb4-cxx-devel libevent-devel libtool openssl-devel gcc-c++ git
```

### 编译
1. 获取源代码 [WaykiChain](https://github.com/WaykiChain/WaykiChain)
2. 编译步骤
> 编译后的可执行文件位置：./src/coind

```code
$ cd WaykiChain
$ sh ./linux_shell/linux.sh
$ sh ./autogen-coin-man.sh coin
$ sudo chmod +x ./share/genbuild.sh
$ make
```

