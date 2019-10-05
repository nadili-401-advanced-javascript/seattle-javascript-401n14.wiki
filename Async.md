# Readings: Async

## Read
* [fs module docs](https://nodejs.org/dist/latest-v6.x/docs/api/fs.html)
> File I/O is provided by simple wrappers around standard POSIX functions. To use this module do require('fs'). All the methods have asynchronous and synchronous forms. In busy processes, the programmer is strongly encouraged to use the asynchronous versions of these calls. The synchronous versions will block the entire process until they complete — halting all connections. 

* [understanding error first callbacks](http://fredkschott.com/post/2014/03/understanding-error-first-callbacks-in-node-js/)
> The first argument of the callback is reserved for an error object. If an error occurred, it will be returned by the first err argument.
The second argument of the callback is reserved for any successful response data. If no error occurred, err will be set to null and any successful data will be returned in the second argument.
Really… that’s it. Easy, right? Obviously there are some important best practices as well, but before we dig into those lets put together a real-life example with the basic method fs.readFile():

`fs.readFile('/foo.txt', function(err, data) {`
  `// TODO: Error Handling Still Needed!`
  `console.log(data);`
`});`

fs.readFile() takes in a file path to read from, and calls your callback once it has finished. If all goes well, the file contents are returned in the data argument. But if somethings goes wrong (the file doesn’t exist, permission is denied, etc) the first err argument will be populated with an error object containing information about the problem.

* [eloquent javascript - Async (Chapter 11)](https://eloquentjavascript.net/Eloquent_JavaScript.pdf)

* [ydkjs - Async](https://github.com/getify/You-Dont-Know-JS/blob/master/async%20%26%20performance/ch1.md)
* [ydkjs - Callbacks](https://github.com/getify/You-Dont-Know-JS/blob/master/async%20%26%20performance/ch2.md)
* [ydkjs - Promises](https://github.com/getify/You-Dont-Know-JS/blob/master/async%20%26%20performance/ch3.md)

> In a synchronous programming model, things happen one at a time. When you call a function that performs a long-running action, it returns only when the action has finished and it can return the result. This stops your program for the time the action takes.
An asynchronous model allows multiple things to happen at the same time. When you start an action, your program continues to run. When the action finishes, the program is informed and gets access to the result (for example, the data read from disk).

* [mdn - async/await](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function)
> The async function declaration defines an asynchronous function, which returns an AsyncFunction object. An asynchronous function is a function which operates asynchronously via the event loop, using an implicit Promise to return its result. But the syntax and structure of your code using async functions is much more like using standard synchronous functions.
`function resolveAfter2Seconds() {
  return new Promise(resolve => {
    setTimeout(() => {
      resolve('resolved');
    }, 2000);
  });
}

async function asyncCall() {
  console.log('calling');
  var result = await resolveAfter2Seconds();
  console.log(result);
  // expected output: 'resolved'
}

asyncCall();`

* [understanding jest mocks](https://medium.com/@rickhanlonii/understanding-jest-mocks-f0046c68e53c)
> The Mock Function
The goal for mocking is to replace something we don’t control with something we do, so it’s important that what we replace it with has all the features we need.
The Mock Function provides features to:
* Capture calls
* Set return values
* Change the implementation
The simplest way to create a Mock Function instance is with jest.fn().

## Watch
* [what the heck is the event loop anyway](https://www.youtube.com/watch?v=8aGhZQkoFbQ)

## Bookmark
* [Mock Functions](https://jestjs.io/docs/en/mock-functions)
* [Manual Mocking](https://jestjs.io/docs/en/manual-mocks)