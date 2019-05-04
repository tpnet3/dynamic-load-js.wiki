# Example

## Load
```javascript
var loaded = DynamicLoad.LoadJs
    .getInstance("some/path/script.js")
    .addCallback(function() {
        // Some
    })
    .load();
```

## Destroy
```javascript
loaded.destroy();
```
or
```javascript
DynamicLoad.LoadJs.destroy();
```