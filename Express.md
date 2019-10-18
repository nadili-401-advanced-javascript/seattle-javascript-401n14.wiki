## Read
* [using express middleware](https://expressjs.com/en/guide/using-middleware.html)
* [express middleware](https://www.tutorialspoint.com/expressjs/expressjs_middleware.htm)

Express is a routing and middleware web framework that has minimal functionality of its own: An Express application is essentially a series of middleware function calls.

Middleware functions are functions that have access to the request object (req), the response object (res), and the next middleware function in the application’s request-response cycle. The next middleware function is commonly denoted by a variable named next.

Middleware functions can perform the following tasks:

* Execute any code.
* Make changes to the request and the response objects.
* End the request-response cycle.
* Call the next middleware function in the stack.

An Express application can use the following types of middleware:

* Application-level middleware
* Router-level middleware
* Error-handling middleware
* Built-in middleware
* Third-party middleware

Here is a simple example of a middleware function in action −

`var express = require('express');`
`var app = express();`

`//Simple request time logger`
`app.use(function(req, res, next){`
   `console.log("A new request received at " + Date.now());`
   
   `//This function call is very important. It tells that more processing is`
   `//required for the current request and is in the next middleware`
   `function/route handler.`
   `next();`
`});`

`app.listen(3000);`

The above middleware is called for every request on the server. So after every request, we will get the following message in the console −

`A new request received at 1467267512545`


## Watch
* [express middleware explained](https://www.youtube.com/watch?v=9HOem0amlyg)

## Skim
* [using express routing](https://expressjs.com/en/guide/routing.html);
* [supertest](https://github.com/visionmedia/supertest)

## Bookmark
* [express middleware list](https://expressjs.com/en/resources/middleware.html)
* [http status codes](https://www.restapitutorial.com/httpstatuscodes.html)