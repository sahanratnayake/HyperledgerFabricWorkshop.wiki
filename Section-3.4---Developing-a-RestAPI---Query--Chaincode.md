Since you have all the identities ready,
# Let's now query blockchain using the functions that you coded in chaincode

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

#### Query peer - No argument
```
const result = await contract.evaluateTransaction('chaincodeFunction');
console.log(`Transaction has been evaluated, result is: ${result.toString()}`);
```
#### Query peer - With arguments
```
const result = await contract.evaluateTransaction('chaincodeFunction',...args);
console.log(`Transaction has been evaluated, result is: ${result.toString()}`);
return result.toString()
```
***
### [Next Module](https://github.com/sahanratnayake/HyperledgerFabricWorkshop/wiki/Section-3.5---Developing-a-RestAPI--Invoke-Chaincode)