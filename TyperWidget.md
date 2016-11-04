```typescript
interface TyperWidget {
    readonly typer: Typer;
    readonly id: number;
    readonly element: Element;
    readonly options: Map<any>;

    remove(): void;
}
```

Represents an instantiated widget in the editor.

### Properties ###

Property | Description
--- | ---
`typer` | Gets the editor where the widget is instantiated in.
`id` | Gets the internal identifier to the originated widget definition.
`element` | Gets the DOM element which the widget is associated *-or-* <br> `null` if the widget is a static widget.
`options` | Gets the object of options supplied. See [passing options to widget](Widgets#passing-options-to-widget).

### Methods ###

Method | Description
--- | ---
`remove` | Remove the widget from the editor.