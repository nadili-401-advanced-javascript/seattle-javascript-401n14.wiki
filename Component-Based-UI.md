## Read
* [react hello world](https://facebook.github.io/react/docs/hello-world.html)
* [introducing JSX](https://facebook.github.io/react/docs/introducing-jsx.html)
* [rendering elements](https://facebook.github.io/react/docs/rendering-elements.html)

### Why JSX?
React embraces the fact that rendering logic is inherently coupled with other UI logic: how events are handled, how the state changes over time, and how the data is prepared for display.

Instead of artificially separating technologies by putting markup and logic in separate files, React separates concerns with loosely coupled units called “components” that contain both. We will come back to components in a further section, but if you’re not yet comfortable putting markup in JS, this talk might convince you otherwise.

React doesn’t require using JSX, but most people find it helpful as a visual aid when working with UI inside the JavaScript code. It also allows React to show more useful error and warning messages.

### JSX is an Expression Too
After compilation, JSX expressions become regular JavaScript function calls and evaluate to JavaScript objects.

React elements are immutable. Once you create an element, you can’t change its children or attributes. An element is like a single frame in a movie: it represents the UI at a certain point in time.

With our knowledge so far, the only way to update the UI is to create a new element, and pass it to ReactDOM.render().

React DOM compares the element and its children to the previous one, and only applies the DOM updates necessary to bring the DOM to the desired state.
## Skim
* [sass](https://sass-lang.com/)
## Watch
* [title](link)

## Bookmark
* [sass meister](http://www.sassmeister.com)
* [sass cheatsheet](https://devhints.io/sass)
* [react cheatsheet](https://devhints.io/react)
* [another react cheatsheet](https://reactcheatsheet.com/)
