
## Read
* [setState explained](https://css-tricks.com/understanding-react-setstate/)
* [functional vs class components](https://medium.com/@Zwenza/functional-vs-class-components-in-react-231e3fbd7108)
* [handling events](https://facebook.github.io/react/docs/handling-events.html)
* [forms](https://facebook.github.io/react/docs/forms.html)

## setState
* React components with state render UI based on that state. When the state of components changes, so does the component UI.
* Update to a component state should be done using setState()
* You can pass an object or a function to setState()
* Pass a function when you can to update state multiple times
* Do not depend on this.state immediately after calling setState() and make use of the updater function instead

## Functional vs Class-Components in React
The simplest way to define a component in React is to write a JavaScript function. It’s just a function which accepts props and returns a React element. But you can also use the ES6 class syntax to write components.

- With the React 16.8 Hooks update you can now use the useState hook to use state in your functional components. 
- with the React 16.8 Hooks update you can now use the useEffect hook to use lifecycle events in your functional components.

* Functional component are much easier to read and test because they are plain JavaScript functions without state or lifecycle-hooks
* You end up with less code
* They help you to use best practices. It will get easier to separate container and presentational components because you need to think more about your component’s state if you don’t have access to setState() in your component
* The React team mentioned that there may be a performance boost for functional component in future React versions

## Skim
* [state and lifecycle](https://facebook.github.io/react/docs/state-and-lifecycle.html)

## Bookmark
* [components and props](https://facebook.github.io/react/docs/components-and-props.html)
