
```typescript
interface TyperEvent {
    readonly typer: Typer;
    readonly eventName: string;
    readonly widget: TyperWidget;
}
```

Provides information to an event.

### Properties ###

Property | Description
--- | ---
`typer` | Gets the editor where the event is triggered.
`eventName` | Gets the name of the event.
`widget` | Gets the widget if the event is listened by a widget.