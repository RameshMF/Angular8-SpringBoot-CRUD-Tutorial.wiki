# Description
Get the immediately preceding sibling of each element in the set of matched elements. If a selector is provided, it retrieves the previous sibling only if it matches that selector.

# Syntax
```javascript
.prev( [selector ] )
```
selector
Type: Selector 
A string containing a selector expression to match elements against.

# Examples
## Example 1
Find the very previous sibling of each div.
```html
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>prev demo</title>
    <style>
        div {
            width: 40px;
            height: 40px;
            margin: 10px;
            float: left;
            border: 2px blue solid;
            padding: 2px;
        }

        span {
            font-size: 14px;
        }

        p {
            clear: left;
            margin: 10px;
        }
    </style>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <div></div>
    <div></div>
    <div><span>has child</span></div>
    <div></div>
    <div></div>
    <div></div>
    <div id="start"></div>
    <div></div>
    <p><button>Go to Prev</button></p>

    <script>
        var $curr = $("#start");
        $curr.css("background", "#f99");
        $("button").click(function() {
            $curr = $curr.prev();
            $("div").css("background", "");
            $curr.css("background", "#f99");
        });
    </script>

</body>

</html>
```
## Example 2
For each paragraph, find the very previous sibling that has a class "selected".
```html
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>prev demo</title>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <div><span>Hello</span></div>
    <p class="selected">Hello Again</p>
    <p>And Again</p>

    <script>
        $("p").prev(".selected").css("background", "yellow");
    </script>

</body>

</html>
```
# References
https://api.jquery.com/prev/