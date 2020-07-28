<h1 align = "center">WASM CONTRAT Development Get Started<h1>

https://github.com/appcypher/awesome-wasm-langs/blob/master/README.md

----------

### 1. Software Required

    Ubuntu 16.x/Ubuntu 18.x/ CentOS 7

### 2. Install Docker (Skip this step if you have installed docker)

    https://docs.docker.com/install/linux/docker-ce/ubuntu/

### 3. Docker pull the image

    docker pull wicc/waykicoind:test      

### 4. Run the container
`````````
docker run --name waykicoind-wasm \      
  -p 6968:6968 -p 18920:18920 \       
  -v `pwd`/conf/WaykiChain.conf:/root/.WaykiChain/WaykiChain.conf \        
  -v `pwd`/data:/root/.WaykiChain/regtest \        
  -v `pwd`/wasm:/tmp/wasm \        
  -v `pwd`/lua:/tmp/lua \        
  -d  wicc/waykicoind:test sh -c "./coind -contracts_console"

````````````
| Args      | description                                     |
|:---------:|:-----------------------------------------------:|
| `pwd`/conf/WaykiChain.conf     |   config file              |
| `pwd`/data |   data directory                              |
| `pwd`/wasm  |   wasm contract file                          |
| `pwd`/lua   |  lua contract file|
| sh -c -contracts_console | to cover the containner default start CMD - "./coind"，can output the debug info of wasm|

```````````
```````````

### 5. Continue see the log of the container's output 

```
 docker logs -f waykicoind-wasm
```

### 6. Update the coind

```
 docker cp “coind path” waykicoind-wasm:/opt/wicc/

 docker restart waykicoind-wasm
```


### 7. Building from source code

    git clone --recurse-submodules https://github.com/WaykiChain/wicc-wasm-cdt.git
    cd wasm.cdt
    ./build.sh
    sudo ./install.sh

### 8. Write the contract code

    cd examples/hello/src
    vim hello.cpp

### 9. Build wasm from c++ project

    cd examples/hello
    mkdir build
    cd build
    cmake ..
    make

### 10. Copy the  code of wasm to the mounted dir of docker

    cp hello.* /root/datadir/

### 11. Generated a new address

    docker exec -it waykicoind-wasm bash
    ./coind -datadir=. getnewaddr

### 12. Get the miner fee from the transfer transaction

    ./coind -datadir=. submitsendtx 0-1 wN8JrLk4u8EmYBGs9PqoBnahkjSJXnTY7b "WICC:1000:wi" "WICC:100000:sawi" "Hello, WaykiChain!”

### 13. Register NickID(support inactive)

```
./coind -datadir=. submitnickidregistertx "wN8JrLk4u8EmYBGs9PqoBnahkjSJXnTY7b" alicexxxxxxx 1000000
```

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

### 15. Call the contract code

```
./coind -datadir=. submitwasmcontractcalltx "alicexxxxxxx" "alicexxxxxxx" "hi" '["tiger"]'
```

### 16. Get the account infomation

    ./coind -datadir=. getaccountinfo alicexxxxxxx


