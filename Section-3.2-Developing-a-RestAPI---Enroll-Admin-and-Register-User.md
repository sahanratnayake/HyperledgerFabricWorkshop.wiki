# Let's enroll admin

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
### Enroll admin of organization
Create a new file
#### import dependencies
```
const FabricCAServices = require('fabric-ca-client');
const { FileSystemWallet, X509WalletMixin } = require('fabric-network');
const fs = require('fs');
const path = require('path');
```
Parse connection profile
```
const ccpPath = path.resolve(__dirname, 'connection-org1.json');
const ccpJSON = fs.readFileSync(ccpPath, 'utf8');
const ccp = JSON.parse(ccpJSON);
```
