Since you've developed all functions to handle chaincode functions, let's now use them to develop functions to handle API calls.
#### Import all chaincode functions that you deployed as modules
```
const queryBlockchain = require('./query');
const invokeBlockchain = require('./invoke');
```


### CAR ROUTE HANDLERS
#### Function 1 - Get all cars
```
function getAllCars(req, res) {
    queryBlockchain('org1', 'user1', 'mychannel', 'fabcar', 'queryAllCars').then(cars => {
        console.log(cars);
        res.status(200).json(
            {   //Correct way of sending replies
                status: 'success',
                result: cars.length,
                    cars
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
        // createCar', 'CAR12', 'Honda', 'Accord', 'Black', 'Tom'
        invokeBlockchain('org1', 'user1', 'mychannel', 'fabcar', 'createCar', 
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
***
### [Next: Develop API using Express](https://github.com/sahanratnayake/HyperledgerFabricWorkshop/wiki/Section-3.7-Developing-a-RestAPI-Server-using-Express)