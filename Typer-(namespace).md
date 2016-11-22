```typescript
interface TyperStatic {
    readonly COLLAPSE_START_INSIDE: CollapseModeIntValue;
    readonly COLLAPSE_START_OUTSIDE: CollapseModeIntValue;
    readonly COLLAPSE_END_INSIDE: CollapseModeIntValue;
    readonly COLLAPSE_END_OUTSIDE: CollapseModeIntValue;
    readonly NODE_WIDGET: TyperNodeType;
    readonly NODE_EDITABLE: TyperNodeType;
    readonly NODE_PARAGRAPH: TyperNodeType;
    readonly NODE_OUTER_PARAGRAPH: TyperNodeType;
    readonly NODE_INLINE: TyperNodeType;
    readonly NODE_EDITABLE_INLINE: TyperNodeType;
    readonly NODE_SHOW_EDITABLE: TyperNodeType;
    readonly ZWSP: string;
    readonly ZWSP_ENTITY: string;

    new (options: TyperOptions): Typer;

    widgets: Map<TyperWidgetDefinition>;

    iterate<T>(iterator: Iterable<T>, callback: Callback<T>, from?: T): void;
    iterateToArray<T>(iterator: Iterable<T>, callback: Callback<T>, from?: T): any[];
    compareAttrs(a: Node, b: Node, strict?: boolean): boolean;
    comparePosition(a: Node, b: Node, strict?: boolean): number;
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

### Constructor ###

Parameter | Description
--- | ---
`options` | Specifies options passed to the editor. See [`TyperOptions`](TyperOptions)

### Properties ###

Property | Description
--- | ---
`COLLAPSE_END_INSIDE` | See [`CollapseMode.COLLAPSE_END_INSIDE`](CollapseMode)
`COLLAPSE_END_OUTSIDE` | See [`CollapseMode.COLLAPSE_END_OUTSIDE`](CollapseMode)
`COLLAPSE_START_INSIDE` | See [`CollapseMode.COLLAPSE_START_INSIDE`](CollapseMode)
`COLLAPSE_START_OUTSIDE` | See [`CollapseMode.COLLAPSE_START_OUTSIDE`](CollapseMode)
`widgets` | Gets the collection of defined widgets.

### Methods ###

Method | Description
--- | ---
`compareAttrs` | Returns `true` if the two element contains the same attributes and their corresponding values.
`comparePosition` | Compares the position of two elements and returns <br> `NaN` if `strict` is set to `true` and one contains another *-or-* <br>`-1` if `a` precedes `b` *-or-* <br> `0` if `a` and `b` refer to the same element *-or-* <br> `1` if `a` follows `b`
`compareRangePosition` | Compares the position of two ranges and returns <br> `NaN` if `strict` is set to `true` and one intersects another *-or-* <br>`-1` if `a` precedes `b` *-or-* <br> `0` if `a` and `b` refer to the same range *-or-* <br> `1` if `a` follows `b`
`containsOrEquals` | Returns `true` if `a` contains `b` or both refer to the same element.
`createRange` |
`getRangeFromMouseEvent` |
`iterate` | 
`iterateToArray` | 
`rangeCovers` | Returns `true` if `a` covers `b`.
`rangeIntersects` | Returns `true` if the two ranges has intersections.