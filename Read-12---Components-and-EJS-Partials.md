# EJS Partials
[Medium.com](https://medium.com/@henslejoseph/ejs-partials-f6f102cb7433)  
[Scotch.io](https://scotch.io/tutorials/use-ejs-to-template-your-node-application)
### What are EJS Partials?
EJS Partials are like variables that you can use in your EJS files to reuse repeated code such as headers and footers. This way, when you want to make a change to your websites header or footer, you don't have to edit every page that it appears. You only do it once, and it's updated everywhere it's used.

#### Examples:
Your EJS partial looks like this:  
```EJS
<!-- views/partials/header.ejs -->
    <div class="header clearfix">
      <h1>Header</h1>
        <nav>
            <ul class="nav nav-pills pull-right">
                <li role="presentation"><a href="/">Home</a></li>
            </ul>
            <h3 class="text-muted">Node.js Blog</h3>
        </nav>
    </div>
```
  
And it's included in your displayed EJS file like this:  
```EJS
  <body>
    <header>
      <%- include('partials/header') %>
    </header>
    <main>
      <div>Stuff</div>
    </main>
  </body>
```  
Note the `<%- %>` notation