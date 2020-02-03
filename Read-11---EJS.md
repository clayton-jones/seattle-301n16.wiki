# EJS

EJS is a package that allows you to create templates in HTML, while also giving you the ability to inject variables and use logic.

You can also modularize your HTML (now EJS files) head, headers, and footers so that you can use them repeatedly where needed.

``` HTML
<!-- views/pages/index.ejs -->

<!DOCTYPE html>
<html lang="en">
<head>
    <% include ../partials/head %>
</head>
<body class="container">

<header>
    <% include ../partials/header %>
</header>

<main>

</main>

<footer>
    <% include ../partials/footer %>
</footer>

</body>
</html>
```
The head, header, and footer are being populated with their respective EJS files.
Now you can use repeat those sections on your website wherever needed without having to rewrite them!


[Link to EJS Tutorial](https://scotch.io/tutorials/use-ejs-to-template-your-node-application)  
[EJS Docs](https://ejs.co/)  
