# Description
Add the previous set of elements on the stack to the current set, optionally filtered by a selector.

# Syntax
```javascript
.addBack( [selector ] )
```
selector
Type: Selector 
A string containing a selector expression to match the current set of elements against.

# Examples
## Example 1
The .addBack() method causes the previous set of DOM elements in the traversal stack to be added to the current set. In the first example, the top stack contains the set resulting from .find("p"). In the second example, .addBack() adds the previous set of elements on the stack — in this case $("div.after-addback") — to the current set, selecting both the div and its enclosed paragraphs.
```html
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>addBack demo</title>
    <style>
        p,
        div {
            margin: 5px;
            padding: 5px;
        }

        .border {
            border: 2px solid red;
        }

        .background {
            background: yellow;
        }

        .left,
        .right {
            width: 45%;
            float: left;
        }

        .right {
            margin-left: 3%;
        }
    </style>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <div class="left">
        <p><strong>Before <code>addBack()</code></strong></p>
        <div class="before-addback">
            <p>First Paragraph</p>
            <p>Second Paragraph</p>
        </div>
    </div>
    <div class="right">
        <p><strong>After <code>addBack()</code></strong></p>
        <div class="after-addback">
            <p>First Paragraph</p>
            <p>Second Paragraph</p>
        </div>
    </div>

    <script>
        $("div.left, div.right").find("div, div > p").addClass("border");

        // First Example
        $("div.before-addback").find("p").addClass("background");

        // Second Example
        $("div.after-addback").find("p").addBack().addClass("background");
    </script>

</body>

</html>
```
# References
https://api.jquery.com/addBack/