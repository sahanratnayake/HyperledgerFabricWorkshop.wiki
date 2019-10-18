# Let's develop a webApp to connect to RestAPI


### Functions to retrieve data from blockchain via API
#### Function to get all cars
```
$http({
                url: "http://127.0.0.1:8000/api/cars",
                method: 'GET'
            }).then(res => {
                var array = JSON.parse(res.data.cars)
                array.forEach(element => {
                    $scope.CarDetails.push(element.Record);
                });
                $scope.counter = array.length + 1;
                console.log('Key -> ' + $scope.counter)
            }).catch(err => {
                console.log(err)
            });
```

#### Function to create car
##### Create new car json
```
var newCar = {
                        "Key": newCar.Key,
                        "make": newCar.make,
                        "model": newCar.model,
                        "color": newCar.color,
                        "owner": newCar.owner
                    };
```
##### Connect to API
```
$http({
                        method: 'POST',
                        url: "http://127.0.0.1:8000/api/cars",
                        data: newCar,
                        headers: { 'Content-Type': 'application/json' }
                    }).then(() => {
                        console.log("Posted")
                    }).catch(err => {
                        console.log(err)
                    });
```

### Website
```
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">

<head>
    <title></title>
    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.2.1/css/bootstrap.min.css"
        integrity="sha384-GJzZqFGwb1QTTN6wy59ffF1BuGJpLSa9DkKMp0DgiMDm4iYMj70gZWKYbI706tWS" crossorigin="anonymous">
    <script src="https://code.jquery.com/jquery-3.3.1.slim.min.js"
        integrity="sha384-q8i/X+965DzO0rT7abK41JStQIAqVgRVzpbzo5smXKp4YfRvH+8abtTE1Pi6jizo"
        crossorigin="anonymous"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.14.6/umd/popper.min.js"
        integrity="sha384-wHAiFfRlMFy6i5SRaxvfOCifBUQy1xHdJ/yoi7FRNXMRBu5WHdZYu1hA6ZOblgut"
        crossorigin="anonymous"></script>
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.2.1/js/bootstrap.min.js"
        integrity="sha384-B0UglyR+jN6CkvvICOB2joaf5I4l3gm9GU6Hc1og6Ls7i6U/mkkaduKaBhlAXv9k"
        crossorigin="anonymous"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js"></script>
</head>

<body class="container">
    <script type="text/javascript">
        var app = angular.module('MyApp', [])
        app.controller('MyController', function ($scope, $http, $window) {
            $scope.counter = 0;
            //Make functions of following accordingly
            $scope.CarDetails = [];

            //<<<<<<<<<<<<<<<<<< Get all Cars Code Here  >>>>>>>>>>>>>>>>>>>>>>>>>>>>>>


            $scope.Add = function () {
                if ($scope.owner != "" && $scope.make != "" && $scope.model != "" && $scope.color != "") {
                    var newCar = {};
                    newCar.Key = 'CAR' + $scope.counter;
                    newCar.owner = $scope.owner;
                    newCar.make = $scope.make;
                    newCar.model = $scope.model;
                    newCar.color = $scope.color;

                   //<<<<<<<<<<<<<<<<<< Create Car Code Here  >>>>>>>>>>>>>>>>>>>>>>>>>>>>>>

                    //Add the new item to the Array to display in the html.
                    $scope.CarDetails.push(newCar);
                }

                //Clear the TextBoxes.
                $scope.owner = "";
                $scope.make = "";
                $scope.model = "";
                $scope.color = "";
            };

            $scope.ChangeOwner = function (index) {
                //Find the record using Index from Array.
                var name = $scope.CarDetails[index].owner + " " ;
                if ($window.confirm("Do you want to change owner: " + name )) {
                    //ChangeOwner the item from Array using Index.
                    $scope.CarDetails.splice(index, 1);
                }
                console.log('Change Owner pressed');
            }
        });
    </script>
    <div ng-app="MyApp" ng-controller="MyController">
        </br>
        <center>
            <h1>Car Registration</ht>
        </center>
        </br>
        <div class="form-row">
            <div class="form-group col-md-6">
                <label for="inputCity">Owner Name</label>
                <input type="text" ng-model="owner" class="form-control" placeholder="First Name" aria-label="FirstName"
                    aria-describedby="basic-addon1">
            </div>
        </div>
        <div class="form-row">
        </div>
        <div class="form-row">
            <div class="form-group col-md-6">
                <label for="inputCity">Make</label>
                <input type="text" ng-model="make" class="form-control" placeholder="Car Make" aria-label="University"
                    aria-describedby="basic-addon1">
            </div>
            <div class="form-group col-md-6">
                <label for="inputCity">Model</label>
                <input type="text" ng-model="model" class="form-control" placeholder="Car Model" aria-label="University"
                    aria-describedby="basic-addon1">
            </div>
        </div>
        <div class="form-row">
            <div class="form-group col-md-6">
                <label for="inputCity">Color</label>
                <input type="text" ng-model="color" placeholder="Car Color" class="form-control" aria-label="City"
                    id="inputCity">
            </div>
        </div>
        <input class="btn btn-success" type="button" ng-click="Add()" value="InsertRow" /></td>

        <th>
            </br>
            </br>
            <table class="table table-hover">
                <tr>
                    <th scope="col">Owner</th>
                    <th scope="col">Make</th>
                    <th scope="col">Model</th>
                    <th scope="col">Color</th>
                    <th></th>
                </tr>
                <tbody ng-repeat="m in CarDetails | orderBy : 'owner'">
                    <tr>
                        <td scope="row">{{m.owner}}</td>
                        <td>{{m.make}}</td>
                        <td>{{m.model}}</td>
                        <td>{{m.color}}</td>
                        <td><input class="btn btn-danger" type="button" ng-click="ChangeOwner($index)"
                                value="Change Owner" /></td>
                    </tr>
                </tbody>
            </table>
    </div>
</body>

</html>

```
