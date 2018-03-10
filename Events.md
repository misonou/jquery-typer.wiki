Events can be listened on editor level or widget level.
Below lists out standard events ad their behaviors on different target:

## Widget events

These events allow other parts of the page can be refreshed or updated
depending on the state of the current content and selection range.

Event | Editor Widget | Content Widget
--- | --- | ---
`init` | When editor is initialized | When widget is initialized
`destroy` | - | When widget is removed
`widgetInit` | When widget is initialized | -
`widgetDestory` | When widget is removed | -
`beforeStateChange` | Before `stateChange` event | (Same)
`stateChange` | When selection is changed | (Same)
`contentChange` | When content is changed | (Same)
`focusin` | When editor is focused | When widget is directly selected
`focusout` | When focus leaves editor | When widget is no longer directly selected

## User actions events

These events normalize user actions in many possible triggers.

In particular `textInput` events summerize all sort of DOM input events like `keypress`, `input`, `textInput`, and `compositionend` with a single callback.

Event | Editor Widget | Content Widget
--- | --- | ---
`keystroke` | Fired when the shortcut are not handled by any widgets | (Same)
`textInput` | Fired when user input some texts | (Same)
`mousewheel` | Fired when user roll the mouse wheel | (Same)
`click` | When text content is clicked | When widget is clicked
`dblclick` | When text content is double clicked | When widget is double clicked

## Content editing events

These events allow overriding default behavior on blocks, paragraphs or texts handling.

Event | Editor Widget | Content Widget
--- | --- | ---
`extract` | - | Fired when user copy or cut parts of the widgets' content
`receive` | - | Fired when user insert or paste the same kind of content

## Shortcut events

Other than standard events, all event receivers can listen arbitrary keystoke events.

A listenable keystoke event can be one of the non-alphanumeric keys listed below or
the combination of one or more modifier keys (`Ctrl`, `Alt` and `Shift`) with alphanumeric and non-alphanumeric keys.

See more in [Shortcuts](https://github.com/misonou/jquery-typer/wiki/Shortcuts).