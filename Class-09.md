## Using MiddleWare with Mongoose
_Middleware (also called pre and post hooks) are functions which are passed control during execution of asynchronous functions. Middleware is specified on the schema level and is useful for writing plugins._([source](https://mongoosejs.com/docs/middleware.html))

Mongoose has four types of middleware—document middleware, model middleware, aggregate middleware, and query middleware. They are all supported by different functions. See below!

**Document Middleware:**
* validate
* save
* remove
* init

**Query Middleware:**
* count
* deleteMany
* deleteOne
* find
* findOne
* findOneAndDelete
* findOneAndRemove
* findOneAndUpdate
* remove
* update
* updateOne
* updateMany

**Aggregate Middleware** executes when you call exec() on an aggregate object. 

**Model Middleware:**
* insertMany
