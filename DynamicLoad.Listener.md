### constructor(element: HTMLElement)
```javascript
var listener = new DynamicLoad.Listener(document.getElementById("foo"));
```

### inViewport(el: HTMLElement, callback: (visible: boolean) => void): Listener
```javascript
listener.inViewport(document.getElementById("bar"), function(visible) {
    // do
})
```

### destroy(): Listener
```javascript
listener.destroy();
```