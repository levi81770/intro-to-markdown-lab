# How to Write an HTML Boilerplate
An HTML boilerplate is just the basic code you need to start making a webpage. Think of it as the starting point for every HTML page you'll ever make.

## 1. Basic structure

```HTML
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Your Page Title</title>
</head>
<body>
    <!-- Your content goes here -->
</body>
</html>
```

* **DOCTYPE**: Tells the browser "hey, this is an HTML5 page!" Always goes at the top.
* **html tag**: This wraps around everything. The *lang="en"* just means English.
* **head**: Stuff that's important but invisible to people visiting your page.
* **meta charset**: Makes sure emojis and special characters show up right.
* **meta viewport**: Makes your page work on phones.
* **title**: What shows up in the tab at the top of the browser.
* **body**: All the stuff people actually see goes here.

***Example***:

```HTML
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Cool Page</title>
</head>
<body>
    <h1>Hey there!</h1>
</body>
</html>

```

> Tip: In *VS Code*, just type ! and hit Tab. It creates all this for you automatically.

## 2. Adding styles and interactivity

Want to add *CSS* to make it pretty or *JavaScript* to make it do stuff? Add these lines:

***Example***:

```HTML
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Page</title>
    <link rel="stylesheet" href="styles.css"> <!-- this line inside the <head> tag  -->
</head>
<body>
    <h1>Hello!</h1>
    
    <script src="script.js"></script> <!-- this line inside the <body> tag at the very bottom-->
</body>
</html>

```
CSS link goes in the head. JavaScript goes at the bottom of the body.


For more info, check out the [MDN docs](https://developer.mozilla.org/en-US/docs/Learn/HTML/Introduction_to_HTML/Getting_started).