#Example

##Put
```javascript
var loaded = DynamicLoad.LoadHtml
    .getInstance("some/path/text.html")
    .addCallback(function() {
        // Some
    })
    .put(document.getElementById("some")); // innerHTML
```

##Append
```javascript
var loaded = DynamicLoad.LoadHtml
    .getInstance("some/path/text.html")
    .addCallback(function() {
        // Some
    })
    .append(document.getElementById("some")); // appendChild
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