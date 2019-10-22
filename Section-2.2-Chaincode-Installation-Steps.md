# Let's now install chaincode you developed

### Enter the container
```
docker exec -it cli bash
```
## !!!!! SET ENVIRONMENTAL VARIABLES ACCORDING TO PEER YOU WANT TO CONTACT AS EXPLAINED LATER IN SECTION !!!!!

### Endorsement policy is set to "AND" for this chaincode. Make sure you install the chaincode in both organisations (Org1 and Org2)

#### Install Chaincode
##### Make sure you install in each peer of each Org
```
peer chaincode install -n theChaincode -p /opt/gopath/src/github.com/chaincode/theChaincode/ -v 1.0 -l node
```
### !!!! [Instantiate and Upgrade should only be executed ONE TIME (in an anchor peer preferably)] !!!!
#### Instantiate Chaincode 

```
peer chaincode instantiate -o orderer.example.com:7050 -C mychannel -n theChaincode -l node -v 1.0 -c '{"Args":[]}' -P "AND('Org1MSP.member','Org2MSP.member')" --tls --cafile /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem --peerAddresses peer0.org1.example.com:7051 --tlsRootCertFiles /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt
```
#### Upgrade Chaincode
Only run this command when needed to upgrade. First re-install on peers
```
peer chaincode upgrade -o orderer.example.com:7050 -C mychannel -n theChaincode -l node -v 1.1 -c '{"Args":[]}' -P "AND('Org1MSP.member','Org2MSP.member')" --tls --cafile /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem --peerAddresses peer0.org1.example.com:7051 --tlsRootCertFiles /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt
```

#### Invoke Chaincode
```
peer chaincode invoke -o orderer.example.com:7050 --tls true --cafile /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem -C mychannel -n theChaincode --peerAddresses peer0.org1.example.com:7051 --tlsRootCertFiles /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt --peerAddresses peer0.org2.example.com:9051 --tlsRootCertFiles /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt -c '{"Args":["createCar", "CAR0", "Lamborghini", "Aventador S", "Gregio Silverstone", "Ibrahim"]}'
```

#### Query Chaincode
```
peer chaincode query -n theChaincode -c '{"Args":["queryCar", "CAR0"]}' -C mychannel

peer chaincode query -n theChaincode -c '{"Args":["queryAllCars"]}' -C mychannel
```

## Environment Variables

### Org1
#### Setting environment variables for Peer 0 of Org1
```
export CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/users/Admin@org1.example.com/msp
export CORE_PEER_ADDRESS=peer0.org1.example.com:7051
export CORE_PEER_LOCALMSPID="Org1MSP"
export CORE_PEER_TLS_ROOTCERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt
```
#### Setting environment variables for Peer 1 of Org1
```
export CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/users/Admin@org1.example.com/msp
export CORE_PEER_ADDRESS=peer1.org1.example.com:8051
export CORE_PEER_LOCALMSPID="Org1MSP"
export CORE_PEER_TLS_ROOTCERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer1.org1.example.com/tls/ca.crt
```

### Org 2

#### Setting environment variables for Peer 0 of Org2
```
export CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/users/Admin@org2.example.com/msp
export CORE_PEER_ADDRESS=peer0.org2.example.com:9051
export CORE_PEER_LOCALMSPID="Org2MSP"
export CORE_PEER_TLS_ROOTCERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt
```
#### Setting environment variables for Peer 1 of Org2
```
export CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/users/Admin@org2.example.com/msp
export CORE_PEER_ADDRESS=peer1.org2.example.com:10051
export CORE_PEER_LOCALMSPID="Org2MSP"
export CORE_PEER_TLS_ROOTCERT_FILE=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/peers/peer1.org2.example.com/tls/ca.crt
```

## [Next Section: Developing a RestAPI](https://github.com/sahanratnayake/HyperledgerFabricWorkshop/wiki/Section-3.1---Developing-a-RestAPI---Creating-Connection-profile)

