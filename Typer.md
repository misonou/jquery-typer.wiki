```typescript
interface Typer extends TyperEventReceiver {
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