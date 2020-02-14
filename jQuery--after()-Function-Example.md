The after() method inserts specified content after the selected elements.
# Description
Insert content, specified by the parameter, after each element in the set of matched elements.

# Syntax
```javascript
.after( content [, content ] )
```
content
Type: htmlString or Element or Text or Array or jQuery 
HTML string, DOM element, text node, array of elements and text nodes, or jQuery object to insert after each element in the set of matched elements.
content
Type: htmlString or Element or Text or Array or jQuery 
One or more additional DOM elements, text nodes, arrays of elements and text nodes, HTML strings, or jQuery objects to insert after each element in the set of matched elements.
```javascript
.after( function )
```
function
Type: Function( Integer index ) => htmlString or Element or Text or jQuery 
A function that returns an HTML string, DOM element(s), text node(s), or jQuery object to insert after each element in the set of matched elements. Receives the index position of the element in the set as an argument. Within the function, this refers to the current element in the set.
```javascript
.after( function-html )
```
function-html
Type: Function( Integer index, String html ) => htmlString or Element or Text or jQuery 
A function that returns an HTML string, DOM element(s), text node(s), or jQuery object to insert after each element in the set of matched elements. Receives the index position of the element in the set and the old HTML value of the element as arguments. Within the function, this refers to the current element in the set.
# Examples
## Example 1
Inserts some HTML after all paragraphs.
```<html>
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>after demo</title>
    <style>
        p {
            background: yellow;
        }
    </style>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <p>I would like to say: </p>

    <script>
        $("p").after("<b>Hello</b>");
    </script>

</body>

</html>
```
## Example 2
Inserts a DOM element after all paragraphs.
```<html>
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>after demo</title>
    <style>
        p {
            background: yellow;
        }
    </style>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <p>I would like to say: </p>

    <script>
        $("p").after(document.createTextNode("Hello"));
    </script>

</body>

</html>
```
## Example 2
Inserts a jQuery object (similar to an Array of DOM Elements) after all paragraphs.
```<html>
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>after demo</title>
    <style>
        p {
            background: yellow;
        }
    </style>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <b>Hello</b>
    <p>I would like to say: </p>

    <script>
        $("p").after($("b"));
    </script>

</body>

</html>
```
# References
https://api.jquery.com/after/