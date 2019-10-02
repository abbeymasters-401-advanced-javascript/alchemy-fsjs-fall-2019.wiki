Routing refers to determining how an application responds to a client request to a particular endpoint, which is a URI (or path) and a specific HTTP request method (GET, POST, etc). ([source](https://expressjs.com/en/starter/basic-routing.html))

**What is the Express Router?**

The Express Router is an Express application that only houses the routing stuff. 

_// Call your express router_

var router = express.Router();

_// Set up your home page route_

router.get('/', function(req, res) {

    res.send('im the home page!');  

});

_// apply the routes_

app.use('/', router);

_// start the server_

app.listen(port);

**Notes on Middleware**

The order you place your middleware and routes is very important. Everything will happen in the order that they appear. This means that if you place your middleware after a route, then the route will happen before the middleware and the request will end there. Your middleware will not run at that point. ([source](https://scotch.io/tutorials/learn-to-use-the-new-router-in-expressjs-4))