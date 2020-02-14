The ajaxError() method specifies a function to be run when an AJAX request fails.


# Description
 Register a handler to be called when Ajax requests complete with an error. This is an Ajax Event.
```javascript
$(selector).ajaxError( handler )
```
handler - The function to be invoked.

# Example
```html
<!DOCTYPE html>
<html>

<head>
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.4.1/jquery.min.js"></script>
    <script>
        $(document).ready(function() {
            $(document).ajaxError(function() {
                alert("An error occured!");
            });
            $("button").click(function() {
                $("div").load("https://www.w3schools.com/jquery/wrongfile.txt");
            });
        });
    </script>
</head>

<body>

    <div>
        <h2>Let AJAX change this text</h2>
    </div>

    <button>Change Content</button>

</body>

</html>
```
# References
https://api.jquery.com/ajaxError/