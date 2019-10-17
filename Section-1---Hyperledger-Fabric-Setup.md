# Let's start building a blockchain network in you machine
## Setting up Hyperledger Fabric in Ubuntu
###  Run these commands to install pre-requisites of Hyperledger Fabric
```
sudo apt-get install curl
curl -O https://hyperledger.github.io/composer/v0.19/prereqs-ubuntu.sh
chmod u+x prereqs-ubuntu.sh
./prereqs-ubuntu.sh
```
### Run the following to install go
```
sudo add-apt-repository ppa:longsleep/golang-backports
sudo apt-get install software-properties-common
sudo apt-get update
sudo apt-get install golang-1.12
```
### Add the following code to profile
```
nano ~/.profile
PATH="$PATH:/usr/lib/go-1.12/bin"
```

### Set env for Hyperledger
```
source ~/.profile
export GOPATH=$HOME/go
export PATH=$PATH:$GOPATH/bin
```
## Setting up Hyperledger in Ubuntu
###  Run these commands to install pre-requisites of Hyperledger Fabric
```
curl -O https://hyperledger.github.io/composer/v0.19/prereqs-ubuntu.sh
chmod u+x prereqs-ubuntu.sh
./prereqs-ubuntu.sh
```
### Run the following to install go
```
sudo add-apt-repository ppa:longsleep/golang-backports
sudo apt-get install software-properties-common
sudo apt-get update
sudo apt-get install golang-1.12
```
### Add the following code to profile
```
nano ~/.profile
PATH="$PATH:/usr/lib/go-1.12/bin"
```

### Set env for Hyperledger
```
source ~/.profile
export GOPATH=$HOME/go
export PATH=$PATH:$GOPATH/bin
```

### Once you are ready, and in the directory into which you will install the Fabric Samples and binaries, go ahead and execute the command to pull down the binaries and images. 
```
curl -sSL http://bit.ly/2ysbOFE | bash -s
```

