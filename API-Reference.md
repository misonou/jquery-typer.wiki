Here listed public interface of the Typer library.

Signatures are shown in [TypeScript](https://www.typescriptlang.org) typing syntax.

## Typer

```typescript
interface TyperStatic {
    COLLAPSE_START_INSIDE: number;
    COLLAPSE_START_OUTSIDE: number;
    COLLAPSE_END_INSIDE: number;
    COLLAPSE_END_OUTSIDE: number;

    new (options: TyperOptions): Typer;

    widgets: Map<TyperWidgetDefinition>;

    iterate<T>(iterator: Iterable<T>, callback: Callback<T>, from?: T): void;
    iterateToArray<T>(iterator: Iterable<T>, callback: Callback<T>, from?: T): any[];
    compareAttrs(a: Node, b: Node): boolean;
    comparePosition(a: Node, b: Node): number;
    compareRangePosition(a: Range | Node, b: Range | Node): number;
    containsOrEquals(a: Node, b: Node): boolean;
    rangeIntersects(a: Range | Node, b: Range | Node): boolean;
    rangeCovers(a: Range | Node, b: Range | Node): boolean;
    getRangeFromMouseEvent(e: MouseEvent): Range;

    createRange(selection: TyperSelection): Range;
    createRange(startNode: Node, collapse: number | boolean): Range;
    createRange(startNode: Node, startOffset: number | boolean, endNode: Node, endOffset?: number | boolean): Range;
    createRange(range: Range, collapse?: boolean): Range;
    createRange(start: Range, end: Range): Range;
}

interface Typer {
    element: Element;

    canUndo(): boolean;
    canRedo(): boolean;
    undo(): void;
    redo(): void;
    hasCommand(commandName: string): boolean;
    getSelection(): TyperSelection;
    moveCaret(node: Node, offset: number): void;
    invoke(command: string | TyperCommand): void;

    select(selection: TyperSelection): void;
    select(startNode: Node, collapse: number | boolean): void;
    select(startNode: Node, startOffset: number | boolean, endNode: Node, endOffset?: number | boolean): void;
    select(range: Range, collapse?: boolean): void;
    select(start: Range, end: Range): void;
}
```
## TyperOptions
```typescript
interface TyperOptions extends Map<any> {
    element: Element;
    controlClasses?: string;
    controlElements?: string;
    attributes?: string;
    historyLevel?: number;
    widgets?: TyperWidgetDefinition[];
    change?: TyperEventHandler;
    beforeStateChange?: TyperEventHandler;
    stateChange?: TyperEventHandler;
}
```
## TyperWidget
```typescript
interface TyperWidget {
    typer: Typer;
    id: number;
    element: Element;
    options: Map<any>;

    remove(): void;
}
```
## TyperWidgetDefinition
```typescript
interface TyperWidgetDefinition extends Map<any> {
    element: string | Element;
    inline?: boolean;
    commands?: Map<TyperCommand>;
}
```
## TyperEvent
```typescript
interface TyperEvent {
    typer: Typer;
    eventName: string;
    widget: TyperWidget;
}
```
## TyperSelection
```typescript
interface TyperSelection {
    widgets: TyperWidget[];
    editableElements: Element[];
    paragraphElements: Element[];
    selectedElements: Element[];
    previousNode: TyperNode;
    nextNode: TyperNode;
    previousTextNode: Text;
    nextTextNode: Text;
    textStart: boolean;
    textEnd: boolean;
    isSingleEditable: boolean;

    getSelectedElements(selector?: string): Element[];
    getEditableElements(widget: TyperWidget, selector?: string): Element[];
    createTreeWalker(whatToShow: number, filter?: (node: TyperNode) => number): TyperTreeWalker;
    createDOMNodeIterator(whatToShow: number, filter?: (node: Node) => number): TyperDOMNodeIterator;
}
```
## TyperTransaction
```typescript
interface TyperTransaction {
    originalSelection: TyperSelection;
    selection: TyperSelection;
    widget: TyperWidget;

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
    select(startNode: Node, collapse: number | boolean): void;
    select(startNode: Node, startOffset: number | boolean, endNode: Node, endOffset?: number | boolean): void;
    select(range: Range, collapse?: boolean): void;
    select(start: Range, end: Range): void;
}
```
## TyperNode
```typescript
interface TyperNode {
    containingElement: Element;
    element: Element | Range;
    widget: TyperWidget;
    childNodes: TyperNode[];
    childDOMNodes: Node[];
    firstChild: Node;
    lastChild: Node;

    selectedInRange(range: Range): boolean;
    createRange(collapse: number): Range;
    createDOMNodeIterator(whatToShow: number, filter?: (node: Node) => number): TyperDOMNodeIterator;
    cloneDOMNodes(deep: boolean): Node;
}
```
## TyperTreeWalker
```typescript
interface TyperTreeWalker extends Iterable<TyperNode> {
    new (root: TyperNode, whatToShow: number, filter?: (node: TyperNode) => number): TyperTreeWalker;

    whatToShow: number;
    filter: (node: TyperNode) => number;
    root: TyperNode;
    currentNode: TyperNode;

    previousSibling(): TyperNode;
    nextSibling(): TyperNode;
    firstChild(): TyperNode;
    nextSlastChildibling(): TyperNode;
    parentNode(): TyperNode;
    previousNode(): TyperNode;
    nextNode(): TyperNode;
}
```
## TyperDOMNodeIterator
```typescript
interface TyperDOMNodeIterator extends Iterable<Node> {
    new (root: Node | TyperTreeWalker, whatToShow: number, filter?: (node: Node) => number): TyperDOMNodeIterator;

    whatToShow: number;
    filter: (node: Node) => number;
    currentNode: Node;

    previousNode(): Node;
    nextNode(): Node;
}
```