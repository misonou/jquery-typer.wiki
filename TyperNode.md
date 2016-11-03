```typescript
declare enum TyperNodeType {
    NODE_WIDGET = 1,
    NODE_EDITABLE = 2,
    NODE_PARAGRAPH = 4,
    NODE_OUTER_PARAGRAPH = 8,
    NODE_INLINE = 16,
    NODE_SHOW_EDITABLE = 4096,
}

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
    createRange(collapse: number): Range;
    createDOMNodeIterator(whatToShow: number, filter?: (node: Node) => NodeFilterResult): TyperDOMNodeIterator;
    cloneDOMNodes(deep: boolean): Node;
}
```