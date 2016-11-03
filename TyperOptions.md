```typescript
interface TyperOptions extends Map<any>, TyperWidgetBase {
    element: Element;
    controlClasses?: string;
    controlElements?: string;
    attributes?: string;
    historyLevel?: number;
    widgets?: TyperWidgetDefinition[];
}
```