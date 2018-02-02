Clone the repo

`git clone https://github.com/authoritychain/go-ethereum`

Pre-requisites

`sudo apt-get install -y build-essential`

The default Go package maybe out of date, so lets get the most recent one directly

```
sudo add-apt-repository ppa:gophers/archive
sudo apt-get update
sudo apt-get install golang-1.9-go
```

Build it

```
cd go-ethereum
make geth
```



