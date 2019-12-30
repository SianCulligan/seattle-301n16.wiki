# SMACSS

## Responsive Overview
- Responsive web design is the practice of building a website suitable to work on every device and every screen size, no matter how large or small, mobile or desktop. 
- Responsive web design is focused around providing an intuitive and gratifying experience for everyone. Desktop computer and cell phone users alike all benefit from responsive websites.

### Responsive - The most popular technique, websites that react quickly and positively to any change. Websites that continually and fluidly change based on different factors, such as viewport width. 

### Adaptive - to be easily modified for a new purpose or situation, such as change. Websites built to a group of preset factors
 
### Mobile - a separate website commonly on a new domain solely for mobile users. Mobile websites can be extremely light but they do come with the dependencies of a new code base and browser sniffing, all of which can become an obstacle for both developers and users.

### Flexible layouts - practice of building the layout of a website with a flexible grid, capable of dynamically resizing to any width built using relative length units, most commonly percentages or em units. These do not advocate the use of fixed measurement units, such as pixels or inches.

`target ÷ context = result`

ex.
How many pixels are you ‘targeting’ / Total container width = % 
- For even more control, use the min-width, max-width, min-height, and max-height properties.

### Media queries - built as an extension to media types commonly found when targeting and including styles. These give you the ability to specify different styles for individual browser and device circumstances, the width of the viewport or device orientation for example. 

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


Flexible media