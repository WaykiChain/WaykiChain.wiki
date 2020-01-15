<h1 align = "center">WASM CONTRAT Development Get Started<h1>

----------

### 1. Software Required

    Ubuntu 14.x/Ubuntu 16.x/Ubuntu 18.x/

### 2. Install Docker (Skip this step if you have installed docker)

    https://docs.docker.com/install/linux/docker-ce/ubuntu/

### 3. Docker pull the image

    docker pull wicc/waykicoind      

### 4. Run the container

    docker run \
    -p 6969:6969 -p 19201:19201 \
    -v `pwd`/datadir:/data/datadir \
    -d \
    --name wicc/waykicoind \
    wicc/waykicoind

### 5. Building from source code

    git clone --recurse-submodules https://github.com/xiaoyu1998/wasm.cdt.git
    cd wasm.cdt
    ./build.sh
    sudo ./install.sh

### 6. Write the contract code

    cd examples/hello/src
    vim hello.cpp

### 7. Build wasm from c++ project

    cd examples/hello
    mkdir build
    cd build
    cmake ..
    make

### 8. Copy the  code of wasm to the mounted dir of docker

    cp hello.* /root/datadir/

### 9. Generated a new address

    docker exec -it wicc/waykicoind bash
    ./coind -datadir=. getnewaddr

### 10. Get the miner fee from the transfer transaction

    ./coind -datadir=. submitsendtx 0-1 wN8JrLk4u8EmYBGs9PqoBnahkjSJXnTY7b "WICC:1000:wi" "WICC:100000:sawi" "Hello, WaykiChain!”

### 11. Register NickID(support inactive)

```
./coind -datadir=. submitnickidregistertx "wN8JrLk4u8EmYBGs9PqoBnahkjSJXnTY7b" alicexxxxxxx 1000000
```

### 12. Call the contract code

```
./coind -datadir=. submitwasmcontractcalltx "alicexxxxxxx" "alicexxxxxxx" "hi" '["tiger"]'
```

### 13. Get the account infomation

    ./coind -datadir=. getaccountinfo alicexxxxxxx

### 14. Deploy the contract

```
./coind -datadir=. submitwasmcontractdeploytx "alicexxxxxxx" "alicexxxxxxx"  "/data/datadir/hello.wasm" "/data/datadir/hello.abi" 110000000
```

| Args      | description                                     | example                  |
|:---------:|:-----------------------------------------------:|:------------------------:|
| sender    | the nickid of sender                            | alicexxxxxxx             |
| contract  | contract name                                   | alicexxxxxxx             |
| wasm_code | the code of the wasm                            | /data/datadir/hello.wasm |
| wasm_abi  | the description of data structure such as class | /data/datadir/hello.abi  |
