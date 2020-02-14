The append() method inserts specified content at the end of the selected elements.
# Description
 Insert content, specified by the parameter, to the end of each element in the set of matched elements.

# Syntax


# Examples
## Example 1
Appends some HTML to all paragraphs.
```html
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>append demo</title>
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
        $("p").append("<strong>Hello</strong>");
    </script>

</body>

</html>
```
## Example 2
Appends an Element to all paragraphs.
```html
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>append demo</title>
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
        $("p").append(document.createTextNode("Hello"));
    </script>

</body>

</html>
```
## Example 3
Appends a jQuery object (similar to an Array of DOM Elements) to all paragraphs.
```html
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>append demo</title>
    <style>
        p {
            background: yellow;
        }
    </style>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <strong>Hello world!!!</strong>
    <p>I would like to say: </p>

    <script>
        $("p").append($("strong"));
    </script>

</body>

</html>
```
# References
https://api.jquery.com/append/