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



## Skim
* [composition vs inheritance](https://reactjs.org/docs/composition-vs-inheritance.html)

## Bookmark
* [browser router api docs](https://reacttraining.com/react-router/web/api)
