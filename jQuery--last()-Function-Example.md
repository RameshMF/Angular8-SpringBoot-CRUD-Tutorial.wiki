The last() method returns the last element of the selected elements.
# Description
Reduce the set of matched elements to the final one in the set.

# Syntax
```javascript
.last() 
``` 
This method does not accept any arguments.

# Examples
## Example 1
Highlight the last span in a paragraph.
```html
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>last demo</title>
    <style>
        .highlight {
            background-color: yellow;
        }
    </style>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <p><span>Look:</span> <span>This is some text in a paragraph.</span> <span>This is a note about it.</span></p>

    <script>
        $("p span").last().addClass("highlight");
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
            $("div p").last().css("background-color", "yellow");
        });
    </script>
</head>

<body>

    <h1>Welcome to My Homepage</h1>

    <div style="border:1px solid black">
        <p>This is a paragraph in a div.</p>
        <p>This is a paragraph in a div.</p>
    </div><br>

    <div style="border:1px solid black">
        <p>This is a paragraph in another div.</p>
        <p>This is a paragraph in another div.</p>
    </div>

    <p>This is also a paragraph.</p>

</body>

</html>
```

# References
https://api.jquery.com/last/