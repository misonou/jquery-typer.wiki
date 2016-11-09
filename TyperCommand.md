```typescript
interface TyperCommand {
    (tx: TyperTransaction, ...rest): any;
}
```

A command is a function that manipulates content in the editor.
The function may receives additional arguments if the command is invoked by name.

### Parameters

Parameter | Description
--- | ---
`tx` | Transaction object that provides controls on the editor. See [TyperTransaction](TyperTransaction).

### Examples

#### Example 1: Calling command with arguments 

```javascript
var typer = new Typer({
    /* ... */
    widgets: {
        commands : {
            // registered to Typer with the name `variadic`
            // that prints out the number of arguments passes to the function
            variadic: function (tx) {
                console.log(arguments.length);
            }
        }
    }
});
typer.invoke('variadic', 1, 2, 3); // prints "4" to console
```
