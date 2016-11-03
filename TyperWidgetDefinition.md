```typescript
interface TyperWidgetDefinition extends Map<any>, TyperEventReceiver {
    element: string | Element;
    inline?: boolean;
    commands?: Map<TyperCommand>;
}
```