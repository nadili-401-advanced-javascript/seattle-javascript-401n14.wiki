## Read
* [react basics recap](https://medium.freecodecamp.org/these-are-the-concepts-you-should-know-in-react-js-after-you-learn-the-basics-ee1d2f4b8030)
* [props.children](https://codeburst.io/a-quick-intro-to-reacts-props-children-cb3d2fce4891)
* [browser router tutorial](https://blog.pshrmn.com/entry/simple-react-router-v4-tutorial/)

### Life cycle:
A component can only be in one stage at a time. It starts with mounting and moves onto updating. It stays updating perpetually until it gets removed from the virtual DOM. Then it goes into the unmounting phase and gets removed from the DOM.

#### Mounting
Since class-based components are classes, hence the name, the first method that runs is the constructor method. Typically, the constructor is where you would initialize component state.

#### Updating
This phase is triggered every time state or props change. Like in mounting, getDerivedStateFromProps is called (but no constructor this time!).

#### Unmounting
Our component lived a good life, but all good things must come to an end. The unmounting phase is that last stage of the component lifecycle. When you remove a component from the DOM, React runs componentWillUnmount right before it gets removed. You should use this method to clean up any open connections such as WebSockets or intervals.

## React Router

When starting a new project, you need to determine which type of router to use. For browser based projects, there are <BrowserRouter> and <HashRouter> components. The <BrowserRouter> should be used when you have a server that will handle dynamic requests (knows how to respond to any possible URI), while the <HashRouter> should be used for static websites (where the server can only respond to requests for files that it knows about).

The <Route> component is the main building block of React Router. Anywhere that you want to only render content based on the location’s pathname, you should use a <Route> element.

A <Route> expects a path prop, which is a string that describes the pathname that the route matches — for example, <Route path='/roster'/> should match a pathname that begins with /roster. When the current location’s pathname is matched by the path, the route will render a React element. When the path does not match, the route will not render anything.

When it comes to matching routes, React Router only cares about the pathname of a location. That means that given the URL:

`http://www.example.com/my-projects/one?extra=false`
the only part that React Router attempts to match is `/my-projects/one`

<Route>s can be created anywhere inside of the router, but often it makes sense to render them in the same place. You can use the <Switch> component to group <Route>s. The <Switch> will iterate over its children elements (the routes) and only render the first one that matches the current pathname.

Finally, our application needs a way to navigate between pages. If we were to create links using anchor elements, clicking on them would cause the whole page to reload. React Router provides a <Link> component to prevent that from happening. When clicking a <Link>, the URL will be updated and the rendered content will change without reloading the page.

* Locations are objects with properties to describe the different parts of a URL:

 `// a basic location object`
   `{ pathname: '/', search: '', hash: '', key: 'abc123' state: {} }`

* You can render a pathless <Route>, which will match every location. This can be useful for accessing methods and variables that are stored in the context.

* If you use the children prop, the route will render even when its path does not match the current location.

* There is work being done to add support for relative <Route>s and <Link>s. Relative <Link>s are more complicated than they might initially seem to be because they should be resolved using their parent match object, not the current URL.

* This is essentially a function component. Internally, the big difference between the components passed to component and render is that component will use React.createElement to create the element, while render will call the component as a function. If you were to define an inline function and pass it to the component prop, it would be much slower than using the render prop.

` <Route path='/one' component={One}/>`
  `// React.createElement(props.component)`
  `<Route path='/two' render={() => <Two />}/>`
  `// props.render()`

* The <Route> and <Switch> components can both take a location prop. This allows them to be matched using a location that is different than the actual location (the current URL).

* They are also passed a staticContext prop, but that is only useful when doing server side rendering.


## Skim
* [composition vs inheritance](https://reactjs.org/docs/composition-vs-inheritance.html)

## Bookmark
* [browser router api docs](https://reacttraining.com/react-router/web/api)
