```typescript
interface TyperTreeWalker extends Iterable<TyperNode> {
    new (root: TyperNode, whatToShow: number, filter?: (node: TyperNode) => NodeFilterResult): TyperTreeWalker;

    readonly whatToShow: number;
    readonly filter: (node: TyperNode) => NodeFilterResult;
    readonly root: TyperNode;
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