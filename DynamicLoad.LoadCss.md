# Example

## Load
```javascript
var loaded = DynamicLoad.LoadCss
    .getInstance("some/path/style.css")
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
DynamicLoad.LoadCss
    .getInstance("some/path/style.css")
    .destroy();
```