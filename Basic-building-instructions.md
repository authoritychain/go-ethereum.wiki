### Download the source

`git clone https://github.com/authoritychain/go-ethereum`

### Pre-requisites

Install the basic building dependencies

`sudo apt-get install -y build-essential`

#### [Optional] Remove old version of golang

If we have an incompatible version of Go, lets remove it first.

`sudo apt-get remove golang-go && sudo apt-get remove --auto-remove golang-go`


#### Install current version of golang

The default Go package is probably out of date, so lets get the most recent one (1.9) directly

Download it

`curl -o /tmp/golang-recent.tar.gz https://dl.google.com/go/go1.9.3.linux-amd64.tar.gz`

Extract to /usr/local

`sudo tar -C /usr/local -xzf /tmp/golang-recent.tar.gz`


#### Set GOPATH and PATH & Go workspace directory

For Go to work properly, you need to set the following two environment variables:

Setup a go folder

`mkdir -p ~/go; echo "export GOPATH=$HOME/go" >> ~/.bashrc`

Update your path

`echo "export PATH=$PATH:$HOME/go/bin:/usr/local/go/bin" >> ~/.bashrc`

Read the environment variables into current session:

`source ~/.bashrc`

### Build it

`cd go-ethereum`
`make geth`

### Install binary

`sudo mv build/bin/geth /usr/local/bin`



