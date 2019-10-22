# Let's now invoke blockchain using the functions that you coded in chaincode

#### Import dependencies
```
const { FileSystemWallet, Gateway } = require('fabric-network');
const path = require('path');
```

#### Open connection profile
```
const ccpPath = path.resolve(__dirname, 'connection-org1.json');
```

Create a new function to query with try-catch
#### Open file system based wallet for managing identities
```
const walletPath = path.join(process.cwd(), 'wallet');
const wallet = new FileSystemWallet(walletPath);
console.log(`Wallet path: ${walletPath}`);
```

#### Check to see if user exist in wallet
```
const userExists = await wallet.exists('user1');
if (!userExists) {
      console.log('An identity for the user "user1" does not exist in the wallet');
      console.log('Run the registerUser.js application before retrying');
      return;
}
```

#### Create a new gateway for connecting to our peer node and provide user
```
const gateway = new Gateway();
await gateway.connect(ccpPath, { wallet, identity: 'user1', discovery: { enabled: true, asLocalhost: true } });
```
#### Get the network (channel) our contract is deployed to
```
const network = await gateway.getNetwork('mychannel')
```
#### Get the contract from the network
```
const contract = network.getContract('chaincodeName');
```

#### Invoke peer
```
await contract.submitTransaction('chaincodeFunction', 'arg1', 'arg2', 'arg3');
        console.log('Transaction has been submitted');
```

#### Disconnect from the gateway
```
await gateway.disconnect();
```
### Congratulations! Now you have developed all functions required to communicate with blockchain peers. Now test them out.
***
### [Next: Develop controller functions for API](https://github.com/sahanratnayake/HyperledgerFabricWorkshop/wiki/Section-3.6-Developing-a-RestAPI-Router-Controller-Functions)