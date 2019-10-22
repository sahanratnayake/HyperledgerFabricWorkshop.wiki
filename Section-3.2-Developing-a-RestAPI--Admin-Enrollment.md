# Let's enroll Org1 admin

### Create a new project
Initialize a new project
```
npm init
```
Install dependencies
```
npm install fabric-ca-client
npm install fabric-network
```

## Export functions till invoke section as modules

### Enroll admin of organization
Create a new file
#### import dependencies
```
const FabricCAServices = require('fabric-ca-client');
const { FileSystemWallet, X509WalletMixin } = require('fabric-network');
const fs = require('fs');
const path = require('path');
```
#### Parse connection profile
```
const ccpPath = path.resolve(__dirname, 'connection-org1.json');
const ccpJSON = fs.readFileSync(ccpPath, 'utf8');
const ccp = JSON.parse(ccpJSON);
```
Inside a try-catch block
#### Create a new CA client for interacting with the CA
```
const caInfo = ccp.certificateAuthorities['ca.org1.example.com'];
const caTLSCACerts = caInfo.tlsCACerts.pem;
const ca = new FabricCAServices(caInfo.url, { trustedRoots: caTLSCACerts, verify: false }, caInfo.caName);
```

#### Create a new file system based wallet for managing identities.
```
const walletPath = path.join(process.cwd(), 'wallet');
const wallet = new FileSystemWallet(walletPath);
console.log(`Wallet path: ${walletPath}`);
```

#### Check to see if we've already enrolled the admin user
```
const adminExists = await wallet.exists('admin');
if (adminExists) {
   console.log('An identity for the admin user "admin" already exists in the wallet');
   return;
}
```
#### Enroll the admin user, and import the new identity into the wallet.
```
const enrollment = await ca.enroll({ enrollmentID: 'admin', enrollmentSecret: 'adminpw' });
const identity = X509WalletMixin.createIdentity('Org1MSP', enrollment.certificate, enrollment.key.toBytes());
await wallet.import('admin', identity);
console.log('Successfully enrolled admin user "admin" and imported it into the wallet');
```
### Run the function 
***

### [Next Module](https://github.com/sahanratnayake/HyperledgerFabricWorkshop/wiki/Section-3.3-Developing-a-RestAPI---Register-User)