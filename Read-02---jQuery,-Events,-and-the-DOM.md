# Read 02 - jQuery, Events, and the DOM

## What is jQuery?

jQuery is a JavaScript file that you include in your web pages. It lets you find elements using CSS-style selectors and then do something with the elements using jQuery methods

```JavaScript
$('li.hot')
```
The jQuery function has one parameter: a CSS-style selector. In this example, the selector finds all li elements with a **class** of **hot**. This function also creates a jQuery object.

```JavaScript
$('li.hot').addClass('complete');
```
You can then use methods of the **jQuery** object to update the elements that it contains. The above example creates a new **class** attribute named **complete**.

```JavaScript
$(':header').addClass('headline');
$('li:lt(3)').hide().fadeIn(1500);
$('li').on('click', function() {
    $(this).remove();
});
```
The first line in this example code selects all **`<h1>`-`<h6>`** and adds a value of _headline_ to their class attributes.  
The second line selects the first three `<li>` elements, hides them initially, so they can then be faded in by the following method `.fadeIn(1500)`.  
The final block of code adds an event listener to each `<li>` element to listen for a click, which will then remove that element from the page.

### Why use jQuery?
jQuery doesn't do anything you can't achieve with pure JavaScript. It is just a JavaScript file but it makes coding simpler, therefore faster, and even easier to read.

### Matched Set/jQuery Selection
When you select on or more elements, a **jQuery** object is returned. It is also known as a **matched set** or a **jQuery selection**.
```JavaScript
$('li')
```
This selector picks all the `<li>` elements.

### jQuery Objects Store References to Elements
When you create a selection with jQuery, it stores a reference to the corresponding nodes in the DOM tree. It does not create copies of them.

### Caching jQuery Selections in Variables
Creating a jQuery object takes time, resources, and memory. If your code needs to access the same selection more than once, it's better to use the same jQuery object again, rather than creating a new one. To do this you store a reference to the jQuery object in a variable.
```JavaScript
$listItems = $('li');
```
Note that when storing a jQuery reference in a variable, the variable is often given a name beginning with `$` to help differentiate it from the rest of the variables in your code.

### Looping
When trying to update multiple elements, one method can be used to update them all, rather than looping. This is known as _**implicit iteration**_.
```JavaScript
$('li em').addClass('seasonal');
$('li.hot').addClass('favorite');
```
If you need to get information from a series of elements, use the **each()** method.

### Chaining
You can use several jQuery methods on the same selection of elements using dot notation to separate each one in the order you want them to happen.
```JavaScript
$('li[id!='one']').hide().delay(500).fadeIn(1500);
```
This process is known as chaining, and results in code that is much more compact.

### Checking a Page is Ready to Work With
jQuery's **ready()** method checks that the page is ready for your code to work with.
```JavaScript
$(document).ready(function() {
    // Your script goes here
});

$(function() {
    // Your script goes here
});
```
When the page is ready, the function inside the parenthesis of the **ready()** method is run.  
The second block of code is a shortcut for the **ready()** event method.

### Getting Element Content
```JavaScript
$('ul').html(); // returns all html content, including element tags like <li id="one">figs</li>
// if multiple tags exist, only the content of the first will be returned

$('ul').text(); // returns just the test content of the selection
// if multiple tags exist, content of all of them will be returned
```

### Updating Elements
```JavaScript
.html()  // gives every element in the selection the same new content, including html markup
.text()  // gives every element in the selection the same text content. Any markup would be shown as text
.replaceWith()  // replaces every element in the selection with new content, and also returns replaced elements
.remove()  // removes all elements in the selection
```

### Getting and Setting CSS Properties
```JavaScript
let backgroundColor = $('li').css('background-color'); // stores background color of first `<li>` as RGB value  

$('li').css('background-color', 'blue'); // sets background color of all `<li>` elements to blue.  

$('li').css('padding', '+=20'); // When in pixels, you can increment (or decrement) values using += or -=  
```

```JavaScript
// You can set multiple css properties in one .css() method using brackets and semi colons instead of commas
$('li').css({
    'background-color': 'blue',
    'font-family': 'Courier'
});
```