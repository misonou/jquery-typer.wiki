```typescript
interface TyperTransaction {
    readonly originalSelection: TyperSelection;
    readonly selection: TyperSelection;
    readonly widget: TyperWidget;

    remove(node: Node): void;
    normalize(range?: Range | Node): void;
    invoke(command: string | TyperCommand): void;
    hasCommand(commandName: string): boolean;
    insertText(text: string): void;
    insertHtml(content: string | Node): void;
    execCommand(commandName: string, ...args): void;
    getSelectedText(): string;
    getSelectedTextNodes(): Text[];
    moveCaret(node: Node, offset: number): void;
    restoreSelection(): void;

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

### Methods ###

Method | Description
--- | ---