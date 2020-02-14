# Description
Reduce the set of matched elements to a subset specified by a range of indices.

# Syntax
```javascript
.slice( start [, end ] )
```
* start - An integer indicating the 0-based position at which the elements begin to be selected. If negative, it indicates an offset from the end of the set.
* end - An integer indicating the 0-based position at which the elements stop being selected. If negative, it indicates an offset from the end of the set. If omitted, the range continues until the end of the set.
# Examples
## Example 1
Turns divs yellow based on a random slice.
```html
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>slice demo</title>
    <style>
        div {
            width: 40px;
            height: 40px;
            margin: 10px;
            float: left;
            border: 2px solid blue;
        }

        span {
            color: red;
            font-weight: bold;
        }

        button {
            margin: 5px;
        }
    </style>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <p><button>Turn slice yellow</button>
        <span>Click the button!</span></p>
    <div></div>
    <div></div>
    <div></div>
    <div></div>
    <div></div>
    <div></div>
    <div></div>
    <div></div>
    <div></div>

    <script>
        function colorEm() {
            var $div = $("div");
            var start = Math.floor(Math.random() * $div.length);
            var end = Math.floor(Math.random() * ($div.length - start)) +
                start + 1;
            if (end === $div.length) {
                end = undefined;
            }
            $div.css("background", "");
            if (end) {
                $div.slice(start, end).css("background", "yellow");
            } else {
                $div.slice(start).css("background", "yellow");
            }
            $("span").text("$( 'div' ).slice( " + start +
                (end ? ", " + end : "") +
                ").css( 'background', 'yellow' );");
        }

        $("button").click(colorEm);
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
            $("p").slice(2).css("background-color", "yellow");
        });
    </script>
</head>

<body>

    <h1>Welcome to My Homepage</h1>

    <p>My name is Donald (index 0).</p>
    <p>Donald Duck (index 1).</p>
    <p>I live in Duckburg (index 2).</p>
    <p>My best friend is Mickey (index 3).</p>

    <div>In this example, we start the selection of p elements from the p element with index position 2. All p elements from this point will be selected. Note that the index numbers start at 0.</div>

</body>

</html>
```
# References
https://api.jquery.com/slice/