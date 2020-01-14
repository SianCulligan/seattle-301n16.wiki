* Node.js is an open-source, cross-platform runtime environment, which allows you to build server-side and networking applications.

* A server is a computer or computer program that manages access to a centralized resource or service in a network.

* Heroku is a cloud platform as a service ("PaaS"). It allows you to deploy your web server. 

Code snippet to create a local server:
var http = require("http");

http.createServer(function(request, response) {
  response.writeHead(200, {"Content-Type": "text/plain"});
  response.write("It's alive!");
  response.end();
}).listen(3000);



Steps to build out a full server through Heroku: 
Step 1: Create your project directory. 
Step 2: Create a server.js file inside of it.
Step 3: Declare variables (ex: 
var http = require("http");
var fs = require("fs");
var path = require("path");
var mime = require("mime");
Step 4: Create the package.json file and fill it with proper information.
Step 5: Create a node_modules folder and place all the files inside of it. This will resolve our dependencies and can return to our code.
Step 6: We will now create send404() function. It will handle the sending of 404 error, which usually appears when the requested file doesn't exist.
Step 7: Define sendPage() function. It first writes the header and then sends the contents of the file
Step 8: Define how our server will handle responses
Step 9: Create the HTTP server
Step 10: Start your server by console logging a port number
