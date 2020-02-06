### Build Environment
* It supports most Linux 64bit distros, such as Ubuntu 14.x/Ubuntu 16.x/Ubuntu 18.x/Cent OS 7.x.
* Following prerequisite libraries/tools must be installed prior to the build process.

```
$ sudo curl -k https://raw.githubusercontent.com/WaykiChain/WaykiChain/master/distros/linuxshell/prepare_prerequisites.sh |bash
```
### Install GDB for debugging
```
apt-get update
apt-get install gdb
```

### Build steps
1. Get the source code from [WaykiChain](https://github.com/WaykiChain/WaykiChain)

```
$ git clone --recurse-submodules https://github.com/WaykiChain/WaykiChain && cd WaykiChain
$ git submodule update --init --recursive
$ git pull --recurse-submodules
```

2. Detailed steps
> you will find the core executable under the directory `src/coind`.

```code
$ cd WaykiChain/distros/linuxshell
$ sh ./linux.sh
$ cd ../../
$ sh ./autogen-coin-man.sh coin
$ make
```