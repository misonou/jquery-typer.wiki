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
    lastChild(): TyperNode;
    parentNode(): TyperNode;
    previousNode(): TyperNode;
    nextNode(): TyperNode;
}
```

### Constructors ###

Parameters | Description
--- | ---
`root` | A node where the tree walker traverse the sub-tree under. No nodes outside the root node will be returned.
`whatToShow` | Specifies what types of nodes should be returned. See [`TreeWalker.whatToShow` on MDN](https://developer.mozilla.org/en-US/docs/Web/API/TreeWalker/whatToShow).
`filter` | Receives a node and returned if the node should be returned, skipped, or rejected. See [`TreeWalker.filter`  on MDN](https://developer.mozilla.org/en-US/docs/Web/API/TreeWalker/filter).

### Properties ###

Property | Description
--- | ---
`whatToShow` | Gets the types of nodes that should be returned passed to the constructor.
`filter` | Get the filter function passed to the constructor.
`root` | Gets the root node passed to the constructor.
`currentNode` | Gets or sets the current node.

### Methods ###

Method | Description
--- | ---
`previousSibling` | Returns the previous sibling that is accepted *-or-* <br> `null` if there is no acceptable node which is the previous sibling of the current node.
`nextSibling` | Returns the next sibling that is accepted *-or-* <br> `null` if there is no acceptable node which is the next sibling of the current node.
`firstChild` | Returns the first descendant node that is accepted *-or-* <br> `null` if there is no acceptable descendants.
`lastChild` | Returns the last descendant node that is accepted *-or-* <br> `null` if there is no acceptable descendants.
`parentNode` | Returns the first ancestor node that is accepted *-or-* <br> `null` if there is no acceptable ancestors.
`previousNode` | Returns the previous accepted node *-or-* <br> `null` if there is no acceptable node preceding the current node in document order.
`nextNode` | Returns the accepted node *-or-* <br> `null` if there is no next acceptable node following the current node in document order.
