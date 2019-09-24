## Middleware

Middleware are any number of functions that are invoked by the Express.js routing layer before your final request handler is made. Basically—anything that's happening between the HTTP request and response, such as checking authorization, rendering, etc. 

* Uses the next parameter to make sure we move into the next function in the middleware chain. 

**For example:** 

function log(req, res, next) {

console.log('new example!');

next();

}

function logAgain(req, res, next) {

console.log('keep it going!');

next();

}

Then you could use these functions as parameters in a HTTP method function, such as app.get(/, log(), logAgain())... 