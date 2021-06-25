### 1. 初始化运行环境
- 目前仅支持 Linux 系列 64 位系统，包含 Ubuntu 14.x、Ubuntu 16.x、Ubuntu 18.x、CentOS 7.x
- Linux 运行环境准备，需要的运行环境和比特币的一样，通过运行如下命令去准备运行环境

```
$ sudo curl https://raw.githubusercontent.com/WaykiChain/WaykiChain/master/distros/linuxshell/prepare_prerequisites.sh|bash
```


### 2. 安装调试工具gdb
```
apt-get update
apt-get install gdb
```

### 3. 同步代码及包含子模块

1. Get the source code from [WaykiChain](https://github.com/WaykiChain/WaykiChain)

```
$ git clone --recurse-submodules https://github.com/WaykiChain/WaykiChain && cd WaykiChain
$ git submodule update --init --recursive
$ git pull --recurse-submodules
```

### 4. 完成编译
1. 获取源代码 [WaykiChain](https://github.com/WaykiChain/WaykiChain)
2. 具体编译步骤如下：

```code
$ cd WaykiChain/distros/linuxshell
$ sh ./linux.sh
$ cd ../../
$ sh ./autogen-coin-man.sh coin
$ make
```

> 编译后的可执行文件位置：./src/coind
