## Read
* [using express routing](https://expressjs.com/en/guide/routing.html);
* [express routing](https://scotch.io/tutorials/learn-to-use-the-new-router-in-expressjs-4)

Route methods
A route method is derived from one of the HTTP methods, and is attached to an instance of the express class.

The following code is an example of routes that are defined for the GET and the POST methods to the root of the app.

`// GET method route`
`app.get('/', function (req, res) {`
  `res.send('GET request to the homepage')`
`})`

`// POST method route`
`app.post('/', function (req, res) {`
  `res.send('POST request to the homepage')`
`})`
 
* Express supports methods that correspond to all HTTP request methods: get, post, and so on. 
* Route paths, in combination with a request method, define the endpoints at which requests can be made.
* Route parameters are named URL segments that are used to capture the values specified at their position in the URL. The captured values are populated in the req.params object, with the name of the route parameter specified in the path as their respective keys.

`Route path: /users/:userId/books/:bookId`
`Request URL: http://localhost:3000/users/34/books/8989`
`req.params: { "userId": "34", "bookId": "8989" }`
To define routes with route parameters, simply specify the route parameters in the path of the route as shown below.

`app.get('/users/:userId/books/:bookId', function (req, res) {`
  `res.send(req.params)`
`})`

* Route handlers. You can provide multiple callback functions that behave like middleware to handle a request. 
 
#### Response methods
The methods on the response object (res) in the following table can send a response to the client, and terminate the request-response cycle. If none of these methods are called from a route handler, the client request will be left hanging.

* res.download()	Prompt a file to be downloaded.
* res.end()	End the response process.
* res.json()	Send a JSON response.
* res.jsonp()	Send a JSON response with JSONP support.
* res.redirect()	Redirect a request.
* res.render()	Render a view template.
* res.send()	Send a response of various types.
* res.sendFile()	Send a file as an octet stream.
* res.sendStatus()	Set the response status code and send its string representation as the response body.

* You can create chainable route handlers for a route path by using app.route(). 
* Use the express.Router class to create modular, mountable route handlers. A Router instance is a complete middleware and routing system; for this reason, it is often referred to as a “mini-app”. The following example creates a router as a module, loads a middleware function in it, defines some routes, and mounts the router module on a path in the main app.

`var express = require('express')`
`var router = express.Router()`

`// middleware that is specific to this router`
`router.use(function timeLog (req, res, next) {`
  `console.log('Time: ', Date.now())`
  `next()`
`})`
`// define the home page route`
`router.get('/', function (req, res) {`
  `res.send('Birds home page')`
`})`
`// define the about route`
`router.get('/about', function (req, res) {`
  `res.send('About birds')`
`})`

`module.exports = router`