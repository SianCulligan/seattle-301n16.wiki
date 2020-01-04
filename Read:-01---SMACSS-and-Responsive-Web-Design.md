# SMACSS

## Responsive Overview (RWD - Responsive Web Design)
- Responsive web design is the practice of building a website suitable to work on every device and every screen size, no matter how large or small, mobile or desktop. 
- Responsive web design is focused around providing an intuitive and gratifying experience for everyone. Desktop computer and cell phone users alike all benefit from responsive websites.

**Responsive** - The most popular technique, websites that react quickly and positively to any change. Websites that continually and fluidly change based on different factors, such as viewport width. 

**Adaptive **- to be easily modified for a new purpose or situation, such as change. Websites built to a group of preset factors
 
**Mobile** - a separate website commonly on a new domain solely for mobile users. Mobile websites can be extremely light but they do come with the dependencies of a new code base and browser sniffing, all of which can become an obstacle for both developers and users.

**Flexible layouts** - practice of building the layout of a website with a flexible grid, capable of dynamically resizing to any width built using relative length units, most commonly percentages or em units. These do not advocate the use of fixed measurement units, such as pixels or inches.

`target ÷ context = result`

ex.
How many pixels are you ‘targeting’ / Total container width = % 
- For even more control, use the min-width, max-width, min-height, and max-height properties.

**Media queries** - built as an extension to media types commonly found when targeting and including styles. These give you the ability to specify different styles for individual browser and device circumstances, the width of the viewport or device orientation for example. 

EX @media rule: 
@media all and (max-width: 1024px) {...}

EX @import rule 
@import url(styles.css) all and (max-width: 1024px) {...}

*If the media type is not specified, the media query will default the media type to screen.

There are three different logical operators available for use within media queries, including and, not, and only.

- **And**: allows an extra condition to be added
    - Ex. @media all and (min-width: 800px) and (max-width: 1024px)
- **Not**: negates the query, specifying any query but the one identified
    - Ex. @media not screen and (color)
- **Only**: selects only specified parameters
    - Ex. @media only screen and (orientation: portrait)

- Media query features; Height & width (+min & max), orientation, aspect ratio, pixel ratio, resolution, color, color-index, grid, scan, and monochrome

`_@media WHAT IT APPLIES TO and (MEDIA QUERY FEATURE)_`
- Should be applied after default rules

- Mobile-first: a user on a mobile device, commonly using a smaller viewport, shouldn’t have to load the styles for a desktop computer only to have them overwritten with mobile styles later. 


**Flexible media**
- Images, videos, and other media types need to be scalable, changing their size as the size of the viewport changes.

- To get **embedded media** to be fully responsive, the embedded element needs to be absolutely positioned within a parent element. The parent element needs to have a width of 100% so that it may scale based on the width of the viewport. The parent element also needs to have a height of 0 to trigger the hasLayout mechanism within Internet Explorer.

Responsive Design formula also works here, ex: If a video has an aspect ratio of 16:9, 9 divided by 16 equals .5625, thus requiring a bottom padding of 56.25%. Padding on the bottom and not the top is specifically used to prevent Internet Explorer 5.5 from breaking, and treating the parent element as an absolutely positioned element.






## All about floats:
- "Float" will directly affect the height of its parent element if there is nothing else in the element. Ex. if there is an element below with text. the image may overlap unless that element is "cleared "

** Think of 'Clear' like you need to _clear_ the previous element to start the next one. **

Clear has four valid values: 
* **Both** is most commonly used, which clears floats coming from either direction. 
* **Left** and **Right** can be used to clear the float from one direction respectively. Clearing only the left or right float, while less commonly seen in the wild, definitely has its uses.
* **None** is the default, which is typically unnecessary unless removing a clear value from a cascade. 

- **Inherit** would be the fifth but is not supported in Internet Explorer. 

* Another option, if clear doesn't work, is to create an empty div (Empty Div Method) ex: <div style="clear: both;"></div>

* Overflow Method: If this property is set to auto or hidden on the parent element, the parent will expand to contain the floats, effectively clearing it for succeeding elements. 

* Easy Clearing Method:  Uses pseudo selector (:after) to clear floats. Rather than setting the overflow on the parent, you apply an additional class to it. 

CSS Styling needs to progress from broadest to most specific:
* BASE: General styling (ex. body, main)
* LAYOUT: General positioning (ex. header, footer, nav,  aside, classes, & ids)
* MODULES: Smaller components (ex. list items, individual images, specific paragraphs, classes, & descendants)
* STATE: Dependant styling (ex. hover, focus, blur, pseudo-classes, and pseudo-elements)
* THEME: Small changes (ex. Holiday theme)