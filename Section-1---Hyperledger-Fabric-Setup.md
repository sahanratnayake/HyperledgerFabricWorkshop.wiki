# Let's start building a blockchain network in you machine
## Network
![Hyperledger First-Network Topology](https://github.com/sahanratnayake/HyperledgerFabricWorkshop/blob/master/networkTopology.jpg?raw=true)

## Setting up Hyperledger Fabric in Ubuntu
###  Run these commands to install pre-requisites of Hyperledger Fabric
```
sudo apt-get install curl
curl -O https://hyperledger.github.io/composer/v0.19/prereqs-ubuntu.sh
chmod u+x prereqs-ubuntu.sh
./prereqs-ubuntu.sh
```
## !!!!!! LOG OUT FROM THE ACCOUNT AND LOG BACK IN !!!!!!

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

### Once you have installed all the prerequisites, go ahead and execute the following command to pull the binaries and images
```
curl -sSL http://bit.ly/2ysbOFE | bash -s -- 1.4.7 1.4.7 0.4.20
```

## After all steps above are successfully executed, build the network using first-network scripts
```
cd ./first-network
./byfn.sh up -a -n -s couchdb -i 1.4.7
```
#### [Read more: Hyperledger First Network](https://hyperledger-fabric.readthedocs.io/en/release-1.4/build_network.html)
***
##  [Next Section : Developing Chaincodes](https://github.com/sahanratnayake/HyperledgerFabricWorkshop/wiki/Section-2.1---Developing-Chaincodes)
