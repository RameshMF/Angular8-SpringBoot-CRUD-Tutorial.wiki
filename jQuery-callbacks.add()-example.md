The jQuery callbacks.add( callbacks ) function is used add a callback or a collection of callbacks to a callback list.
# Description
Add a callback or a collection of callbacks to a callback list.

# Syntax
```javascript
callbacks.add( callbacks )
```
callbacks - A function, or array of functions, that are to be added to the callback list.

# Examples
Use callbacks.add() to add new callbacks to a callback list:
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

        // Add another function to the list
        var bar = function(value) {
            console.log("bar:" + value);
        };

        // Add this function to the list
        callbacks.add(bar);

        // Fire the items on the list again
        callbacks.fire("hello again");
        // Outputs:
        // "foo: hello again"
        // "bar: hello again"
    </script>
</head>

<body>

    <p id="p1">This is a paragraph.</p>

</body>

</html>
```
# References
https://api.jquery.com/callbacks.add/