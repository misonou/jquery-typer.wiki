Selection and position of text cursor can be updated through script just like native interface.

## Active selection and text cursor

Active selection, where is reflected on UI as well as region of content manipulation is bound to,
can be retrieved by `typer.getSelection()`.

Information about where selection or cursor is positioned are exposed in the properties.

```javascript
var selection = typer.getSelection();
```

| Property of `TyperCaret` | Property of `TyperSelection` | Description
| --- | --- | ---
| node | startNode, endNode | Gets a `TyperNode` object of the paragraph or widget
| element | startElement, endElement | Gets the element
| textNode | startTextNode, endTextNode | Gets the text node 
| offset | startOffset, endOffset | `true` in front of an element<br>`false`behind an element<br>No. of characters
| wholeTextOffset | - | No. of characters counted from the start of current paragraph
| - | focusNode | The editable region
| - | direction | The base cursor is before (`-1`), after (`1`) or at the same position (`0`) of that of the extend cursor
| - | isCaret | The selection represent a text cursor at a single position

### Relations of selection, base and extend cursor

The two text cursor, base and extend cursor is accessible by `selection.baseCaret` and `selection.extendCaret`.
These two cursor defines the selected region. If two cursors are at the same position,
the selection represent a single text cursor and does not surround any content.

The concept of base/extend, in contrast to start/end, generally differentiate on how user extended the
single text cursor into a selected region, in other words, it suggests if user selected content
before or after the original (base) text cursor position.

| direction | isCaret | start caret | end caret 
| --- | --- | --- | ---
| `0` | `true` | base | extend
| `1` | `false` | base | extend
| `-1` | `false` | extend | base

## Finding selected contents

```javascript
selection.getParagraphElements();
selection.getSelectedElements();
selection.getSelectedTextNodes();
```

## Updating selection or text cursor

The simplest case would be calling `selection.select()`.
It accepts several types of arguments.

```javascript
selection.select(domRange);
selection.select(startRange, endRange);
selection.select(domNode);
selection.select(domNode, bCollapseStart);
selection.select(startNode, startOffset, endNode, endOffset);
```

In addition both `TyperSelection` and `TyperCaret` implements the position updating methods.
If it is called on `TyperSelection`, the selection will move to and collapse at the given position.

Otherwise, it will move the text cursor to the specified position.
If the text cursor is the base or extend cursor of a selection, the selection will also be updated.

Method | Description
--- | ---
moveTo(node, offset) |
moveToText(node, offset) |
moveToLineEnd(dir) |
moveByLine(N) |
moveByCharacter(N) |
moveByWord(N) |

## Non-active selection and text cursor

In some cases another part of contents is to be extracted or verified but 
you do not want to change the working selection back-and-forth, or 
you want to save the selection or cursor position for future use,
you can create a non-working selection or text cursor by:

```javascript
typer.createSelection();
typer.createCaret();
```

Or you can clone any existing selection or text cursor:

```javascript
typer.getSelection().clone();
typer.getSelection.baseCaret.clone();
```

Then you can simply work on the returned selection or text cursor
without changing the active selection.

```javascript
clonedSelection.select(anotherElm);
typer.getSelection().startElement; // unchanged
```