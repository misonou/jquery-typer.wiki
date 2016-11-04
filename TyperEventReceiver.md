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

Both `TyperOption` and `TyperWidgetDefinition` includes the interface, 
meaning that you can listen events on editor level or widget level.
Below lists out standard events ad their behaviors on different target: 

Event | Editor / Static Widget | Content Widget
--- | --- | ---
`init` | When editor is initialized | When widget is initialized
`destroy` | - | When widget is removed
`change` | When content is changed after last snapshot | (Same)
`beforeStateChange` | Before `stateChange` event | (Same)
`stateChange` | When content or selection is changed | (Same)
`focusin` | When editor is focused | When widget is directly selected
`focusout` | When focus leaves editor | When widget is no longer directly selected
`widgetInit` | When widget is initialized | -
`widgetDestory` | When widget is removed | -
`widgetFocusin` | When widget is directly selected | -
`widgetFocusout` | When widget is no longer directly selected | -

### Keystoke events

Other than standard events, all event receivers can listen arbitrary keystoke events.

A listenable keystoke event can be one of the non-alphanumeric keys listed below or
the combination of one or more modifier keys (`Ctrl`, `Alt` and `Shift`) with alphanumeric and non-alphanumeric keys.

Event | Represented Keystroke
--- | ---
`upArrow` | <kbd>↑</kbd>
`backspace` | <kdb>⌫</kbd>
`ctrlA`| <kbd>⌘</kbd>+<kbd>A</kbd> or <kbd>Ctrl</kbd>+<kbd>A</kbd>
`ctrlAltA` | <kbd>⌘</kbd>+<kbd>⌥</kbd>+<kbd>A</kbd> or <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>A</kbd>

Below is the list or recognized keys:

Name | ASCII Code | Name | ASCII Code | Name | ASCII Code
--- | --- | --- | --- | --- | ---
`backspace`        |  8 | `numpad1`          | 97 | `f7`              | 118 
`tab`              |  9 | `numpad2`          | 98 | `f8`              | 119 
`enter`            | 13 | `numpad3`          | 99 | `f9`              | 120 
`pause`            | 19 | `numpad4`         | 100 | `f10`             | 121 
`capsLock`         | 20 | `numpad5`         | 101 | `f11`             | 122 
`escape`           | 27 | `numpad6`         | 102 | `f12`             | 123 
`pageUp`           | 33 | `numpad7`         | 103 | `numLock`         | 144 
`pageDown`         | 34 | `numpad8`         | 104 | `scrollLock`      | 145 
`end`              | 35 | `numpad9`         | 105 | `semiColon`       | 186 
`home`             | 36 | `multiply`        | 106 | `equalSign`       | 187 
`leftArrow`        | 37 | `add`             | 107 | `comma`           | 188 
`upArrow`          | 38 | `subtract`        | 109 | `dash`            | 189 
`rightArrow`       | 39 | `decimalPoint`    | 110 | `period`          | 190 
`downArrow`        | 40 | `divide`          | 111 | `forwardSlash`    | 191 
`insert`           | 45 | `f1`              | 112 | `backtick`        | 192 
`delete`           | 46 | `f2`              | 113 | `openBracket`     | 219 
`leftWindow`       | 91 | `f3`              | 114 | `backSlash`       | 220 
`rightWindowKey`   | 92 | `f4`              | 115 | `closeBracket`    | 221 
`select`           | 93 | `f5`              | 116 | `singleQuote`     | 222 
`numpad0`          | 96 | `f6`              | 117 |