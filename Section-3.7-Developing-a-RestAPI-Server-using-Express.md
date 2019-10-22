### Now that you've developed all functions needed for the API
# Let's develop the API using Express
![App Communication](https://github.com/sahanratnayake/HyperledgerFabricWorkshop/blob/master/AppCommunication.jpg?raw=true)
## Router
#### Import express
```
const express = require('express');
```

#### Import controller functions
```
const queryBlockchain = require('./carController');
```
#### Create Router
```
const router = express.Router();
```

#### Routes without id
Call the function according to it's operation
```
router.route('/')
    .get(getAllCars)
    .post(createCar);    
```
#### Routes with id (optional)
```
router.route('/:id')
    .get(getCar)
    .patch(changeOwner);
```
#### Export router
```
module.exports = router;
```

## API

#### Install express
```
npm install express
```

#### Import dependencies
```
const express = require('express');
const carRouter = require('./carRoutes');
```
#### Define server
```
const portNum =  8000;
const app = express();
app.use(express.json())
```
#### Mounting router as middlewear for the tours requests
```
app.use('/api/cars', carRouter);
```
#### Creating server
```
app.listen(portNum, '127.0.0.1', () => {
    console.log(`App running on port ${portNum}......`);

});
```
## You have successfully developed your own RestAPI

***
### [Next Section: Connect WebApp to Blockchain](https://github.com/sahanratnayake/HyperledgerFabricWorkshop/wiki/Section-4---Connecting-WebApp-to-Blockchain)