
## Read: 01 - SMACSS and Responsive Web Design
### Responsive Web Design

Responsive web design is the practice of building a website suitable to work on every device and every screen size, no matter how large or small, mobile or desktop.

Responsive web design is broken down into three main components, including flexible layouts, media queries, and flexible media.

#### Flexible Layouts

Flexible layouts is the practice of building the layout of a website with a flexible grid, capable of dynamically resizing to any width.

An easy formula to help identify the proportions of a flexible layout using relative values is `target ÷ context = result`

Example:  
```CSS
section,
aside {
  margin: 1.858736059%; /*  10px ÷ 538px = .018587361 */
}
section {
  float: left;
  width: 63.197026%;    /* 340px ÷ 538px = .63197026 */   
}
aside {
  float: right;
  width: 29.3680297%;  /* 158px ÷ 538px = .293680297 */
}
```

#### Media Queries

Media queries were built as an extension to media types commonly found when targeting and including styles. Media queries provide the ability to specify different styles for individual browser and device circumstances, the width of the viewport or device orientation for example.

##### Initializing Media Queries

```HTML
<!-- Separate CSS File -->
<link href="styles.css" rel="stylesheet" media="all and (max-width: 1024px)">
```

```CSS
/* @media Rule */
@media all and (max-width: 1024px) {...}

/* @import Rule */
@import url(styles.css) all and (max-width: 1024px) {...}
```

Only one of these is needed. Generally using the `@media` rule inside of an existing style sheet is best to avoid any additional HTTP requests.

##### Logical Operators in Media Queries

The example below selects all media types between 800 and 1024 pixels wide.
```CSS
@media all and (min-width: 800px) and (max-width: 1024px) {...}
```

In the example below the expression applies to any device that does not have a color screen.
```CSS
@media not screen and (color) {...}
```

#### Mobile First

The mobile first approach includes using styles targeted at smaller viewports as the default styles for a website, then use media queries to add styles as the viewport grows.

```CSS
/* Default media */
body {
  background: #ddd;
}
/* Media for larger devices */
@media screen and (min-width: 800px) {
  body {
    background-image: url("bg.png") 50% 50% no-repeat;
  }
}
```

##### Viewport Height and Width

```HTML
<meta name="viewport" content="width=device-width">
```
For the best results, and the best looking website, it is recommend that you use the device defaults by applying the device-height and device-width values.

##### Viewport Scale

To control how a website is scaled on a mobile device, and how users can continue to scale a website, use the minimum-scale, maximum-scale, initial-scale, and user-scalable properties.

```HTML
<meta name="viewport" content="initial-scale=1">
<meta name="viewport" content="minimum-scale=0">
<meta name="viewport" content="user-scalable=yes">
```
All viewport meta tags can be combined into one meta tag if desired, with content values separated by commas.

#### Flexible Media

The final, equally important aspect to responsive web design involves flexible media. As viewports begin to change size media doesn’t always follow suit. Images, videos, and other media types need to be scalable, changing their size as the size of the viewport changes.

One quick way to make media scalable is by using the max-width property with a value of 100%. Doing so ensures that as the viewport gets smaller any media will scale down according to its containers width.

```CSS
img, video, canvas {
  max-width: 100%;
}
```
