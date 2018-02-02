create a new data directory

`mkdir -p ~/.ethereum/authchaintestnet`

make sure you have created an account.

`geth --datadir=~/.ethereum/authchaintestnet account new`

list your accounts. You should give your PUBLIC ADDRESS to Max

`geth --datadir=~/.ethereum/authchaintestnet account list`

download genesis config file

`curl -o /tmp/authchaintestnet.json https://gist.githubusercontent.com/maxcamirand/ff04f546a3a5c994648cd83370b2c867/raw/0610eb255a5f1c7a54cce31906f2a874630c70f0/authchaintestnet.json`

initialise once

`geth --datadir=~/.ethereum/authchaintestnet --verbosity=4 init /tmp/authchaintestnet.json`

The testnet has a single bootnode at the following enode address: enode://7baac199a0a399d8f9a507de5e73aebc13ce015ea9fbd1f110ec6130fe76f46251c37f8195bd04b3e92302398a4d6478e843ab591950011a6595983ec4df59b3@139.59.81.29:30301

This bootnode serves as a type of phone book for the nodes, to get initial information about each other.

Now, fire up your node.

`geth --datadir=~/.ethereum/authchaintestnet --identity="YOUR-NAME" --networkid=43766 --verbosity=3 --mine --unlock YOUR-PUBLIC-ADDRESS --bootnodes="enode://7baac199a0a399d8f9a507de5e73aebc13ce015ea9fbd1f110ec6130fe76f46251c37f8195bd04b3e92302398a4d6478e843ab591950011a6595983ec4df59b3@139.59.81.29:30301" console`

You will be asked for your password. If you don't want to do this every time, put your password in a file, and use the following flag

`--password PASSWORD-FILE-PATH`

If you want to access your console in a separate process/terminal, use the following command to attach your console session:

`geth attach ~/.ethereum/authchaintestnet/geth.ipc`

If you want Geth to keep running even if you close your SSH connection, you'll want to run it inside `tmux` or `screen` (eventually we'll set it up to run as a service). To use `screen`:

Type `screen`, which will open a detachable terminal. You can then start Geth from inside this "screen" session. Then, to detach it, type `control-A` then `d` to return to your original terminal session, with Geth now running in the background session. To return to that screen session, use `screen -r`