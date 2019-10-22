## Read
* [using express routing](https://expressjs.com/en/guide/routing.html);
* [express routing](https://scotch.io/tutorials/learn-to-use-the-new-router-in-expressjs-4)

Route methods
A route method is derived from one of the HTTP methods, and is attached to an instance of the express class.
 
* Express supports methods that correspond to all HTTP request methods: get, post, and so on. 
* Route paths, in combination with a request method, define the endpoints at which requests can be made.
* Route parameters are named URL segments that are used to capture the values specified at their position in the URL. The captured values are populated in the req.params object, with the name of the route parameter specified in the path as their respective keys.

* Route handlers. You can provide multiple callback functions that behave like middleware to handle a request. 
 
#### Response methods
The methods on the response object (res) in the following table can send a response to the client, and terminate the request-response cycle. If none of these methods are called from a route handler, the client request will be left hanging.

* * res.download()	Prompt a file to be downloaded.
* * res.end()	End the response process.
* * res.json()	Send a JSON response.
* * res.jsonp()	Send a JSON response with JSONP support.
* * res.redirect()	Redirect a request.
* * res.render()	Render a view template.
* * res.send()	Send a response of various types.
* * res.sendFile()	Send a file as an octet stream.
* * res.sendStatus()	Set the response status code and send its string representation as the response body.

* You can create chainable route handlers for a route path by using app.route(). 
* Use the express.Router class to create modular, mountable route handlers. A Router instance is a complete middleware and routing system; for this reason, it is often referred to as a “mini-app”. 