## Handlebars Notes
0. Adding it to your project
* Download handlebars
* Host from a CDN
* Add script tag (local): <script src="handlebars-v2.0.0.js"></script>
* CDN: <script src="https://cdnjs.cloudflare.com/ajax/libs/handlebars.js/2.0.0/handlebars.js"></script>
1. Templates
* Include in script tag as a special type The type attribute is important, otherwise, the browser will attempt to parse them as JavaScript.
* Can contain HTML and text, mixed with Handlebars expressions. 

2. Expressions
* Expressions: Wrapped in double or triple curly braces, these tell Handlebars to include the value of variables or to execute helper functions. 
* DOUBLE wrapped will print an expression, TRIPLE {{{}}} will print raw HTML. Example from the article: 
Using {{}} brackets will result in escaped HTML: <button> Hello </button>

Using {{{}}} will leave the context as it is: Hello
* 
3
4
5
