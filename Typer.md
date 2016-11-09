```typescript
interface Typer {
    readonly element: Element;

    canUndo(): boolean;
    canRedo(): boolean;
    undo(): void;
    redo(): void;
    hasCommand(commandName: string): boolean;
    getSelection(): TyperSelection;
    retainFocus(element: Element): void;
    moveCaret(node: Node, offset: number): void;
    invoke(command: string | TyperCommand): void;

    select(selection: TyperSelection): void;
    select(startNode: Node, collapse: CollapseMode): void;
    select(startNode: Node, startOffset: number | boolean, endNode: Node, endOffset?: number | boolean): void;
    select(range: Range, collapse?: CollapseMode): void;
    select(start: Range, end: Range): void;
}
```

### Properties ###

Property | Description
--- | ---
`element` | Gets the element that the editor is instantiated with.

### Methods ###

Method | Description
--- | ---
`canUndo` | Returns if there is a previous snapshot that can be restored.
`canRedo` | Returns if there is a newer snapshot that can be re-applied.
`getSelection` | Returns the current user selection on the editable content.
`hasCommand` | Returns if the command is available in the current selection.
`invoke` | Invokes the command and capture a snapshot.
`moveCaret` | Moves the caret to the specified node and offset and capture a snapshot.
`redo` | Reapplies a newer snapshot if any.
`retainFocus` | Suppresses `focusout` and `focusin` event when the editor loses focus to and regain focus from the specified element.
`select` | Selects contents and capture a snapshot.
`undo` | Restores a previous snapshot if any.