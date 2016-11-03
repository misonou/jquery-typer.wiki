```typescript
interface TyperDOMNodeIterator extends Iterable<Node> {
    new (root: Node | TyperTreeWalker, whatToShow: number, filter?: (node: Node) => NodeFilterResult): TyperDOMNodeIterator;

    readonly whatToShow: number;
    readonly filter: (node: Node) => NodeFilterResult;
    currentNode: Node;

    previousNode(): Node;
    nextNode(): Node;
}
```