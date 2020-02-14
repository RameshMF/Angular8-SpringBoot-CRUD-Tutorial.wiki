The removeAttr() method removes one or more attributes from the selected elements.
# Description
Remove an attribute from each element in the set of matched elements.

# Syntax
```javascript
.removeAttr( attributeName )
```
attributeName
Type: String 
An attribute to remove; as of version 1.7, it can be a space-separated list of attributes.
# Examples
## Example 1
Clicking the button changes the title of the input next to it. Move the mouse pointer over the text input to see the effect of adding and removing the title attribute.
```html
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>removeAttr demo</title>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <button>Change title</button>
    <input type="text" title="hello there">
    <div id="log"></div>

    <script>
        (function() {
            var inputTitle = $("input").attr("title");
            $("button").click(function() {
                var input = $(this).next();

                if (input.attr("title") === inputTitle) {
                    input.removeAttr("title")
                } else {
                    input.attr("title", inputTitle);
                }

                $("#log").html("input title is now " + input.attr("title"));
            });
        })();
    </script>

</body>

</html>
```
## Example 2
```html
<!DOCTYPE html>
<html>

<head>
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.4.1/jquery.min.js"></script>
    <script>
        $(document).ready(function() {
            $("button").click(function() {
                $("p").removeAttr("style");
            });
        });
    </script>
</head>

<body>

    <h1>This is a heading</h1>

    <p style="font-size:120%;color:red">This is a paragraph.</p>
    <p style="font-weight:bold;color:blue">This is another paragraph.</p>

    <button>Remove the style attribute from all p elements</button>

</body>

</html>
```
# References
https://api.jquery.com/removeAttr/
