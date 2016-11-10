```typescript
interface TyperEventReceiver extends Map<TyperEventHandler> {
    init?: TyperEventHandler;
    destroy?: TyperEventHandler;
    change?: TyperEventHandler;
    beforeStateChange?: TyperEventHandler;
    stateChange?: TyperEventHandler;
    focusin?: TyperEventHandler;
    focusout?: TyperEventHandler;
    widgetInit?: TyperEventHandler;
    widgetDestory?: TyperEventHandler;
    widgetFocusin?: TyperEventHandler;
    widgetFocusout?: TyperEventHandler;
}
```

Interface `TyperEventReceiver` defines objects that can receive events from the Typer editor.

See [Working with events](Working-with-events).