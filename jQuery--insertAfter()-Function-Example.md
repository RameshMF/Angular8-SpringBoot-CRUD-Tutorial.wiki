The insertAfter() method inserts HTML elements after the selected elements.
# Description
Insert every element in the set of matched elements after the target.

# Syntax
```javascript
.insertAfter( target )
```
target
Type: Selector or htmlString or Element or Array or jQuery 
A selector, element, array of elements, HTML string, or jQuery object; the matched set of elements will be inserted after the element(s) specified by this parameter.

# Examples
## Example 1
Insert all paragraphs after an element with id of "foo". Same as $( "#foo" ).after( "p" )
```html
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>insertAfter demo</title>
    <style>
        #foo {
            background: yellow;
        }
    </style>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <p> is what I said... </p>
    <div id="foo">FOO!</div>

    <script>
        $("p").insertAfter("#foo");
    </script>

</body>

</html>
```

## Example 2
Insert a <span> element after each <p> element:
```html
<!DOCTYPE html>
<html>

<head>
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.4.1/jquery.min.js"></script>
    <script>
        $(document).ready(function() {
            $("button").click(function() {
                $("<span>Hello world!</span>").insertAfter("p");
            });
        });
    </script>
</head>

<body>

    <button>Insert span element after each p element</button>

    <p>This is a paragraph.</p>
    <p>This is another paragraph.</p>

</body>

</html>
```
# References
https://api.jquery.com/insertAfter/