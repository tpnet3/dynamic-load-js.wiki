#Example
##Run route
Call method
```javascript
DynamicLoad.Route.run("route.json");
```

route.json
```javascript
{
  "/{paramKey}": {                  // url rule. {*}: All, {something}: Parameter
    "html": "root.html",            // Load html in body
    "css": ["main.css"],            // Optionally: Load css
    "js": {                         // Optionally: Load javascript
      "root.js": {                  // Optionally: Load root.js
        "create": "Root.create",    // Optionally: Call on create
        "destroy": "Root.destroy",  // Optionally: Call on destroy
        "data": {                   // Optionally: Custom data
          "dataKey": "dataValue"    // Optionally: Custom key and value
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