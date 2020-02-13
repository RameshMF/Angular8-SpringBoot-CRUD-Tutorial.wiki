jQuery callbacks.remove() function used to remove a callback or a collection of callbacks from a callback list.

# Description
Remove a callback or a collection of callbacks from a callback list.
# Syntax
```javascript
callbacks.remove( callbacks )
```
callbacks - A function, or array of functions, that is to be removed from the callback list.
# Example
Use callbacks.remove() to remove callbacks from a callback list:
```html
<!DOCTYPE html>
<html>

<head>
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.4.1/jquery.min.js"></script>
    <script>
        // A sample logging function to be added to a callbacks list
        var foo = function(value) {
            console.log("foo: " + value);
        };

        var callbacks = $.Callbacks();

        // Add the function "foo" to the list
        callbacks.add(foo);

        // Fire the items on the list
        callbacks.fire("hello");
        // Outputs: "foo: hello"

        // Remove "foo" from the callback list
        callbacks.remove(foo);

        // Fire the items on the list again
        callbacks.fire("world");

        // Nothing output as "foo" is no longer in the list
    </script>
</head>

<body>

    <p id="p1">This is a paragraph.</p>

</body>

</html>
```
# References
https://api.jquery.com/callbacks.remove/