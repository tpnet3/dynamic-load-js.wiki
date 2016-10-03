#Example
##Run route
Call method
```javascript
DynamicLoad.Route.run("route.json");
```

route.json
```javascript
{
  "/": { // comment
    "html": "root.html",
    "js": {
      "root.js": {
        "create": "Root.create",
        "destroy": "Root.destroy",
        "data": {
          "key": "value"
        }
      }
    }
  }
}
```