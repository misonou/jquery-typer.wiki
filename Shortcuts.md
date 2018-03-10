Shortcuts are key combinations of <kbd>Ctrl</kbd>, <kbd>Alt</kbd>, with <kbd>Shift</kbd> and char keys,
or any other functional key like <kbd>Tab</kbd> or <kbd>UpArrow</kbd>.

Shortcuts can be used to invoke commands, or any custom code by setting event listener.


## Shortcuts for commands

Some commands are set with certain shortcuts, like <kbd>Ctrl</kbd>+<kbd>B</kbd> for bold.
To setup or override existing shortcuts for commands, use `Typer.ui.setShortcut`.

```javascript
// setting shortcut of commandA to Ctrl+B
Typer.ui.setShortcut('commandA', 'ctrlB');

// overriding shortcut of bold command to Alt+B
Typer.ui.setShortcut('bold', 'altB');
```

For than one commands can be associated to a shortcut.
Whether the first invocable command will be invoked.

```javascript
Typer.ui.setShortcut('commandA', 'ctrlQ');
Typer.ui.setShortcut('commandB', 'ctrlQ');

typer.hasCommand('commandA'); // false
typer.hasCommand('commandB'); // true

// commandB will be invoked
syn.type('[ctrl-q]');
```

A list of predefined shortcuts can be found [here](https://github.com/misonou/jquery-typer/wiki/Commands#Built-in-commands).

## Using event listener

Event listeners for a key combination can be attached to the editor or widgets.
Any calling of event listeners will suppress the shortcuts set for the key combination.

```javascript
new Typer({
    ctrlB: function (e) {
         // e.type === 'ctrlB'
         // bold command will not be invoked
    }
});
```

If for any key combination you may or may not take actions,
it will be more appropriate to use the `keystroke` event.

```javascript
new Typer({
    keystroke: function (e) {
        if (e.data === 'ctrlB') {
             if (shouldAvoidBold()) {
                  e.preventDefault();
             }
        }
        // you can also check if the shortcut 
        // has been taken action by others
        if (!e.isDefaultPrevented()) {
             // ...
        }
    }
});
```

## Event listener in content widgets

It is similar to event listeners set in editor scope.
However, any shortcut event listener fired will stop propagation to the containing widgets.

```javascript
new Typer({
    widgets: {
        foo: {
            ctrlB: function (e) {
                // e.type === 'ctrlB'
                // this event listener will be fired when text cursor is inside this widget
                // ctrlB event listener will not be fired in containing widgets
            }
        }
    }
});
```

To introduce action even when text cursor is outside the widget, use `Typer.ui.addHook`.
It is similar to attaching `keystroke` event in a editor widget. 

```javascript
Typer.ui.addHook('space', function (e) {
     // e.data === 'space'
});
```

## Overall firing sequence

For any key combinations (e.g. <kbd>Tab</kbd>):

1. `tab` **event**:
   1. If widget in which text cursor is positioned has `tab` event listener, call the listener.
   1. Otherwise, search up to the nearest parent widget which has as `tab` event listener and call.
   1. Otherwise, for any editor or editor widget which has as `tab` event listener, the first one is called.
1. `keystroke` **event**:
   It will be called for all relevant content widgets and editor, editor widgets.<br>
   If `tab` event listener has been called or `e.preventDefault()` has been called in 
   any previous `keystroke` event listener, `e.isDefaultPrevented()` returns `false`.
1. If no `tab` event listener nor `e.preventDefault()` has been called,
   1. the first available command with such shortcut set will be invoked.
   1. Otherwise, any hooks will be invoked.


## Name of keystroke

A listenable keystoke event can be one of the non-alphanumeric keys listed below or
the combination of one or more modifier keys (`Ctrl`, `Alt` and `Shift`) with alphanumeric and non-alphanumeric keys.

Event | Represented Keystroke
--- | ---
`upArrow` | <kbd>↑</kbd>
`backspace` | <kbd>⌫</kbd>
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