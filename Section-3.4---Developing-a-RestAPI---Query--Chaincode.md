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