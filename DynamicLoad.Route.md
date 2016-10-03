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
    "css": ["main.css"],            // Load css
    "js": {                         // Load javascript
      "root.js": {                  // Load root.js
        "create": "Root.create",    // Call on create
        "destroy": "Root.destroy",  // Call on destroy
        "data": {                   // Custom data
          "dataKey": "dataValue"    // Custom key and value
        }
      }
    }
  }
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