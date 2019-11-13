## Getting to know Actions and Reducers

> Actions are payloads of information that send data from your application to your store. They are the only source of information for the store. You send them to the store using store.dispatch().

Actions are plain JavaScript objects (POJOS) that must have a type property explaining what kind of action is being performed. They are generally string constants like 'ADD_ONE'.

**Action creators** are merely functions that return actions. 

> Reducers specify how the application's state changes in response to actions sent to the store.

Things you should never do inside a reducer:
* Mutate its arguments;
* Perform side effects like API calls and routing transitions;
* Call non-pure functions, e.g. Date.now() or Math.random().