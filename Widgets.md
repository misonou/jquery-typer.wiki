Widgets are the primary way to extend the functionality of the editor.
Widgets can listen user input and content changes made and thus can do extra stuff or
override default behaviors.

There are two types of widget:
1. **Editor widget**: listens to user input and other events globally;
2. **Content widget**: represent content inside the editor that needs speical handling like images and tables, and can further distinguished as **block** and **inline** widget.

## Content widgets

Content widgets are important to define behaviors on non-textual conent (e.g. images) and 
content with rigid structure (e.g. table) since only paragraphs and texts are precisely handled by Typer's core.

### Complex structure

<table style="10">
    <tr>
        <td>Cell</td>
        <td>Cell</td>
        <td>Cell</td>
    </tr>
    <tr>
        <td>Cell</td>
        <td>Cell</td>
        <td>Cell</td>
    </tr>
<table>

### Editable regions

A content widget can also define which parts of the visual content can be edited.

### Commands

TBD