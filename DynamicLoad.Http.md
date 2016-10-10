## constructor(method: string, url: string, data?: any)
```javascript
new DynamicLoad.Http("METHOD", "sume/path", {});
```

## static get(url: string): Http
```javascript
var httpGet = DynamicLoad.Http.get("sume/path");
```

## static put(url: string, data?: any): Http
```javascript
var httpPut = DynamicLoad.Http.put("sume/path", {});
```

## static post(url: string, data?: any): Http
```javascript
var httpPost = DynamicLoad.Http.post("sume/path", {});
```

## static delete(url: string, data?: any): Http
```javascript
var httpDelete = DynamicLoad.Http.delete("sume/path", {});
```

## addCallback(func: (status?: number, response?: any) => void): Http
```javascript
httpGet.addCallback(function(status, response) {
    // Get response as json
});
```

## setData(data: any): Http
```javascript
httpPost.setData({
    foo: "bar"
});
```

## asString(func: (status?: number, response?: any) => void): void
```javascript
httpGet.asString(function(status, response) {
    // Get response as json
}); // Send XMLHttpRequest.
```

## asJson(func: (status?: number, response?: any) => void): void
```javascript
httpGet.asJson(function(status, response) {
    // Get response as json
}); // Send XMLHttpRequest.
```