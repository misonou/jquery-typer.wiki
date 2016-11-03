```typescript
type CollapseMode = boolean | CollapseModeIntValue;

declare enum CollapseModeIntValue {
    COLLAPSE_START_INSIDE = 7,
    COLLAPSE_START_OUTSIDE = 6,
    COLLAPSE_END_INSIDE = 3,
    COLLAPSE_END_OUTSIDE = 2,
}
```