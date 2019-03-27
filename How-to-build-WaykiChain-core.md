### Build Environment
* For now, support Linux-like 64bit systems, such as Ubuntu 14.x/Ubuntu 16.x/Ubuntu 18.x/Cent OS 7.x only.
* Following prerequisite libraries/tools must be installed prior to the build process.

1. Ubuntu 14.x/16.x/18.x
```
$ sudo add-apt-repository ppa:bitcoin/bitcoin -y && apt-get update
$ sudo apt-get install -y build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils python3 libboost-system-dev libboost-filesystem-dev libboost-chrono-dev libboost-program-options-dev libboost-test-dev libboost-thread-dev software-properties-common libdb4.8-dev libdb4.8++-dev git
```

2. CentOS 7.x
```
$ sudo yum install -y epel-release
$ sudo yum install -y autoconf automake boost-devel libdb4-cxx libdb4-cxx-devel libevent-devel libtool openssl-devel gcc-c++ git
```

### Build steps
1. Get the source code [WaykiChain](https://github.com/WaykiChain/WaykiChain)
2. Detailed steps
> you will find the core executable under the directory `src/coind`.

```code
$ cd WaykiChain
$ sh ./linux_shell/linux.sh
$ sh ./autogen-coin-man.sh coin
$ sudo chmod +x ./share/genbuild.sh
$ make
```