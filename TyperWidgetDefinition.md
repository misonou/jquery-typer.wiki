```typescript
interface TyperWidgetDefinition extends TyperEventReceiver {
    element?: string;
    editable?: string;
    inline?: boolean;
    commands?: Map<TyperCommand>;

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

Describes a widget and how it behaves. This interface is mainly used by widget developer. See also [TyperEventReceiver](TyperEventReceiver).

### Properties ###

Property | Description
--- | ---
`element` | A jQuery selector that anything matched inside editable area will be considered as an instance of this widget *-or-* <br> `null` for a static widget.
`editable` | A jQuery selector that anything matched inside the widget element will be considered as an editable area.
`inline` | Indicates if the widget can be put inside paragraphs.
`commands` | Commands available when the widget is focused.
