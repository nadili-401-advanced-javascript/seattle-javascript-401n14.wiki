## Read

-   [Express Router.param() Middleware](https://expressjs.com/en/4x/api.html#router.param)
-   [Mongoose Middleware](https://mongoosejs.com/docs/middleware.html)

### Types of Middleware
Mongoose has 4 types of middleware: document middleware, model middleware, aggregate middleware, and query middleware. 

**Document** middleware is supported for the following document functions. In document middleware functions, this refers to the document.

**Query ** middleware is supported for the following Model and Query functions. In query middleware functions, this refers to the query.

**Aggregate ** middleware is for MyModel.aggregate(). Aggregate middleware executes when you call exec() on an aggregate object. In aggregate middleware, this refers to the aggregation object.

**Model** middleware is supported for the following model functions. In model middleware functions, this refers to the model.

Use Cases
Middleware are useful for atomizing model logic. Here are some other ideas:

* complex validation
* removing dependent documents (removing a user removes all his blogposts)
* asynchronous defaults
* asynchronous tasks that a certain action triggers


## Skim and Bookmark

-   [Mongoose Subdocs](https://mongoosejs.com/docs/subdocs.html)
-   [Mongoose Populate Virtuals](https://mongoosejs.com/docs/populate.html#populate-virtuals)
