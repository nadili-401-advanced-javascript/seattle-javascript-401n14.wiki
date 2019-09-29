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


