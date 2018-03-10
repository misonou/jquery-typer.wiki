History (or snapshots) are automatically recorded.

Generally invocation of commands, or DOM manipulation will cause a snapshot to be captured.
However, the snapshot is done asynchronously and not every state are captured.

```javascript
// initialized state, cannot undo 
typer.canUndo(); // false

typer.invoke('someCommand');

// snapshot is not yet captured
typer.canUndo(); // false

setTimeout(function () {
    typer.canUndo(); // true
    typer.undo();    // revert back to init state

    typer.canRedo(); // true
    typer.redo();    // back to latest state
});
```
