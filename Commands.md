All commands are defined in widgets. They are available if the widget is enabled when
using the editor.

```javascript
var t1 = new Typer({ /* ... */ formatting: true });
t1.hasCommand('formatting'); //true

var t2 = new Typer({ /* ... */ formatting: false });
t2.hasCommand('formatting'); //false
```

If a command is defined by a static widget, it is available anywhere in the editable area.
Otherwise it is available only if the current selection is entirely inside the widget.

## Keyboard shortcut ##

Commands may also be invoked through keyboard shortcut it such keystroke is defined to invoke that command.

## Built-in commands ##

Commands | Keyboard Shortcut
--- | --- | ---
applyClass | -
bold | <kbd>Ctrl</kbd>+<kbd>B</kbd>
createLink | -
formatting | -
indent | -
insertLine | <kbd>Enter</kbd>
insertLineBreak | <kbd>Shift</kbd>+<kbd>Enter</kbd>
insertOrderedList | -
insertUnorderedList | -
italic | <kbd>Ctrl</kbd>+<kbd>I</kbd>
justifyCenter | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>E</kbd>
justifyFull | -
justifyLeft | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>L</kbd>
justifyRight | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd>
outdent | -
superscript | -
subscript | -
underline | <kbd>Ctrl</kbd>+<kbd>U</kbd>
unlink | -
undo | -
redo | -
