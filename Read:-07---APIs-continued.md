REST: Representational State Transfer

* REST provides a definition of a “resource”, which is what those things point to.
* 
* “Web Services” or "APIs" Basic Concept: Machines could use the web just like people do - Computers can use the same protocols to send messages back and forth to each other. Using WS or APIs, we can use one machine to tell another machine about a resource that might be on yet another machine.
* "Redirect": When a client needs information, searches a machine, that then redirects the request to another machine.

Think of a URL as a NOUN - The URL points the machine to everything that the machines need to talk about. Leading into polymorphism*, different URL's (nouns) can have the same verb applied to them. Some "verbs" are almost universal like GET, PUT, and DELETE.

*Polymorphism - A core concept of an object-oriented paradigm that provides a way to perform a single action in different forms

API: Application programming interface: A set of functions and procedures allowing the creation of applications that access the features or data of an operating system, application, or other service.
________________________________________________________________

SuperAgent: SuperAgent is light-weight progressive ajax API crafted for flexibility, readability, and a low learning curve after being frustrated with many of the existing request APIs.
* .then() & .end(): invokes the appropriate method on the request object (.end() is used on IE, should typically just use .then())
* .set() takes in a field name and value to set header fields 
* .query() accepts objects, which when used with the GET method will form a query-string. You can also use the .query() method for HEAD requests. (The HEAD method is used to ask only for information about a document, not for the document itself.)
* To set the Content-Type: .set() or .type()
- .set('Content-Type', 'application/json')
- .type('application/json')

