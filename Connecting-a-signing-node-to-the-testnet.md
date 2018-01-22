# make sure you have created an account.
`geth --datadir=~/.ethereum/authchaintestnet account new`

# list your accounts. You should give your PUBLIC ADDRESS to Max
`geth --datadir=~/.ethereum/authchaintestnet account list`

# download genesis config file
`curl -o /tmp/authchaintestnet.json https://gist.githubusercontent.com/maxcamirand/ff04f546a3a5c994648cd83370b2c867/raw/0610eb255a5f1c7a54cce31906f2a874630c70f0/authchaintestnet.json`

# initialise once
`geth --datadir=~/.ethereum/authchaintestnet --verbosity=4 init /tmp/authchaintestnet.json`

# download the static-nodes.json file
`curl -o ~/.ethereum/authchaintestnet/geth/static-nodes.json https://gist.githubusercontent.com/maxcamirand/ff04f546a3a5c994648cd83370b2c867/raw/0dd4f0a0396ede550f7ab9f4abac612475b24880/static-nodes.json`

`geth --datadir=~/.ethereum/authchaintestnet --networkid=43766 --verbosity=4 --nodiscover --mine --unlock YOUR-PUBLIC-ADDRESS console`

# you will be asked for your password. If you don't want to do this every time, put your password in a file, and use the following flag
`--password PASSWORD-FILE-PATH`