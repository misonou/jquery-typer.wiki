```typescript
interface TyperCommand {
    (tx: TyperTransaction, ...rest): any;
}
```

A command is a function that manipulates content in the editor.

### Parameters

Parameter | Description
--- | ---
`tx` | Transaction object that provides controls on the editor. See [TyperTransaction](TyperTransaction).

The function may receives additional arguments if the command is invoked by name.

```javascript
// registered to Typer with the name `variadic`
function variadicCommand(tx) {
    console.log(arguments.length); // 4
}

typer.invoke('variadic', 1, 2, 3);
```
