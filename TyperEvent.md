
```typescript
interface TyperEvent {
    readonly typer: Typer;
    readonly eventName: string;
    readonly widget: TyperWidget;
}

interface TyperEventHandler {
    (event: TyperEvent): any;
}
```