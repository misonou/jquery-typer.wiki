```typescript
interface TyperOptions extends Map<any>, TyperEventReceiver {
    element: Element;
    controlClasses?: string;
    controlElements?: string;
    attributes?: string;
    historyLevel?: number;
    widgets?: TyperWidgetDefinition[];

    // inherited members from TyperEventReceiver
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

    // inherited members from Map<any>
    [name: string]: any;
}
```

Specifies options that is passed to the editor to control its behaviors. See also [TyperEventReceiver](TyperEventReceiver).

### Properties ###

Property | Description
--- | ---
`attributes` | Specifies whitespace-seperated list of attribute names allowed.
`controlClasses` | Specifies whitespace-seperated list of CSS classes that is only for editing purpose and are stripped when formatting content to HTML.
`controlElements` | Specifies a jQuery selector that marks certain elements as inserted for editing purpose and are stripped when formatting content to HTML.
`element` | Specifies the element that the editor is instantiated with. The element and its content will become editable.
`historyLevel` | Specifies maximum number of snapshots stored.
`widgets` | Specifies widgets that are not predefined in `Typer.widgets`.
`[name: string]` | Specifies event handlers or options passed to widgets.