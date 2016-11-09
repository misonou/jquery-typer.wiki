```typescript
declare enum TyperNodeType {
    NODE_WIDGET = 1,
    NODE_EDITABLE = 2,
    NODE_PARAGRAPH = 4,
    NODE_OUTER_PARAGRAPH = 8,
    NODE_INLINE = 16,
    NODE_SHOW_EDITABLE = 4096,
}
```

Value | Description
--- | ---
`NODE_WIDGET` | Describes a node to be a widget or a part of a widget that is non-editable to user. 
`NODE_EDITABLE` | Describes a node to be an editable area in a widget.
`NODE_PARAGRAPH` | Describes a node to be a paragraph that can only contains inline content.
`NODE_OUTER_PARAGRAPH` | Describes a node to be a paragraph that also contains paragraphs. 
`NODE_INLINE` | Describes a node that contains inline content.
`NODE_SHOW_EDITABLE` | When used in `TyperTreeWalker`, content inside widgets are also returned.