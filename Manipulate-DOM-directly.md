Although changes to DOM are tracked automatically, changes may not be immediately reflected on
editor's internal state. In this case, codes afterwards may not work properly.

To ensure the internal state to be valid, any DOM manipulation should be done using `typer.invoke()`.

```javascript
var node = typer.getNode(myElm);

typer.invoke(function (tx) {
    // do manipulation here
    $(newElement).appendTo(typer.element);
});

// the internal state is valid
// we can safely accessing the node tree 
node.childNodes.forEach(function (v) {
    // do another stuff
});
```
