### constructor(element: HTMLElement)
```javascript
var element = new DynamicLoad.Element(document.getElementById("foo"));
```

### getNodes(): [{nodes: Node[]}]
```javascript
element.getNodes();
```

### bind(data: {[index: string]: any}): Element
```javascript
element.bind({ bar: "first" });
```

### refresh(): Element
```javascript
element.refresh();
```

### repeat(data: [{[index: string]: any}], refresh?: boolean): Element
```javascript
element.repeat([{ bar: "first" }, { bar: "second" }], true);
```