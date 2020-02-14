The blur event occurs when an element loses focus.

The blur() method triggers the blur event, or attaches a function to run when a blur event occurs.

# Syntax
Trigger the blur event for the selected elements:
```javascript
$(selector).blur()
```
Attach a function to the blur event:
```javascript
$(selector).blur(function)
```

function - Optional. Specifies the function to run when the blur event occurs
# Example 1
To trigger the blur event on all paragraphs:
```html
<!DOCTYPE html>
<html>

<head>
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.4.1/jquery.min.js"></script>
    <script>
        $("p").blur();
    </script>
</head>

<body>
    <p>paragraph 1</p>
    <p>paragraph 2</p>
    <p>paragraph 3</p>
</body>

</html>
```
Output:
```
paragraph 1

paragraph 2

paragraph 3
```
# Example 2
Attach a function to the blur event. The blur event occurs when the "input text" field loses focus:
```html
<!DOCTYPE html>
<html>

<head>
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.4.1/jquery.min.js"></script>
    <script>
        $(document).ready(function() {
            $("input").blur(function() {
                alert("This input field has lost its focus.");
            });
        });
    </script>
</head>

<body>

    Enter your name: <input type="text">
    <p>Write something in the input field, and then click outside the field to lose focus (blur).</p>

</body>

</html>
```