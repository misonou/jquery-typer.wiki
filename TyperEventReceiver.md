```typescript
interface TyperEventHandler {
    (event: TyperEvent): any;
}

interface TyperEventReceiver {
    init?: TyperEventHandler;
    destroy?: TyperEventHandler;
    change?: TyperEventHandler;
    beforeStateChange?: TyperEventHandler;
    stateChange?: TyperEventHandler;
    focusin?: TyperEventHandler;
    focusout?: TyperEventHandler;
}
```