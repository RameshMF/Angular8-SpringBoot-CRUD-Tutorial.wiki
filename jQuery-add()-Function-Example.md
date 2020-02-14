# Description
Create a new jQuery object with elements added to the set of matched elements.

# Syntax


# Examples
## Example 1
Create a new jQuery object with elements added to the set of matched elements.
```html
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>add demo</title>
    <style>
        div {
            width: 60px;
            height: 60px;
            margin: 10px;
            float: left;
        }

        p {
            clear: left;
            font-weight: bold;
            font-size: 16px;
            color: blue;
            margin: 0 10px;
            padding: 2px;
        }
    </style>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <div></div>
    <div></div>
    <div></div>
    <div></div>
    <div></div>
    <div></div>

    <p>Added this... (notice no border)</p>

    <script>
        $("div").css("border", "2px solid red")
            .add("p")
            .css("background", "yellow");
    </script>

</body>

</html>
```
## Example 2
Adds more elements, matched by the given expression, to the set of matched elements.
```html
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>add demo</title>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <p>Hello</p>
    <span>Hello Again</span>

    <script>
        $("p").add("span").css("background", "yellow");
    </script>

</body>

</html>
```
## Example 3
Adds more elements, created on the fly, to the set of matched elements.
```html
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>add demo</title>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <p>Hello</p>

    <script>
        $("p").clone().add("<span>Again</span>").appendTo(document.body);
    </script>

</body>

</html>
```

## Example 4
Adds one or more Elements to the set of matched elements.
```html
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>add demo</title>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <p>Hello</p>
    <span id="a">Hello Again</span>

    <script>
        $("p").add(document.getElementById("a")).css("background", "yellow");
    </script>

</body>

</html>
```

## Example 5
Demonstrates how to add (or push) elements to an existing collection
```html
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>add demo</title>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <p>Hello</p>
    <span id="a">Hello Again</span>

    <script>
        var collection = $("p");
        // Capture the new collection
        collection = collection.add(document.getElementById("a"));
        collection.css("background", "yellow");
    </script>

</body>

</html>
```
# References
https://api.jquery.com/add/