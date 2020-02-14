The insertBefore() method inserts HTML elements before the selected elements.
# Description
Insert every element in the set of matched elements before the target.

# Syntax
```javascript
.insertBefore( target )
```
target
Type: Selector or htmlString or Element or Array or jQuery 
A selector, element, array of elements, HTML string, or jQuery object; the matched set of elements will be inserted before the element(s) specified by this parameter.
# Examples
## Example 1
Insert all paragraphs before an element with id of "foo". Same as $( "#foo" ).before( "p" )
```html
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>insertBefore demo</title>
    <style>
        #foo {
            background: yellow;
        }
    </style>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <div id="foo">FOO!</div>
    <p>I would like to say: </p>

    <script>
        $("p").insertBefore("#foo");
    </script>

</body>

</html>
```

## Example 2
Insert a <span> element before each <p> element:
```html
<!DOCTYPE html>
<html>

<head>
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.4.1/jquery.min.js"></script>
    <script>
        $(document).ready(function() {
            $("button").click(function() {
                $("<span>Hello world!</span>").insertBefore("p");
            });
        });
    </script>
</head>

<body>

    <button>Insert span element before each p element</button>

    <br><br>
    <p>This is a paragraph.</p>
    <p>This is another paragraph.</p>

</body>

</html>
```
# References
https://api.jquery.com/insertBefore/