```typescript
interface TyperEventHandler {
    (event: TyperEvent, ...rest): any;
}

interface TyperEventReceiver {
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

    [name: string]: TyperEventHandler;
}
```

Interface `TyperEventReceiver` defines objects that can receive events from the Typer editor.

See [Working with events](Working-with-events).