```typescript
interface TyperNode {
    readonly containingElement: Element;
    readonly element: Element | Range;
    readonly widget: TyperWidget;
    readonly childNodes: TyperNode[];
    readonly childDOMNodes: Node[];
    readonly firstChild: Node;
    readonly lastChild: Node;
    readonly nodeType: TyperNodeType;

    selectedInRange(range: Range): boolean;
    createRange(collapse?: CollapseMode): Range;
    createDOMNodeIterator(whatToShow: number, filter?: (node: Node) => NodeFilterResult): TyperDOMNodeIterator;
    cloneDOMNodes(deep: boolean): Node;
}
```

### Properties ###

Property | Description
--- | ---
`childDOMNodes` | Gets a collection of child DOM nodes.
`childNodes` | Gets a collection of child nodes.
`containingElement` | Gets the element represented by the node or containing the range represented by the node.
`element` | Gets the element or range represented by the node.
`firstChild` | Gets the first direct descedant <br>*-or-* `null` if the node has no children.
`lastChild` | Gets the last direct descedant <br>*-or-* `null` if the node has no children.
`nodeType` | Gets the node type. See [TyperNodeType](TyperNodeType).
`widget` | Gets the closest widget that contains the node. 

### Methods ###

Method | Description
--- | ---
`createRange` | Creates a range that covers the node or a collapsed range by specifying collapse mode.
`createDOMNodeIterator` | Creates an iterator that returns all or specified DOM nodes.
`cloneDOMNodes` | Creates a copy of child DOM nodes and optionally all descendants.
`selectedInRange` | Returns `true` if the node is included in the specified range.