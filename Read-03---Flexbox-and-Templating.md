# Read 03 - Flexbox and Templating

### Handlebars.JS
Handlebars.js is a powerful templating engine built upon the Mustache.js template language, but adds improvements.  
It allows you to add templates to your code to be able to repeat blocks of code without having to rewrite each one.  
<br>
Home page here: http://handlebarsjs.com/  
Quick overview here: https://tutorialzine.com/2015/01/learn-handlebars-in-10-minutes

### Flexbox
Guide to Flexbox here: https://css-tricks.com/snippets/css/a-guide-to-flexbox/

Flexbox aims at providing a more efficient way to lay out, align and distribute space among items in a container, even when their size is unknown and/or dynamic (thus the word "flex").

Since flexbox is a whole module and not a single property, it involves a lot of things including its whole set of properties. Some of them are meant to be set on the container (parent element, known as "flex container") whereas the others are meant to be set on the children (said "flex items").

#### Properties for Flex Containers

```CSS
.container {

  display: flex; /* or inline-flex */ /* defines a flex container */ 
  flex-direction: row | row-reverse | column | column-reverse; /* establishes flex direction */ 
  flex-wrap: nowrap | wrap | wrap-reverse; /* determines item wrap, nowrap is default */
  justify-content: flex-start | flex-end | center | space-between | space-around | space-evenly | start | end | left | right ... + safe | unsafe; /* defines alignment along main-axis */
  align-items: stretch | flex-start | flex-end | center | baseline | first baseline | last baseline | start | end | self-start | self-end + ... safe | unsafe; /* defines how flex items are laid out along cross-axis */
  align-content: flex-start | flex-end | center | space-between | space-around | space-evenly | stretch | start | end | baseline | first baseline | last baseline + ... safe | unsafe; /* similar to justify content but for cross-axis */

}
```

#### Properties for Flex Items
```CSS
.item {

  order: <integer>; /* default is 0 (source order) */
  flex-grow: <number>; /* default 0, defines the ability for a flex item to grow if necessary */
  flex-shrink: <number>; /* default 1, defines the ability for a flex item to shrink if necessary */
  flex-basis: <length> | auto; /* default auto, defines the default size of an element before the remaining space is distributed */
  flex: none | [ <'flex-grow'> <'flex-shrink'>? || <'flex-basis'> ] /* shorthand for previous three properties */
  align-self: auto | flex-start | flex-end | center | baseline | stretch; /* allows the default alignment (or the one specified by align-items) to be overridden for individual flex items */

}
```

### Flexbox Froggy
https://flexboxfroggy.com/
A game to help learn Flexbox