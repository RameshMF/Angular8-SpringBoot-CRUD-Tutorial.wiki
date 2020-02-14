The replaceAll() method replaces selected elements with new HTML elements.
# Description
Replace each target element with the set of matched elements.

# Syntax
```javascript
.replaceAll( target ) 
```
target
Type: Selector or jQuery or Array or Element 
A selector string, jQuery object, DOM element, or array of elements indicating which element(s) to replace.

# Examples
## Example 1
Replace all the paragraphs with bold words.
```html
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>replaceAll demo</title>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <p>Hello</p>
    <p>cruel</p>
    <p>World</p>

    <script>
        $("<b>Paragraph. </b>").replaceAll("p");
    </script>

</body>

</html>
```
## Example 2
Replace all <p> elements with <h2> elements:
```html
<!DOCTYPE html>
<html>

<head>
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.4.1/jquery.min.js"></script>
    <script>
        $(document).ready(function() {
            $("button").click(function() {
                $("<h2>Hello world!</h2>").replaceAll("p");
            });
        });
    </script>
</head>

<body>

    <button>Replace all p elements with h2 elements</button><br>

    <p>This is a paragraph.</p>
    <p>This is another paragraph.</p>
    <p>This is another paragraph.</p>

</body>

</html>
```
# References
https://api.jquery.com/replaceAll/