jQuery callbacks.fired() function is used to determine if the callbacks have already been called at least once.
# Description
Determine if the callbacks have already been called at least once.
# Syntax
```javascript
callbacks.fired()
```
This method does not accept any arguments.
# Example
Use callbacks.fired() to determine if the callbacks in a list have been called at least once:
```html
<!DOCTYPE html>
<html>

<head>
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.4.1/jquery.min.js"></script>
    <script>
        // A sample logging function to be added to a callbacks list
        var foo = function(value) {
            console.log("foo:" + value);
        };

        var callbacks = $.Callbacks();

        // Add the function "foo" to the list
        callbacks.add(foo);

        // Fire the items on the list
        callbacks.fire("hello"); // Outputs: "foo: hello"
        callbacks.fire("world"); // Outputs: "foo: world"

        // Test to establish if the callbacks have been called
        console.log(callbacks.fired());
    </script>
</head>

<body>

    <p id="p1">This is a paragraph.</p>

</body>

</html>
```
# References
https://api.jquery.com/callbacks.fired/