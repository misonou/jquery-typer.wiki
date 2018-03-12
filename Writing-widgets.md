To create a new widget, simply declare an simple object on `Typer.widgets`.

```javascript
Typer.widgets.myWidget = {
   // definition
   // event receivers
   click: function (e) { /* ... */ },

   // shortcuts
   ctrlQ: function (e) { /* ... */ }
};
```

## Editor widget

An editor widget is a widget without `element` option defined.
It is basically another set of event listeners and commands than those defined in constructor's options argument.

## Content widget

The element which current widget is associated is populated to `e.widget.element`.

### Handler for insert widget

### Handler for remove widget

## Options

Options can be defined to alter behavior based on passed options when creating the Typer object.

```javascript
Typer.widgets.myWidget = {
    options: {
        myOption: false
    },
    init: function (e) {
        // e.widget.options.myOption
    }
};
```

> **Note**: The `e.widget.options` property is always available. If no options are defined,
  the property will return an empty object.

Also, to enable widget by default, just set `Typer.defaultOptions.<WIDGET_NAME>` to `true`.
