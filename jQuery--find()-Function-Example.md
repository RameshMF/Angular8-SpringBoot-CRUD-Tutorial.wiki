# Description
Get the descendants of each element in the current set of matched elements, filtered by a selector, jQuery object, or element.

# Syntax
```javascript
.find( selector )
```
selector
Type: Selector 
A string containing a selector expression to match elements against.

```javascript
.find( element )
```
element
Type: Element or jQuery 
An element or a jQuery object to match elements against.

# Examples
## Example 1
Starts with all paragraphs and searches for descendant span elements, same as $( "p span" )
```html
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>find demo</title>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <p><span>Hello</span>, how are you?</p>
    <p>Me? I'm <span>good</span>.</p>

    <script>
        $("p").find("span").css("color", "red");
    </script>

</body>

</html>
```
## Example 2
A selection using a jQuery collection of all span tags. Only spans within p tags are changed to red while others are left blue.
```html
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>find demo</title>
    <style>
        span {
            color: blue;
        }
    </style>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <p><span>Hello</span>, how are you?</p>
    <p>Me? I'm <span>good</span>.</p>
    <div>Did you <span>eat</span> yet?</div>

    <script>
        var spans = $("span");
        $("p").find(spans).css("color", "red");
    </script>

</body>

</html>
```

## Example 3
Add spans around each word then add a hover and italicize words with the letter t.
```html
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>find demo</title>
    <style>
        p {
            font-size: 20px;
            width: 200px;
            color: blue;
            font-weight: bold;
            margin: 0 10px;
        }

        .hilite {
            background: yellow;
        }
    </style>
    <script src="https://code.jquery.com/jquery-3.4.1.js"></script>
</head>

<body>

    <p>
        When the day is short find that which matters to you or stop believing
    </p>

    <script>
        var newText = $("p").text().split(" ").join("</span> <span>");
        newText = "<span>" + newText + "</span>";

        $("p")
            .html(newText)
            .find("span")
            .hover(function() {
                $(this).addClass("hilite");
            }, function() {
                $(this).removeClass("hilite");
            })
            .end()
            .find(":contains('t')")
            .css({
                "font-style": "italic",
                "font-weight": "bolder"
            });
    </script>

</body>

</html>
```

# References
https://api.jquery.com/find/