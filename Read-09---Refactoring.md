# Functional Programming
## What is it?
>Functional programming is a programming paradigm — a style of building the structure and elements of computer programs — that treats computation as the evaluation of mathematical functions and avoids changing-state and mutable data — **Wikipedia**

## Pure Functions
### How do we know if it's pure?
>Here is a very strict definition of purity:
> * It returns the same result if given the same arguments (it is also referred as deterministic)
> * It does not cause any observable side effects

The following example is impure:

``` JavaScript
let PI = 3.14;

const calculateArea = (radius) => radius * radius * PI;

calculateArea(10); // returns 314.0
```
#### Why?
Because it uses a global variable in the function, the output could be different for the same argument, given the global variable is changed.

#### Fix
``` JavaScript
let PI = 3.14;

const calculateArea = (radius, pi) => radius * radius * pi;

calculateArea(10, PI); // returns 314.0
```
This now takes in the paremeter `pi` so that we are no longer accessing a gloabl variable inside the function