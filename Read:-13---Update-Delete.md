# What happens when a user submits a form?

## Client/server architecture
* A client (usually a web browser) sends a request to a server, using the HTTP protocol. The server answers the request using the same protocol.
* An HTML form on a web page is nothing more than a convenient user-friendly way to configure an HTTP request to send data to a server.

## On the client-side
* The <form> element defines how the data will be sent.  
* The two most important attributes are **action** and **method**.

### The action attribute
The action attribute defines where the data gets sent.
* absolute URL — "https://example.com"
* relative URL - "/somewhere_else"
* no attribute will send data to the same page: <form>

- If page is http - you can secure your form data by specifying a absolute path with an https
- If a page is https & you try to send data over an http with a relative path, all browsers display a security warning to the user each time they try to send data because the data will not be encrypted.


### The method attribute
The method attribute defines how data is sent. The most common being the **GET** method and the **POST** method

**The GET method**
The GET method is the method used by the browser to ask the server to send back a given resource: "Hey server, I want to **get** this resource
* If a form is sent using this method the data sent to the server is appended to the URL.

**The POST method**
It's the method the browser uses to talk to the server when asking for a response that takes into account the data provided in the body of the HTTP request: "Hey server, take a look at this data and send me back an appropriate result."
* If a form is sent using this method, the data is appended to the body of the HTTP request.


**Viewing HTTP requests**
Your form data will be shown as follows in the Chrome Network tab. After submitting the form:
1. Open the developer tools.
2. Select "Network"
3. Select "All"
4. Select "foo.com" in the "Name" tab
5. Select "Headers"

## On the server-side: retrieving the data
* The server receives a string that will be parsed in order to get the data as a list of key/value pairs. The way you access this list depends on the development platform you use and on any specific frameworks you may be using with it.

## A special case: sending files
* Files are binary data — or considered as such — whereas all other data is text data. Because HTTP is a text protocol, there are special requirements for handling binary data.
