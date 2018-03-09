Behavior of the editor can be customized by passing options while creating the editor.
Options are passed as an object by either signature:

```javascript
new Typer(element, options)
new Typer({ element: element, /* other options */ })
```

## Basic options

| Option | Default value | Description |
| - | - | - |
| element | - | Element to be initialized as the editable region, **required** when calling `new Typer(options)` signature. |
| inline | `false` | Whether the region is itself a single paragraph <br> no block content will be accepted. |
| disallowedElement | - | CSS selector controlling which types of elements can appear in the editor. [See below](#Disallowed-elements). |
| defaultOptions | `true` | Every option on `Typer.defaultOptions` will be effective unless overriden. |
| commands | `{}` | Defining commands only for this editor instance. See more on [Commands](Commands). |
| widgets | `{}` | Defining widgets only for this editor instance. See more on [Writing widgets](Writing-widgets). |

## Events

Event listeners can be attached through the options object.

```javascript
new Typer(element, {
    init: function (e) {
        /* init script */
    },
    contentChange: function (e) {
        /* saving value */
    }
});
```

## Shortcuts

Keyboard shortcuts can also be defined per instance through the options object.
See more on [Shortcuts](Shortcuts).

```javascript
new Typer(element, {
    ctrlS: function (e) {
        /* saving value */
    }
});
```

## Enabling or disabling widgets

Widgets can be enabled or disabled through the options object.

Any truthy values associated with widgets' name as the property key will enable that widget and the value will be passed to the widget as the options.

```javascript
new Typer(element, {
    // enabling the list widget
    list: true,

    // enabling the toolbar widget with options
    // key-value pairs here will override default options of the widget
    toolbar: {
        theme: 'material'
    }
});
```

Putting a falsy value will disable the extension.

```javascript
new Typer(element, {
    // disabling the list widget
    list: false
});
```

Several widgets are pre-shipped in the distribution of Typer.

| Name | Description
| --- | ---
| formatting | Provides commands to handle paragraph formatting
| inlineStyle | Provides commands to handle general text formatting like bold, italic
| lineBreak | Enables forced line break by `<br>` element
| shortcut | Handles mapping of keyboard shortcuts to widget's commands
| visualizer | Overrides browsers' native text cursor and selection highlight
| media | Handles images and videos
| list | Handles list
| table | Handles table


## Default options

To allow setup by extensions and reduce redundant declaration, default options can be set
via `Typer.defaultOptions`.

The default options in the shipped distribution of Typer might looks like:

```javascript
{
    widgets: {},
    shortcut: true,
    visualizer: true,
    formatting: true,
    list: true,
    inlineStyle: true,
    lineBreak: true,
    media: true,
    link: true
}
```

## Disallowed elements

Although the default value of `disallowedElement` options is empty,
only the following tags are allowed by default:

`<h1>`,`<h2>`,`<h3>`,`<h4>`,`<h5>`,`<h6>`,`<p>`,`<q>`,`<blockquote>`,`<pre>`,`<code>`,`<li>`,`<caption>`,`<figcaption>`,`<summary>`,`<dt>`,`<th>`,`<br>`,`<b>`,`<em>`,`<i>`,`<u>`,`<strike>`,`<small>`,`<strong>`,`<sub>`,`<sup>`,`<ins>`,`<del>`,`<mark>`,`<span>`


> **Note**: Any valid CSS selectors including `*`, can be used. However, to avoid inconsistent behavior, it is advised to use simple selectors with no combinatory selectors and avoid positional matching.<br><br>For example, the following value will disallow `<video>` elements depending on the position of `.container`. It may causes unindented behavior when changing the order of `.container`.<br><br>`{ disallowedElement: '.container:nth-child(2n + 1) video' }`



