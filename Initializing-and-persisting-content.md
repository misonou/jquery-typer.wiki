Existing content, if any, can be directly contained in the editable container without special handling. Otherwise an empty element is fine.

However, content can also be replaced by `typer.setValue()` at a later moment.

```javascript
console.log(elmWithContent.innerHTML);
// <p>My content.</p>
var typer = new Typer(elmWithContent);

var typer = new Typer(elmWithoutContent);
typer.setValue('<p>My content.</p>');
console.log(elmWithoutContent.innerHTML);
// <p>My content.</p>
```

When persistence of user edited content is required, always persist the value returned from `typer.getValue()` instead of directly using the inner HTML markup of the element.

```javascript
console.log(element.innerHTML); 
// <p><a href="index.html" style="cursor:text;">Link</a></p>
console.log(typer.getValue());
// <p><a href="index.html">Link</a></p>
```

Below are the reasons why.

## Normalization

Typer provides standardized behaviors on editing texts and paragraphs cross major browsers
and keep resulting HTML markup clean so that post-edited CSS styling can be easily done
to adapt to difference layout and media.

### Paragraphs

Paragraphs are always represented in `<p>` element or other well-recognizing 
formatting element like `<h1>` and so on. Needs of `<br>` are also catered.

No `<div>` elements as paragraphs and no dangling `<br>` elements!
(You don't know why browsers would do these silly things).

An extra line break at the end of the paragraph are safely maintained
across browsers:

```html
<p>This is the first line.<br></p>
```

Empty paragraphs are also managed from collapsing to zero height.
The following content can safely displayed as three lines:

```html
<p>This is the first line.</p>
<p></p>
<p>This is the third line.</p>
```

### Inline styles

Bolds are always `<b>` or `<strong>`.

There will be no `<span style="font-weight:bold;">` appears, and
no `<b>One</b><b> for</b> <b>each</b> <b>word</b>`.

No more crappy `<span style="font-weight:normal;">` stuff messing with your style!

Instead, inline styles are solely reserved for editing purpose.
This allows content can be fully re-styled under different layouts or media.
