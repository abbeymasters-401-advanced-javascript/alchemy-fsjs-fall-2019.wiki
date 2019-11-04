## Understanding State and setState

State is an object that represents the parts of an app that can change. Any component can maintain its own state, which lives in an object called this.state. React components with state render UI based on that state. When the state of components changes, so does the component UI.

**setState()** is the only legal way to update state after the initial state setup. Modifying state directly, like the snippet below will not cause the component to re-render.

When the request to setState() is triggered, React creates a new tree containing the reactive elements in the component (along with the updated state).

setState() should be treated asynchronously — in other words, do not always expect that the state has changed after calling setState().