## Understanding Data Flow with Redux:

> Redux architecture revolves around a strict unidirectional data flow.

All data in your app will follow the same lifecycle pattern, which increases data normalization and makes the logic of your app more predictable to follow. 

Steps:
1. Call store.dispatch(action)
2. Your redux store calls the reducer function
3. Combine your reducers into a single state tree
4. Your redux store saves the complete state tree returned by your root reducer

