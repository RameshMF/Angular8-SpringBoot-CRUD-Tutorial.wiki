The has() method returns all elements that have one or more elements inside of them, that matches the specified selector. 
# Description
Reduce the set of matched elements to those that have a descendant that matches the selector or DOM element.

# Syntax
```javascript
.has( selector )
```
selector
Type: String 
A string containing a selector expression to match elements against.


```javascript
.has( contained )
```
contained
Type: Element 
A DOM element to match elements against.

# Examples
## Example 1
Check if an element is inside another.
```html
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>has demo</title>
    <style>
        .full {
            border: 1px solid red;
        }
    </style>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <ul>
        <li>Does the UL contain an LI?</li>
    </ul>

    <script>
        $("ul").append("<li>" +
            ($("ul").has("li").length ? "Yes" : "No") +
            "</li>");
        $("ul").has("li").addClass("full");
    </script>

</body>

</html>
```
## Example 2
Return all <p> elements that have a <span> element inside of them:
```html
<!DOCTYPE html>
<html>

<head>
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.4.1/jquery.min.js"></script>
    <script>
        $(document).ready(function() {
            $("p").has("span").css("background-color", "yellow");
        });
    </script>
</head>

<body>

    <h1>Welcome to My Homepage</h1>

    <p>My <span>name</span> is Donald.</p>
    <p>I live in <span>Duckburg</span>.</p>
    <p>My best friend is Mickey.</p>

</body>

</html>
```
# References
https://api.jquery.com/has/