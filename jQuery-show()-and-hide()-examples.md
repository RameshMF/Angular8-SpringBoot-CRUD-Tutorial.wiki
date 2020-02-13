With jQuery, you can hide and show HTML elements with the hide() and show() methods.

* The jQuery hide() method is used to hide the selected elements.
* The jQuery show() method is used to show the selected elements.

# Example 1
```html
<!DOCTYPE html>
<html>

<head>
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.4.1/jquery.min.js"></script>
    <script>
        $(document).ready(function() {
            $("#hide").click(function() {
                $("p").hide();
            });
            $("#show").click(function() {
                $("p").show();
            });
        });
    </script>
</head>

<body>

    <p> jQuery hide() method is used to hide the selected elements.</p>
    <p>jQuery show() method is used to show the selected elements.</p>
    <button id="hide">Hide</button>
    <button id="show">Show</button>

</body>

</html>
```
# Example 2
Show the first div, followed by each next adjacent sibling div in order, with a 200ms animation. Each animation starts when the previous sibling div's animation ends.
```html
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>show demo</title>
    <style>
        div {
            background: #def3ca;
            margin: 3px;
            width: 80px;
            display: none;
            float: left;
            text-align: center;
        }
    </style>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <button id="showr">Show</button>
    <button id="hidr">Hide</button>
    <div>Hello 3,</div>
    <div>how</div>
    <div>are</div>
    <div>you?</div>

    <script>
        $("#showr").click(function() {
            $("div").first().show("fast", function showNext() {
                $(this).next("div").show("fast", showNext);
            });
        });

        $("#hidr").click(function() {
            $("div").hide(1000);
        });
    </script>

</body>

</html>
```