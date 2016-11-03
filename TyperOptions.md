```typescript
interface TyperOptions extends Map<any>, TyperEventReceiver {
    element: Element;
    controlClasses?: string;
    controlElements?: string;
    attributes?: string;
    historyLevel?: number;
    widgets?: TyperWidgetDefinition[];
}
```