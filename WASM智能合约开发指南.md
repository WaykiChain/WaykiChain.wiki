<h1 align = "center">WASM CONTRAT Development Get Started<h1>

----------

### 1. 系统软件需求

    Ubuntu 14.x/Ubuntu 16.x/Ubuntu 18.x/

### 2. 安装Docker(跳过此步骤如果你安装了docker)

    https://docs.docker.com/install/linux/docker-ce/ubuntu/

### 3. 运行容器
```
> docker run --name waykicoind-wasm \        -p 6968:6968 -p 6968:18920 \        -v `pwd`/conf/WaykiChain.conf:/root/.WaykiChain/WaykiChain.conf \        -v `pwd`/data:/root/.WaykiChain/regtest \        -v `pwd`/wasm:/tmp/wasm \        -v `pwd`/lua:/tmp/lua \        -d  wicc/waykicoind:test sh -c "./coind -contracts_console"
```

### 4. 持续查看容器内的日志输出方式

```
> docker logs -f waykicoind-wasm
```

### 5. 

```
> docker cp “coind路径” waykicoind-wasm:/opt/wicc/

> docker restsrt waykicoind-wasm
```

### 6. 拉取镜像

    docker pull wicc/waykicoind:test      

### 7. 运行容器

    docker run \
    -p 6969:6969 -p 19201:19201 \
    -v `pwd`/datadir:/data/datadir \
    -d \
    --name wicc/waykicoind \
    wicc/waykicoind

### 8. 编译源代码

    git clone --recurse-submodules https://github.com/xiaoyu1998/wasm.cdt.git
    cd wasm.cdt
    ./build.sh
    sudo ./install.sh

### 9. 编写合约代码

    cd examples/hello/src
    vim hello.cpp

### 10. Build wasm from c++ project

    cd examples/hello
    mkdir build
    cd build
    cmake ..
    make    

### 11. 把wasm的合约代码复制到容器的挂载目录里

    cp hello.* /root/datadir/

### 12. 生成一个新地址

     docker exec -it wicc/waykicoind bash
    ./coind -datadir=. getnewaddr

### 13. 转账获得提交交易所必须的矿工费

    ./coind -datadir=. submitsendtx 0-1 wN8JrLk4u8EmYBGs9PqoBnahkjSJXnTY7b "WICC:1000:wi" "WICC:100000:sawi" "Hello, WaykiChain!”

### 14. 注册NickID(支持免激活)

```
./coind -datadir=. submitnickidregistertx "wN8JrLk4u8EmYBGs9PqoBnahkjSJXnTY7b" alicexxxxxxx 1000000
```

### 15. 调用合约

```
./coind -datadir=. submitwasmcontractcalltx "alicexxxxxxx" "alicexxxxxxx" "hi" '["tiger"]'
```

### 16. 获取账户信息

    ./coind -datadir=. getaccountinfo alicexxxxxxx

### 17. 部署合约

```
./coind -datadir=. submitwasmcontractdeploytx "alicexxxxxxx" "alicexxxxxxx"  "/data/datadir/hello.wasm" "/data/datadir/hello.abi" 110000000
```

| Args      | description | example                  |
|:---------:|:-----------:|:------------------------:|
| sender    | 发送者         | alicexxxxxxx             |
| contract  | 合约          | alicexxxxxxx             |
| wasm_code | 合约代码        | /data/datadir/hello.wasm |
| wasm_abi  | abi文件       | /data/datadir/hello.abi  |
