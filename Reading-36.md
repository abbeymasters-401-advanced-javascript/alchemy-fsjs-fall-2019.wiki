## What is Redux?
Redux allows you to keep state in a separate container to be used throughout your app. 
The only way that we can change the state is to emit an action, an object describing what happened.

Redux also accounts for a due process to change/update the state of your application.
Redux lets you change the state of your application by allowing you to use an action, which is an object consisting of a type and a payload. 

An action looks like this: 

`{`

   `type: 'SET_TO_ZERO',`

   `payload: 0`

`}`

Whenever we need to change the state of our application, we will need to dispatch an action. To use our actions, we use a reducer that will dispatch the action. The reducer will return your new state.  
