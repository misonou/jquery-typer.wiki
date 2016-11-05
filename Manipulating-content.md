Contents inside editable areas can also be directly manipulated. However it should be done 
within a transaction. Current state is recorded when the transaction ends. Otherwise your
changes may be lost when user undo or redo.

To manipulate content in transaction, it is similar to invoke an existing command.
Instead of specify the command name, a function can be passed as argument.

```javascript
typer.invoke(function (tx) {
    // do manipulation here
});
```