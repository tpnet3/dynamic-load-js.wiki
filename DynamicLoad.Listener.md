### constructor(element: HTMLElement)
```javascript
var listener = new DynamicLoad.Listener(document.getElementById("foo"));
```

### inViewport(el: HTMLElement, callback: () => void): Listener
```javascript
listener.inViewport(document.getElementById("bar"), function() {
    // do
})
```

### destroy(): Listener
```javascript
listener.destroy();
```