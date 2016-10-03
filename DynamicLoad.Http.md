#Example
##Get
```javascript
var DynamicLoad.Http.get("sume/path")
    .addCallback(function(status, response) {
        // Some
    })
    .asString();
```
or
```javascript
var DynamicLoad.Http.get("sume/path")
    .addCallback(function(status, response) {
        // Some
    })
    .asJson();
```