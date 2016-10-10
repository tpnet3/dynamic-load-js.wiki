#Example
## static get(url: string): Http
```javascript
DynamicLoad.Http.get("sume/path")
    .addCallback(function(status, response) {
        // Get response as string
    })
    .asString();
```
or
```javascript
DynamicLoad.Http.get("sume/path")
    .addCallback(function(status, response) {
        // Get response as json
    })
    .asJson();
```

## static put(url: string, data?: any): Http
```javascript
DynamicLoad.Http.put("sume/path", {});
```javascript

## static post(url: string, data?: any): Http
```javascript
DynamicLoad.Http.post("sume/path", {});
```javascript

## static delete(url: string, data?: any): Http
```javascript
DynamicLoad.Http.delete("sume/path", {});
```javascript
