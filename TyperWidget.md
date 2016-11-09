```typescript
interface TyperWidget {
    readonly typer: Typer;
    readonly id: number;
    readonly element: Element;
    readonly options: Map<any>;

    remove(): void;
}
```

Represents an instantiated widget in the editor.

### Properties ###

Property | Description
--- | ---
`typer` | Gets the editor where the widget is instantiated in.
`id` | Gets the internal identifier to the originated widget definition.
`element` | Gets the DOM element which the widget is associated *-or-* <br> `null` if the widget is a static widget.
`options` | Gets the object of options supplied. See example below.

### Methods ###

Method | Description
--- | ---
`remove` | Remove the widget from content.

### Examples

#### Example 1: Getting options passed to the widget

```javascript
// defines a custom widget that prints out option when initializing
Typer.widgets.customWidget = {
    init: function (e) {
        var options = e.widget.options;
        console.log(options.value);
    }
};

var typer = new Typer({
    /* ... */
    customWidget: {
        // prints "1" to console 
        // when this static widget is initializing on start up
        value: 1
    }
});
```