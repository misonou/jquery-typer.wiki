```typescript
interface TyperWidgetDefinition extends Map<any>, TyperEventReceiver {
    element?: string | Element;
    editable?: string;
    inline?: boolean;
    commands?: Map<TyperCommand>;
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
