## Read
* [async actions](https://redux.js.org/advanced/asyncactions)
* [redux thunk](https://alligator.io/redux/redux-thunk/)
* [suspense](https://blog.logrocket.com/async-rendering-in-react-with-suspense-5d0eaac886c8) (alpha/beta)

## Watch
* [dan abramov on suspense](https://www.youtube.com/watch?v=6g3g0Q_XVb4)

## Bookmark
* [thunk middleware](https://github.com/reduxjs/redux-thunk)

## Redux Thunk
Redux Thunk is a middleware that lets you call action creators that return a function instead of an action object. That function receives the store’s dispatch method, which is then used to dispatch regular synchronous actions inside the body of the function once the asynchronous operations have completed.

If you’re curious, a thunk is a concept in programming where a function is used to delay the evaluation/calculation of an operation.

The most common use-case for Redux Thunk is for communicating asynchronously with an external API to retrieve or save data. Redux Thunk makes it easy to dispatch actions that follow the lifecycle of a request to an external API.

For instance, given the common example of a todo app, creating a new todo item normally involves first dispatching an action to indicate that a todo item creation as started, then, if the todo item is successfully created and returned by the external server, dispatching another action with the new todo item. In the case where there’s an error and the todo fails to be saved on the server, an action with the error can be dispatched instead.

