The wrap() method wraps specified HTML element(s) around each selected element.
# Description
Wrap an HTML structure around each element in the set of matched elements.

# Syntax
```javascript
.wrap( wrappingElement )
```
wrappingElement
Type: Selector or htmlString or Element or jQuery 
A selector, element, HTML string, or jQuery object specifying the structure to wrap around the matched elements. When you pass a jQuery collection containing more than one element, or a selector matching more than one element, the first element will be used.

```javascript
.wrap( function )
```
function
Type: Function( Integer index ) => String or jQuery 
A callback function returning the HTML content or jQuery object to wrap around the matched elements. Receives the index position of the element in the set as an argument. Within the function, this refers to the current element in the set.

# Examples
## Example 1
Wrap a new div around all of the paragraphs.
```html
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>wrap demo</title>
    <style>
        div {
            border: 2px solid blue;
        }

        p {
            background: yellow;
            margin: 4px;
        }
    </style>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <p>Hello</p>
    <p>cruel</p>
    <p>World</p>

    <script>
        $("p").wrap("<div></div>");
    </script>

</body>

</html>
```

## Example 2
Wraps a newly created tree of objects around the spans. Notice anything in between the spans gets left out like the <strong> (red text) in this example. Even the white space between spans is left out. Click View Source to see the original html.>
```html
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>wrap demo</title>
    <style>
        div {
            border: 2px blue solid;
            margin: 2px;
            padding: 2px;
        }

        p {
            background: yellow;
            margin: 2px;
            padding: 2px;
        }

        strong {
            color: red;
        }
    </style>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <span>Span Text</span>
    <strong>What about me?</strong>
    <span>Another One</span>

    <script>
        $("span").wrap("<div><div><p><em><b></b></em></p></div></div>");
    </script>

</body>

</html>
```
## Example 3
Wrap a new div around all of the paragraphs.
```html
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>wrap demo</title>
    <style>
        div {
            border: 2px blue solid;
            margin: 2px;
            padding: 2px;
        }

        p {
            background: yellow;
            margin: 2px;
            padding: 2px;
        }

        strong {
            color: red;
        }
    </style>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <span>Span Text</span>
    <strong>What about me?</strong>
    <span>Another One</span>

    <script>
        $("span").wrap("<div><div><p><em><b></b></em></p></div></div>");
    </script>

</body>

</html>
```
## Example 4
Wrap a jQuery object double depth div around all of the paragraphs. Notice it doesn't move the object but just clones it to wrap around its target.
```html
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>wrap demo</title>
    <style>
        div {
            border: 2px solid blue;
            margin: 2px;
            padding: 2px;
        }

        .doublediv {
            border-color: red;
        }

        p {
            background: yellow;
            margin: 4px;
            font-size: 14px;
        }
    </style>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <p>Hello</p>
    <p>cruel</p>
    <p>World</p>
    <div class="doublediv">
        <div></div>
    </div>

    <script>
        $("p").wrap($(".doublediv"));
    </script>

</body>

</html>
```
# References
https://api.jquery.com/wrap/