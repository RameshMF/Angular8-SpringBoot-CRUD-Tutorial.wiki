The before() method inserts specified content in front of (before) the selected elements.
# Description
Insert content, specified by the parameter, before each element in the set of matched elements.

# Syntax


# Examples
## Example 1
Inserts some HTML before all paragraphs.
```html
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>before demo</title>
    <style>
        p {
            background: yellow;
        }
    </style>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <p> is what I said...</p>

    <script>
        $("p").before("<b>Hello</b>");
    </script>

</body>

</html>
```

## Example 2
Inserts a DOM element before all paragraphs.
```html
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>before demo</title>
    <style>
        p {
            background: yellow;
        }
    </style>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <p> is what I said...</p>

    <script>
        $("p").before(document.createTextNode("Hello"));
    </script>

</body>

</html>
```
## Example 3
Inserts a jQuery object (similar to an Array of DOM Elements) before all paragraphs.
```html
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>before demo</title>
    <style>
        p {
            background: yellow;
        }
    </style>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <p> is what I said...</p><b>Hello</b>

    <script>
        $("p").before($("b"));
    </script>

</body>

</html>
```
# References
https://api.jquery.com/before/