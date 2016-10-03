#Example
##Run route
Call DynamicLoad.Route.run
```javascript
DynamicLoad.Route.run("route.json");
```

route.json
```json
{
  "/": {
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