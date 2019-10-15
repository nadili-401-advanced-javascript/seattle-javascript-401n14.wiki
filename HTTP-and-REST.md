## Read
* [http basics](https://code.tutsplus.com/tutorials/http-the-protocol-every-web-developer-must-know-part-1--net-31177)
* [why swagger api documentation](https://swagger.io/solutions/api-documentation/)

Communication between a host and a client occurs, via a request/response pair. The client initiates an HTTP request message, which is serviced through a HTTP response message in return. We will look at this fundamental message-pair in the next section.
#### Status Codes
* 1xx: Informational Messages
* 2xx: Successful
* 3xx: Redirection
* 4xx: Client Error
* 5xx: Server Error

#### headers
The status code is important and tells the client how to interpret the server response.

Via header is used in a TRACE message and updated by all intermittent proxies and gateways
* Pragma is considered a custom header and may be used to include implementation-specific headers. The most commonly used pragma-directive is Pragma: no-cache, which really is Cache-Control: no-cache under HTTP/1.1. This will be covered in Part 2 of the article.
* The Date header field is used to timestamp the request/response message
* Upgrade is used to switch protocols and allow a smooth transition to a newer protocol.
* Transfer-Encoding is generally used to break the response into smaller parts with the Transfer-Encoding: chunked value. This is a new header in HTTP/1.1 and allows for streaming of response to the client instead of one big payload.

#### ExpressJS
* Read URL fragments and request headers
* Write response headers and body

 A sampling of the request-related API is below:

* req.body: get the request body.
* req.query: get the query fragment of the URL.
* req.originalUrl
* req.host: reads the Host header field.
* req.accepts: reads the acceptable MIME-types on the client side.
* req.get OR req.header: read any header field passed as argument.

On the way out to the client, ExpressJS provides the following response API:

* res.status: set an explicit status code.
* res.set: set a specific response header.
* res.send: send HTML, JSON or an octet-stream.
* res.sendFile: transfer a file to the client.
* res.render: render an express view template.
* res.redirect: redirect to a different route. Express automatically adds the default redirection code of 302.

## Watch
* [http and rest](https://www.youtube.com/watch?v=Q-BpqyOT3a8)

## Bookmark
* [swagger documentation](https://swagger.io/docs/)
* [swagger editor](https://editor.swagger.io)
* [http reference](https://code-maze.com/the-http-reference/)
* [rest reference](https://www.restapitutorial.com/lessons/httpmethods.html)