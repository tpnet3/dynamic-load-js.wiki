# Example
## Run route
Call method
```javascript
DynamicLoad.Route.run("route.json");
```

route.json
```javascript
{
  "/{paramKey}": {                  // Require: url rule. {*}: All, {something}: Parameter
    "html": "root.html",            // Require: Load html in body
    "css": ["main.css"],            // Optional: Load css
    "js": {                         // Optional: Load javascript
      "root.js": {                  // Optional: Load root.js
        "create": "Root.create",    // Optional: Call on create
        "destroy": "Root.destroy",  // Optional: Call on destroy
        "data": {                   // Optional: Custom data
          "dataKey": "dataValue"    // Optional: Custom key and value
        }
      }
    }
  }
}
```
```javascript
{
  "/": "another.json"  // Load another.json as route.json
}
```
root.js
```javascript
var Root = {
  create: function(params, data) {
    // params = {paramKey: paramValue, ...}
    // data = {dataKey: dataValue, ...}
  },
  destroy: function(params, data) {
    // params = {paramKey: paramValue, ...}
    // data = {dataKey: dataValue, ...}
  }
}
```