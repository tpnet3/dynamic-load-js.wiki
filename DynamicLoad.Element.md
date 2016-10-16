###constructor(element: HTMLElement)
```javascript
var element = new DynamicLoad.Element(document.getElementById("foo"));
```

###bind(data: {[index: string]: any}): Element
```javascript
element.bind({ bar: "first" });
```

###repeat(data: [{[index: string]: any}]): Element
```javascript
element.repeat([{ bar: "first" }, { bar: "second" }]);
```