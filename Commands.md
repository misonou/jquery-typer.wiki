All commands are defined in widgets. They are available if the widget is enabled when
using the editor.

```javascript
var t1 = new Typer({ /* ... */ formatting: true });
t1.hasCommand('formatting'); //true

var t2 = new Typer({ /* ... */ formatting: false });
t2.hasCommand('formatting'); //false
```

Commands are in such a way that, semantic operation can be handled different as per needed.

```javascript
Typer.widgets.myBold = {
    commands: {
        bold: function (e) {
            // apply class instead of wrapping with <b>
        }
    }
};
```

Commands can also be enabled or disabled alongside with widgets.

```javascript
// Ctrl+B will have no effects even the shortcut is defined
new Typer({
    inlineStyle: false
});
```

## Invoking command

Commands can also be invoked by [keyboard shortcuts](https://github.com/misonou/jquery-typer/wiki/Shortcuts)  
or `typer.invoke()`.

```javascript
typer.invoke('bold');
```

## Availability

If a command is defined in editor options or in editor widgets, it is available anywhere in the editable area.
Otherwise it is available only if the text cursor or selection is inside the widget.

## Built-in commands

Commands | Keyboard Shortcut
--- | ---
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
