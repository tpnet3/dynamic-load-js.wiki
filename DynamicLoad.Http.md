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