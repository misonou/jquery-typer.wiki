```typescript
declare enum CollapseModeIntValue {
    COLLAPSE_START_INSIDE = 7,
    COLLAPSE_START_OUTSIDE = 6,
    COLLAPSE_END_INSIDE = 3,
    COLLAPSE_END_OUTSIDE = 2,
}

interface TyperStatic {
    readonly COLLAPSE_START_INSIDE: CollapseModeIntValue;
    readonly COLLAPSE_START_OUTSIDE: CollapseModeIntValue;
    readonly COLLAPSE_END_INSIDE: CollapseModeIntValue;
    readonly COLLAPSE_END_OUTSIDE: CollapseModeIntValue;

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
    createRange(startNode: Node, collapse: CollapseMode): Range;
    createRange(startNode: Node, startOffset: number | boolean, endNode: Node, endOffset?: number | boolean): Range;
    createRange(range: Range, collapse?: CollapseMode): Range;
    createRange(start: Range, end: Range): Range;
}
```