Effects

Basic Effects:
* .show() - displays
* .hide() - hides
* .toggle() - toggles to opposite state

Fading Effects:
* .fadeIn() - fades in
* .fadeOut() - fades out
* .fadeTo() - changes opacity
* .fadeToggle() - fades to opposite state

Sliding Effects:
* .slideUp()
* .slideDown()
* .slideToggle()

Custom Effects: 
.delay()
.stop()
.animate() - Only works on CSS elements represented as a number, e.g., height, width, and font-size. But not those whose value would be a string, such as font-family or text-transform.

**JQuery Equivalents of CSS property names: **
bottom, left, right, top, backgroundPositionX, backgroundPositionY, height, width, maxHeight, marginTop, minHeight, maxWidth, minWidth, margin, outlineWidth, padding, paddingBottom, letterSpacing, wordSpacing, lineHeight, marginBottom, paddingleft, marginleft, paddingRight, marginRight, paddingTop, borderWidth,fontSize, borderBottomWidth, borderleftWidth, borderRightWidth, borderTopWidth, borderSpacing

## Using jquery
1. Find elements using CSS-style selectors ($('li.hot)
2. Do something with the elements using JQuery methods ($('li.hot) + **.addClass('complete');**

Basic selectors
* - All elements
element - All elements with that element name
#id Elements whose id attribute has the value specified
.class Elements whose class attribute has the value specified
selectorl, selector2 - Elements that match more than one selector (see also the .add() method, which is more efficient when combining selections)

HIERARCHY
ancestor descendant 
parent > child
previous + next 
previous - sibZings

BASIC FILTERS
:not (selector) 
:first
:last
:even
:odd
:eq(index)
:gt(index)
:lt(index)
: header
:animated 
:focus


4 Methods to update all elements in a jquery selection:
.html()
.text()
.replaceWith()
.remove()


Inserting new elements involves two steps:
1: Create new elements in a jQuery object
2: Use a method to insert the content into the page

Methods include: 
.before()
.after()
.prepend()
.append()

CDN = Content Delivery Network

PROTOCOL RELATIVE URL: When a page loads jQuery from a CDN, the script starts with a <script> tag that tries to load the jQuery file from the CDN & the URL for the script starts with two forward slashes (not http:).

The position of <script> elements can affect how quickly a web page seems to load. However, _**if you place the script at the end of the page before the closing </body> tag, it will not affect the rendering of the rest of the page.**_
