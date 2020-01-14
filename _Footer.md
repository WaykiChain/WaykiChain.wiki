<h1 align = "center">WASM CONTRAT Development of Guidelines<h1>

----------

### 1.Quickly set up the devolop environment by docker(docker pull the image)

    docker pull wicc/waykicoind      

### 2. ./run.sh (run the container)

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

### ( Write the contract code https://github.com/xiaoyu1998/wasm.cdt）

    cd examples/hello
    mkdir build
    cd build
    cmake ..
    make

### 5.Copy the  code of wasm to the mounted dir of docker

    cp hello.* /root/datadir/

### 6.Generated a new address

     docker exec -it wicc/waykicoind bash
    ./coind -datadir=. getnewaddr

### 7. Get the miner fee from the transfer transaction.

    ./coind -datadir=. submitsendtx 0-1 wN8JrLk4u8EmYBGs9PqoBnahkjSJXnTY7b "WICC:1000:wi" "WICC:100000:sawi" "Hello, WaykiChain!”

### 8.  Register NickID(support inactive)

```
./coind -datadir=. submitnickidregistertx "wN8JrLk4u8EmYBGs9PqoBnahkjSJXnTY7b" alicexxxxxxx 1000000
```

### 9. Call the contract code

```
./coind -datadir=. submitwasmcontractcalltx "alicexxxxxxx" "alicexxxxxxx" "hi" '["tiger"]'
```

### 10. Get the account infomation

    ./coind -datadir=. getaccountinfo alicexxxxxxx

### 11. Deploy the contract

```
./coind -datadir=. submitwasmcontractdeploytx "alicexxxxxxx" "alicexxxxxxx"  "/data/datadir/hello.wasm" "/data/datadir/hello.abi" 110000000
```

| Args      | description                                     | example                  |
|:---------:|:-----------------------------------------------:|:------------------------:|
| sender    | the nickid of sender                            | alicexxxxxxx             |
| contract  | contract name                                   | alicexxxxxxx             |
| wasm_code | the code of the wasm                            | /data/datadir/hello.wasm |
| wasm_abi  | the description of data structure such as class | /data/datadir/hello.abi  |
