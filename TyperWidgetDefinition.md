```typescript
interface TyperWidgetDefinition extends Map<any>, TyperWidgetBase {
    element: string | Element;
    inline?: boolean;
    commands?: Map<TyperCommand>;
}
```