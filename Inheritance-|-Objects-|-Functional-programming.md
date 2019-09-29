## Read
* [inheritance](https://medium.com/javascript-scene/3-different-kinds-of-prototypal-inheritance-es6-edition-32d777fa16c9)
* [ydkjs - objects](https://github.com/getify/You-Dont-Know-JS/tree/master/this%20%26%20object%20prototypes)
* [eloquent js - functional programming](https://eloquentjavascript.net/1st_edition/chapter6.html)
* [functional programming in js - fcc](https://medium.freecodecamp.org/functional-programming-in-js-with-practical-examples-part-1-87c2b0dbc276)

## Skim
* [mdn new](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/new)
* [mdn inheritance and prototype chain](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Inheritance_and_the_prototype_chain)
* [mdn this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)

## Watch
* [javascript context tutorial](https://www.youtube.com/watch?v=fjJoX9F_F5g)

## Bookmark
* [node error docs](https://nodejs.org/dist/latest-v6.x/docs/api/errors.html)
* [mdn object prototype](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/prototype)
* [mdn class](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)


# Inheritance 
[3 Different Kinds of Prototypal Inheritance: ES6+ Edition](https://medium.com/javascript-scene/3-different-kinds-of-prototypal-inheritance-es6-edition-32d777fa16c9)

JavaScript is one of the most expressive programming languages ever created. One of its best features is the ability to create and inherit from objects without classes and class inheritance.
### Delegation / Differential Inheritance
A delegate prototype is an object that serves as a base for another object. When you inherit from a delegate prototype, the new object gets a reference to the prototype.
### Concatenative Inheritance / Cloning / Mixins
Concatenative inheritance is the process of copying the properties from one object to another, without retaining a reference between the two objects. It relies on JavaScript’s dynamic object extension feature.
### Functional Inheritance
Functions created for the purpose of extending existing objects are commonly referred to as functional mixins. The primary advantage of using functions for extension is that it allows you to use the function closure to encapsulate private data. In other words, you can enforce private state.
### Composition Over Class Inheritance
Class inheritance creates is-a relationships with restrictive taxonomies, all of which are eventually wrong for new use-cases. But it turns out, we usually employ inheritance for has-a, uses-a, or can-do relationships.
### Stamps
A stamp is a composable factory function that returns object instances based on its descriptor. 
=> [https://github.com/stampit-org/stamp-specification](StampIt)

#  Objects 
[You-Dont-Know-JS](https://github.com/getify/You-Dont-Know-JS/blob/2nd-ed/this-object-prototypes/ch3.md)

Objects in JS have both a literal form (such as var a = { .. }) and a constructed form (such as var a = new Array(..)). The literal form is almost always preferred, but the constructed form offers, in some cases, more creation options.

Many people mistakenly claim "everything in JavaScript is an object", but this is incorrect. Objects are one of the 6 (or 7, depending on your perspective) primitive types. Objects have sub-types, including function, and also can be behavior-specialized, like [object Array] as the internal label representing the array object sub-type.

Objects are collections of key/value pairs. The values can be accessed as properties, via .propName or "propName" syntax. Whenever a property is accessed, the engine actually invokes the internal default Get operation (and [[Put]] for setting values), which not only looks for the property directly on the object, but which will traverse the Prototype chain (see Chapter 5).

Properties have certain characteristics that can be controlled through property descriptors, such as writable and configurable. In addition, objects can have their mutability (and that of their properties) controlled to various levels of immutability using Object.preventExtensions(..), Object.seal(..), and Object.freeze(..).

Properties don't have to contain values -- they can be "accessor properties" as well, with getters/setters. They can also be either enumerable or not, which controls if they show up in for..in loop iterations, for instance.

You can also iterate over the values in data structures (arrays, objects, etc) using the ES6 for..of syntax, which looks for either a built-in or custom @@iterator object consisting of a next() method to advance through the data values one at a time.


#  Functional programming
[ Eloquent JavaScript ch6](https://eloquentjavascript.net/1st_edition/chapter6.html)

Functions that operate on other functions are called higher-order functions. By operating on functions, they can talk about actions on a whole new level. The makeAddFunction function from chapter 3 is also a higher-order function. Instead of taking a function value as an argument, it produces a new function.

¶Higher-order functions can be used to generalise many algorithms that regular functions can not easily describe. When you have a repertoire of these functions at your disposal, it can help you think about your code in a clearer way: Instead of a messy set of variables and loops, you can decompose algorithms into a combination of a few fundamental algorithms, which are invoked by name, and do not have to be typed out again and again.


[Functional Programming In JavaScript — With Practical Examples (Part 1)](https://www.freecodecamp.org/news/functional-programming-in-js-with-practical-examples-part-1-87c2b0dbc276/)

### The FP Challenges:
If everything can be done by composing a set of functions..

* How can we handle if-else condition? (Hint: “Either” Monad)
* How can we handle Null Exceptions (Hint: “Maybe” Monad)?
* How to ensure functions are truly “reusable” and can be reused anywhere, (Hint: Pure functions, referential transparency)?
* How to ensure the data we pass to it is unchanged so that we can reuse the data elsewhere(Hint: Pure functions, immutability)?
* If a function is taking multiple values but chaining can only pass a single value, how can we still make it part of a chain (Hint: “currying” and “higher-order functions”)?
* and more..<add your question here>.

### The FP Solution:
In order to deal with all these challenges, fully Functional Programming languages like Haskell provides various tools and concepts from mathematics like “Monads”, “Functors” and so on out-of-the-box.

While JavaScript doesn’t provide many of the tools out-of-the-box, thankfully it has enough FP features that allows people to write libraries.

What Libraries Should I Use?
Libraries like lodash-fp, ramdajs, only enable you to start writing in FP style. But they don’t provide functions to use key mathematical concepts like Monads, Functors, Foldables to actually solve real-world problems.

So, in addition to them you’ll have to use one of the libraries that follow fantasy-land spec. Some such libraries are: monet.js, barely-functional, folktalejs, ramda-fantasy (based on Ramda), immutable-ext (based on ImmutableJS), Fluture and more.

#### Functors
Any class(or construction function) or a datatype that stores a value and implements “map” method is called a “Functor”.

For example: An Array is a “Functor”. Because an Array can store values and has “map” method that allows us to map a function to the values it’s storing.

#### Monads
Monads are also Functors, i.e. they have “map” method but implements more methods than just “map”. 
In JS, Monads are classes or constructor functions that store some data and implements “map”, “ap”, “of” and “chain” methods that do something with the stored data as per spec.
* “Maybe” Monad
A “Maybe” Monad is a class that implements Monad spec. But the special thing about Monad is that it takes care of “null” or “undefined” values.

* Either Monad
Either Monads are great for dealing with multiple functions when they all can potentially throw error and want to quit immediately after an error so that we can pin-point where the error occurred.
