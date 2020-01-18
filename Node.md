* Node.js® is a JavaScript runtime built on Chrome’s V8 JavaScript engine. Node.js uses an event-driven, non-blocking I/O model that makes it lightweight and efficient.
* Node programs are **not** executed in the browser, executed in the terminal
* You can check that Node is installed on your system by opening a terminal and typing node -v.
* NPM is node's package manager
* npm init -y: Creates and auto-populate a package.json file in the same folder.
* Node.js is single-threaded & event-driven, which means that everything that happens in Node is in reaction to an event. For example, when a new request comes in the server will start processing it. If it then encounters a blocking I/O operation, instead of waiting for this to complete, it will register a callback before continuing to process the next event. 
* Request and Response: Contains the request from the user and the response
* JavaScript is ubiquitous: most of us are familiar with, or have used JavaScript at some point. This means that transitioning to Node development is potentially easier than to other server-side languages