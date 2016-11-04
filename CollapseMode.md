```typescript
type CollapseMode = boolean | CollapseModeIntValue;

declare enum CollapseModeIntValue {
    COLLAPSE_START_INSIDE = 7,
    COLLAPSE_START_OUTSIDE = 6,
    COLLAPSE_END_INSIDE = 3,
    COLLAPSE_END_OUTSIDE = 2,
}
```

Specifies how a range or selection to an element should be collapsed.

Value | Range | Element
--- | --- | ---
`true` | Collapse to start | - (Note)
`false` | Collapse to end | - (Note)
`COLLAPSE_START_INSIDE` | Collapse to start | Collapse to the position before the first child
`COLLAPSE_START_OUTSIDE` | Collapse to start | Collapse to the position before the element
`COLLAPSE_END_INSIDE` | Collapse to end | Collapse to the position after the last child
`COLLAPSE_END_OUTSIDE` | Collapse to end | Collapse to the position after the element

> **Note:** `CollapseMode` is used in `createRange` and `select` methods. Supplying boolean values
  for an element will result in calling different overload.