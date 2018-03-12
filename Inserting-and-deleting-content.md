It is recommended to use API provided by Typer for any manipulations 
that involves editable text content and paragraphs.

Both `insertText` and `insertHtml` works on active selection.
(See [Selection and text cursor](https://github.com/misonou/jquery-typer/wiki/Selection-and-text-cursor) for
updating active selection.)

```javascript
typer.invoke(function (tx) {
    tx.insertText('This is some text.');
    tx.insertHtml('<p>This is a paragraph</p>');
});
```

For plain text, single and double new line is converted as `<br>` and a new paragraph
respectively.

```javascript
typer.invoke(function (tx) {
   tx.insertText('A line break after this line of text.\n');
   // same as the following line
   // tx.insertHtml('<p>A line break after this line of text.<br></p>');

   tx.insertText('A new line after this line of text.\n\n');
   // same as the following line
   // tx.insertHtml('<p>A new line after this line of text.</p><p></p>');

   tx.insertText('<>');
   // same as the following line
   // tx.insertHtml('<p>&lt;&gt;</p>');
});
```

However, in cases of inserting solely a line break,
it is recommend to use the `insertLine` or `insertLineBreak` command for more flexibility.

```javascript
typer.invoke('insertLine');
typer.invoke('insertLineBreak');
```

## Inserting widget

If the whole or parts of HTML markup being inserted corresponds to a content widget,
the inserted element will be initialized as a widget automatically. 
See more at [Working with widget](https://github.com/misonou/jquery-typer/wiki/Working-with-widget).

If the given HTML markup consist of unidentified elements (i.e. neither declared as a 
content widget nor recognizable as paragraphs or formattings by Typer), 
its text content will be inserted as plain text.

## Removing content

There is no separate API for removing content as it is equivalent to insert empty content
to the current selected region.

```javascript
typer.invoke(function (tx) {
    tx.insertText('');
});
```

## Manipulating DOM directly

Although changes to DOM are tracked automatically, changes may not be immediately reflected on
editor's internal state. In this case, codes afterwards may not work properly.

To ensure the internal state to be valid, any DOM manipulation should be done using `typer.invoke()`.

```javascript
var node = typer.getNode(myElm);

typer.invoke(function (tx) {
    // do manipulation here
    $(newElement).appendTo(typer.element);
});

// the internal state is valid
// we can safely accessing the node tree 
node.childNodes.forEach(function (v) {
    // do another stuff
});
```
