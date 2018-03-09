# Usage

Include the JavaScript file directly from RawGit or download a copy to include in your HTML file.

```html
<script type="text/javascript" src="https://code.jquery.com/jquery-3.3.0.min.js"></script> 
<script type="text/javascript" src="https://cdn.rawgit.com/misonou/jquery-typer/master/dist/jquery.typer.min.js"></script> 
```

The shipped toolbar extension also requires the following stylesheets.

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/icon?family=Material+Icons">
<link rel="stylesheet" href="https://cdn.rawgit.com/misonou/jquery-typer/master/css/jquery.typer.material.css">
```

To initialize the elements as an editable region, just write:

```javascript
new Typer(element, { /* options */ });
```

## Requirements

We are currently writing our unit tests for more robust testing.
Meanwhile the editor has been fairly tested on latest Chrome, Edge, Firefox, Safari and IE10+.

jQuery with version >=1.9.0 should has no compatibility issues.

For more information for controlling the editor, see the following topics.

## Topics

1. **Introduction**
   - [Creating editor](Creating-editor)
   - [Widgets](Widgets)
   - [Events](Events)
   - [Initializing and persisting content](Initializing-and-persisting-content)

1. **Content editing**
   - [Selecting content](Selecting-content)
   - [Commands](Commands)
   - [Shortcuts](Shortcuts)
   - [Working with content](Working-with-content)
   - [Working with widget](Working-with-widget)
   - [Manipulate DOM directly](Manipulate-DOM-directly)
   - [History](History)

1. **Extending Typer**
   - [Writing widgets](Writing-widgets)
   - [Writing commands](Writing-commands)
   - [Editing styles](Editing-styles)
   - [Extending toolbar](Extending-toolbar)
   - [Interactive control using canvas](Interactive-control-using-canvas)

1. **UI toolset**
   - [Writing controls](Writing-controls)
   - [Control types](Control-types)
   - [Presets](Presets)
   - [Themes](Themes)

1. **[API Reference](API-Reference)**
