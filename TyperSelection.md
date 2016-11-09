
```typescript
interface TyperSelection {
    readonly widgets: TyperWidget[];
    readonly editableElements: Element[];
    readonly paragraphElements: Element[];
    readonly selectedElements: Element[];
    readonly previousNode: TyperNode;
    readonly nextNode: TyperNode;
    readonly previousTextNode: Text;
    readonly nextTextNode: Text;
    readonly textStart: boolean;
    readonly textEnd: boolean;
    readonly isSingleEditable: boolean;

    getSelectedElements(selector?: string): Element[];
    getEditableElements(widget: TyperWidget, selector?: string): Element[];
    createTreeWalker(whatToShow: number, filter?: (node: TyperNode) => NodeFilterResult): TyperTreeWalker;
    createDOMNodeIterator(whatToShow: number, filter?: (node: Node) => NodeFilterResult): TyperDOMNodeIterator;
}
```

### Properties ###

Property | Description
--- | ---

### Methods ###

Method | Description
--- | ---