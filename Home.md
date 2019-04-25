## Nodes ##
You can get etfx nodes binaries [here](https://github.com/etfx-dev/go-etfx/releases). 
## Wallets ##
ETFX node is fully RPC-compatible with Ethereum. So it is possible to use original [Ethereum Wallets](https://github.com/ethereum/mist/releases). 
After installing OS - specific package we suggest to use standard `--rpc` argument with path to your node's ipc. Or you can use our wrapper script:
* nix
```
#!/bin/sh
if [[ "$OSTYPE" == "linux-gnu" ]]; then
    /Your/Path/To/Wallet --rpc ~/.ethereumfx/getfx.ipc > /dev/null 2>&1 &
elif [[ "$OSTYPE" == "darwin"* ]]; then
    /Applications/Ethereum\ Wallet.app/Contents/MacOS/Ethereum\ Wallet --rpc ~/Library/Ethereumfx/getfx.ipc > /dev/null 2>&1 &
fi
```
* win: --data-dir way or ipc(pipe) way
```
datadir:
Ethereum\ Wallet.exe --node-datadir="C:\Users\YourUser\AppData\Ethereumfx"
```
```
pipe:
start node like this: getfx.exe --ipcpath geth.ipc
It will produce sth like: \\\\.\\pipe\\geth.ipc
start wallet: Ethereum\ Wallet.exe --rpc \\\\.\\pipe\\geth.ipc 
```