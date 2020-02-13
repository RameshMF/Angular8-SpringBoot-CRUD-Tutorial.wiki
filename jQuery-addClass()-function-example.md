jQuery addClass() function is used to add one or more classes to the selected elements

# Description
Adds the specified class(es) to each element in the set of matched elements.
# Syntax
```javascript
.addClass( className )
```
className
Type: String
One or more space-separated classes to be added to the class attribute of each matched element.
```javascript
.addClass( function )
```
function - A function returning one or more space-separated class names to be added to the existing class name(s). Receives the index position of the element in the set and the existing class name(s) as arguments. Within the function, this refers to the current element in the set.

# Examples
## Example 1
Add the class "selected" to the matched elements.
```html
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>addClass demo</title>
    <style>
        p {
            margin: 8px;
            font-size: 16px;
        }

        .selected {
            color: blue;
        }

        .highlight {
            background: yellow;
        }
    </style>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <p>Hello</p>
    <p>and</p>
    <p>Goodbye</p>

    <script>
        $("p").last().addClass("selected");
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
            $("button").click(function() {
                $("h1, h2, p").addClass("blue");
                $("div").addClass("important");
            });
        });
    </script>
    <style>
        .important {
            font-weight: bold;
            font-size: xx-large;
        }

        .blue {
            color: blue;
        }
    </style>
</head>

<body>

    <h1>Heading 1</h1>
    <h2>Heading 2</h2>

    <p>This is a paragraph.</p>
    <p>This is another paragraph.</p>

    <div>This is some important text!</div><br>

    <button>Add classes to elements</button>

</body>

</html>
```
# References
https://api.jquery.com/addClass/