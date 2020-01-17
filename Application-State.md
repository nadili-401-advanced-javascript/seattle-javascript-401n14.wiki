## Read
* [worlds easiest guide to redux](https://medium.freecodecamp.org/understanding-redux-the-worlds-easiest-guide-to-beginning-redux-c695f45546f6)
* [testing with redux and enzyme](https://medium.com/netscape/testing-a-react-redux-app-using-jest-and-enzyme-b349324803a9)
* [testing reducers](https://medium.com/@netxm/testing-redux-reducers-with-jest-6653abbfe3e1)

## Watch
* [Abramov Tutorials](https://egghead.io/courses/getting-started-with-redux)

# Redux
Redux is a predictable state container for JavaScript apps. Redux takes away some of the hassles faced with state management in large applications. It provides you with a great developer experience, and makes sure that the testability of your app isn’t sacrificed for any of those.For example, in larger apps with a lot of moving pieces, state management becomes a huge concern. Redux ticks that off quite well without performance concerns or trading off testability.

* It is a good practice to always plan your application development process before jumping into the code.
* In your state object, avoid nested entities at all cost. Keep the state object normalized.
* Storing your state fields as objects does have some advantages. Be equally aware of the issues with using objects, mainly the lack of order.
* The lodash utility library comes very handy if you choose to use objects over arrays within your state object.
* No matter how little, always take some time to design the state object of your application.
* With Redux, you don’t always have to pass down props. You can access state values directly from the store.
* Always keep a neat folder structure in your Redux apps, like having all major Redux actors in their own folders. Apart from the neat overall code structure, this makes it easier for other people to collaborate on your project as they are likely conversant with the same folder structure.
* Reducer composition is really great especially as your app grows. This increases testability and reduces the tendency for hard-to-track errors.
* For reducer composition, make use of combineReducers from the reduxlibrary.
* The object passed into the combineReducers function is designed to resemble the state of your application, with each value gotten from the associated reducers.
* Always break larger components into smaller manageable bits. It’s a lot easier to build your way up that way.


## Bookmark
* [Redux Docs](https://redux.js.org/)
* [enzyme-redux](https://www.npmjs.com/package/enzyme-redux)
* [middleware tests with a mock store](https://github.com/codefellows/seattle-javascript-401n4/blob/master/lectures/36-asynchronous-actions/demos/todo/client/src/app/middleware/__test__/reporter.test.js)
