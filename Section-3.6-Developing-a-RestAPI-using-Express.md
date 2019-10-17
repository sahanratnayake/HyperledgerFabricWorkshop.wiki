Now that you've developed all functions needed for the API,
# Let's develop the API
## Router
#### Import all chaincode functions
```
const queryBlockchain = require('./query');
const invokeBlockchain = require('./invoke');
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
#### Routes with id 
```
router.route('/:id')
    .get(getCar)
    .patch(changeOwner);
```
#### Export router
```
module.exports = router;
```
### CAR ROUTE HANDLERS
#### Function 1 - Get all cars
```
function getAllCars(req, res) {
    queryBlockchain('queryAllCars').then(cars => {
        console.log(cars);
        res.status(200).json(
            {   //Correct way of sending replies
                status: 'success',
                result: cars.length,
                data: {
                    cars
                }
            })
    }).catch(err => {
        return res.status(404).json({
            status: 'fail',
            message: err
        });
    });
}
```
#### Function 2 - Create a car
```
function createCar(req, res) {
        const newCar = Object.assign(req.body); 
        invokeBlockchain('createCar', 
                                newCar.Key, 
                                newCar.make,
                                newCar.model,
                                newCar.color,
                                newCar.owner)
            .then(() => {
            console.log("Invoked");
            res.status(201).json({
                status: 'success',
                data: {
                    car: newCar
                }
            });
        }).catch(err => {
            return res.status(404).json({
                status: 'fail',
                message: err
            });
        });
}

```
## API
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
