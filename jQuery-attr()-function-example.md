# Description
Get the value of an attribute for the first element in the set of matched elements.

# Syntax
```javascript
.attr( attributeName )
```
attributeName
Type: String 
The name of the attribute to get.

# Examples
## Example 1
```html
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>attr demo</title>
    <style>
        p {
            margin: 20px 0 0;
        }

        b {
            color: blue;
        }
    </style>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <input id="check1" type="checkbox" checked="checked">
    <label for="check1">Check me</label>
    <p></p>

    <script>
        $("input")
            .change(function() {
                var $input = $(this);
                $("p").html(".attr( 'checked' ): <b>" + $input.attr("checked") + "</b><br>" +
                    ".prop( 'checked' ): <b>" + $input.prop("checked") + "</b><br>" +
                    ".is( ':checked' ): <b>" + $input.is(":checked") + "</b>");
            })
            .change();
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
                $("#w3s").attr("href", "https://www.w3schools.com/jquery/");
            });
        });
    </script>
</head>

<body>

    <p><a href="https://www.w3schools.com" id="w3s">W3Schools.com</a></p>

    <button>Change href Value</button>

    <p>Mouse over the link (or click on it) to see that the value of the href attribute has changed.</p>

</body>

</html>
```

# References
https://api.jquery.com/attr/