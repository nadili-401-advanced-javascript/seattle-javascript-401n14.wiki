# Readings: Node Ecosystem

Below is a collection of resources of varying types and lengths which describe the topics for the upcoming lecture.  As you go through the readings each day, you'll find that certain sources work better for your reading and learning style. Focus on those, but also branch out and consume the material in different forms.

**For your assignment, go through these resources, and create a wiki entry in your fork of the class repo that summarizes the principle topic as though you were presenting the material to a 301 level student.**

Wiki Entry Ideas:
* Blog Article (2-3 paragraphs with code sample)
* Dictionary / Flash Cards
* Notes in outline form

## Read
* [node module wrapper](https://nodejs.org/docs/latest/api/modules.html#modules_the_module_wrapper)
* [a gentle intro to tdd in js](http://jrsinclair.com/articles/2016/gentle-introduction-to-javascript-tdd-intro/)
* [getting started with nodeJS on travisCI](https://docs.travis-ci.com/user/languages/javascript-with-nodejs)

## Skim
* [about v8](https://developers.google.com/v8/)
* [just another guide to ES6](https://medium.com/sons-of-javascript/javascript-an-introduction-to-es6-1819d0d89a0f#.wb7rj1gin)
* [node and es6 docs](https://nodejs.org/en/docs/es6/)
* [about package.json](https://docs.npmjs.com/files/package.json)
* [npm scripts as build tools](https://www.keithcirkel.co.uk/how-to-use-npm-as-a-build-tool/)
* [npm scripts docs](https://docs.npmjs.com/misc/scripts)

## Watch
* [TDD in JS](http://www.letscodejavascript.com/)
* [what is npm](https://docs.npmjs.com/getting-started/what-is-npm)

## Bookmark
* [ES6 Features](http://es6-features.org/#ClassInheritance)
* [npm docs](https://docs.npmjs.com)


# NODE MODULE
The module wrapper#
Before a module's code is executed, Node.js will wrap it with a function wrapper that looks like the following:

> `(function(exports, require, module, __filename, __dirname) {`
> `// Module code actually lives in here`
> `});`

By doing this, Node.js achieves a few things:

* It keeps top-level variables (defined with var, const or let) scoped to the module rather than the global object.
* It helps to provide some global-looking variables that are actually specific to the module

# TDD
TDD is an approach to writing software where you write tests before you write application code. The basic steps are:

* Red: Write a test and make sure it fails.
* Green: Write the simplest, easiest possible code to make the test pass.
* Refactor: Optimise and/or simplify the application code, making sure that all the tests still pass.

# TravisCI
[CI configuration guide](https://docs.travis-ci.com/user/languages/javascript-with-nodejs)


