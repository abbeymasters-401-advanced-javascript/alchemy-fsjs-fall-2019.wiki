## Redux Hooks

What's cool about Redux hooks? They allow components to use local component state, execute side effects and more. They are also an alternative to using the connect() Higher Order Component. You will still wrap your components in a Provider component, so that the store will be available throughout the whole app. 

You can use useSelector() to extract data from the Redux store state. It's equivalent to using the mapStateToProps function. We can use useSelector() multiple times within a single function component. 

useDispatch() is equivalent to mapDispatchToProps and returns a reference to the dispatch function from your Redux store. We can use it to dispatch our actions. 