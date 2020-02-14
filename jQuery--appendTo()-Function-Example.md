The appendTo() method inserts HTML elements at the end of the selected elements.
# Description
Insert every element in the set of matched elements to the end of the target.

# Syntax
```javascript
.appendTo( target )
```
target
Type: Selector or htmlString or Element or Array or jQuery 
A selector, element, HTML string, array of elements, or jQuery object; the matched set of elements will be inserted at the end of the element(s) specified by this parameter.
# Examples
## Example 1
Append all spans to the element with the ID "foo" (Check append() documentation for more examples)
```html
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>appendTo demo</title>
    <style>
        #foo {
            background: yellow;
        }
    </style>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <span>I have nothing more to say... </span>

    <div id="foo">FOO! </div>

    <script>
        $("span").appendTo("#foo");
    </script>

</body>

</html>
```
## Example 2
Insert a <span> element at the end of each <p> element:
```html
<!DOCTYPE html>
<html>

<head>
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.4.1/jquery.min.js"></script>
    <script>
        $(document).ready(function() {
            $("button").click(function() {
                $("<span>Hello World!</span>").appendTo("p");
            });
        });
    </script>
</head>

<body>

    <button>Insert span element at the end of each p element</button>

    <p>This is a paragraph.</p>
    <p>This is another paragraph.</p>

</body>

</html>
```
# References
https://api.jquery.com/appendTo/