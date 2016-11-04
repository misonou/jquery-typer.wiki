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

`TyperDOMNodeIterator` iterates over DOM nodes in the editable content similar to the standard `NodeIterator`,
except that nodes that are not directly editable by users (e.g. widgets) will not be iterated.

### Constructors ###

Parameters | Description
--- | ---
`root` | A [`TyperTreeWalker`](TyperTreeWalker) or DOM node to start iterate in.
`whatToShow` | Specifies what types of nodes should be returned. See [`NodeIterator.whatToShow` on MDN](https://developer.mozilla.org/en-US/docs/Web/API/NodeIterator/whatToShow).
`filter` | Receives a node and returned if the node should be returned, skipped, or rejected. See [`NodeIterator.filter`  on MDN](https://developer.mozilla.org/en-US/docs/Web/API/NodeIterator/filter).

### Properties ###

Property | Description
--- | ---
`whatToShow` | Gets the types of nodes that should be returned as specified in constructor.
`filter` | Get the filter function as specified in constructor.
`currentNode` | Gets or sets the current node.

### Methods ###

Method | Description
--- | ---
`previousNode` | Returns the previous accepted node *-or-* <br> `null` if there is no previous acceptable node.
`nextNode` | Returns the next accepted node *-or-* <br> `null` if there is no next acceptable node.
