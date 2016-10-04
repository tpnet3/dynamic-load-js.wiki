#Example

##Put
```javascript
var loaded = DynamicLoad.LoadHtml
    .getInstance("some/path/text.html")
    .addCallback(function() {
        // Some
    })
    .put(document.getElementById("some"));
```

##Append
```javascript
var loaded = DynamicLoad.LoadHtml
    .getInstance("some/path/text.html")
    .addCallback(function() {
        // Some
    })
    .append(document.getElementById("some"));
```

##Destroy
```javascript
loaded.destroy();
```
or
```javascript
DynamicLoad.LoadHtml
    .getInstance("some/path/text.html")
    .destroy(document.getElementById("some"));
```