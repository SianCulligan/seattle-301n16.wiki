## EJS _ Embedded JavaScript Templates: 
EJS is a simple templating language that lets you generate HTML markup with plain JavaScript.

**Getting Started**
- DB Config - easy way(not for later) 
Terminal
- NPM Init -y > NPM Install --save express body-parser cors ejs

Server .js: 
Require express, bodyParser, Cors, path (in Node, no need to install) 
let app = exrpess();
Configure server
* app.use(cors());
* app.use(badyParser());
Connect server to views page
set port 'listener'

Create new dir, views
- insert text


**Evaluate an injected variable**
- assumes pt. 1 has already been set (basic server connect
Takes in 3 parameters (response. render) view, object of local variables, a callback function
- Object, takes key/value pairs
* response,render('index',{
        foo: 'bar'});
**Starting tags**
* <%=: Escaped output
* <%-: Unescaped output
* <%#: Comments
* <%: Scriptlet
* <%_: Scriptlet, removes all preceeding whitespace
**Ending tags**
* %>: Regular ending tag
* -%>: Removes trailing newline
* _%>: Removes all trailing whitespace

Making the Foo variable in ejs view

Can use in a string, image src tag, or href tag


**Iterate/Loop over an array of values**
* Loops through a simple array of objects
In this case, uses a ul, with a "for of" loop
(ejs symbols) for(var person of perople) { (ejs symbols)
<li>person.name</li> <--will not work
<li> <%=person.name%></li>
Even a LI inside of an UL needs to be evaluated 


**If/Else Statements**
in EJS file (complete with previous code)
- Keep "for of" loop
(ejs symbols) for(var person of perople) { (ejs symbols)
<%= if person.name === 'dave') { %>
<li> Def <%= person.name %>.</li>
<%= } else { %>
<li> def not <%= person.name %></li>


**Layouts**
Not native to EJS, but super helpful
- create new EJS file (about.ejs) 
npm install --save express-ejs-layouts

add expressLayouts to server( var expressLayouts = require('express-ejs-layouts')

in ejs - create a basic HTML structure
reponse.render ('about'), creates a new path

change to <%= 