<h1 align = "center">WASM CONTRAT Development of Guidelines<h1>

----------

### 1.利用docker 快速搭建一个开发测试环境。(拉取镜像)

    docker pull wicc/waykicoind      

### 2. ./run.sh (运行容器)

    docker run \
    -p 6969:6969 -p 19201:19201 \
    -v `pwd`/datadir:/data/datadir \
    -d \
    --name wicc/waykicoind \
    wicc/waykicoind

### 3.Guided Installation (Building from source code)

    git clone --recurse-submodules https://github.com/xiaoyu1998/wasm.cdt.git
    cd wasm.cdt
    ./build.sh
    sudo ./install.sh

### 4.Build wasm from c++ project

### (编写合约代码https://github.com/xiaoyu1998/wasm.cdt）

    cd examples/hello
    mkdir build
    cd build
    cmake ..
    make

### 5.把wasm的合约代码复制到容器的挂载目录里

    cp hello.* /root/datadir/

### 6.生成一个新地址

     docker exec -it wicc/waykicoind bash
    ./coind -datadir=. getnewaddr

### 7. 转账获得提交交易所必须的矿工费

    ./coind -datadir=. submitsendtx 0-1 wN8JrLk4u8EmYBGs9PqoBnahkjSJXnTY7b "WICC:1000:wi" "WICC:100000:sawi" "Hello, WaykiChain!”

### 8. 注册NickID(支持免激活)

```
./coind -datadir=. submitnickidregistertx "wN8JrLk4u8EmYBGs9PqoBnahkjSJXnTY7b" alicexxxxxxx 1000000
```

### 9. 调用合约

```
./coind -datadir=. submitwasmcontractcalltx "alicexxxxxxx" "alicexxxxxxx" "hi" '["tiger"]'
```

### 10. 获取账户信息

    ./coind -datadir=. getaccountinfo alicexxxxxxx

### 11. 部署合约

```
./coind -datadir=. submitwasmcontractdeploytx "alicexxxxxxx" "alicexxxxxxx"  "/data/datadir/hello.wasm" "/data/datadir/hello.abi" 110000000
```

| Args      | description | example                  |
|:---------:|:-----------:|:------------------------:|
| sender    | 发送者         | alicexxxxxxx             |
| contract  | 合约          | alicexxxxxxx             |
| wasm_code | 合约代码        | /data/datadir/hello.wasm |
| wasm_abi  | abi文件       | /data/datadir/hello.abi  |
