#Example
##Get
```javascript
var DynamicLoad.Http.get("sume/path")
    .addCallback(function(status, response) {
        // Get response as string
    })
    .asString();
```
or
```javascript
var DynamicLoad.Http.get("sume/path")
    .addCallback(function(status, response) {
        // Get response as json
    })
    .asJson();
```