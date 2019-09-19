# The Event Loop

JavaScript generally runs one piece of code at a time—ie single threaded. Enter the event loop, which takes each of your functions to be run and takes one a time and runs it. Each of your functions in your code are added to a call-stack, which  is a last-in, first-out queue. Our event loop continuously checks the call-stack to see if there are any new functions to be run in your code. 

For instance:

**If your code looked like this—**

function hello() { console.log('hello'); };

function goodbye() { console.log('goodbye'); };

hello();

goodbye();

##### Your call-stack would look like this:

goodbye()

hello()

_"Browser or Web APIs are built into your web browser, and are able to expose data from the browser and surrounding computer environment and do useful complex things with it. They are not part of the JavaScript language itself, rather they are built on top of the core JavaScript language, providing you with extra superpowers to use in your JavaScript code."_ ([source](https://medium.com/front-end-weekly/javascript-event-loop-explained-4cd26af121d4))

Using web APIs, we are able to actually run asynchronous code in JavaScript. For functions that take longer to run, it's important to use an async function so that your event loop can run everything else while that function is finishing it's request. When your async function is done, the event loop will eventually circle back and finish the event. 