## Hooks

Hooks are a new(ish) feature of React that allows you to use state without creating a class component. 
> Hooks are functions that let you “hook into” React state and lifecycle features from function components.

React provides you some built-in hooks, such as useState(), but you can also create your own hooks to re-use stateful behavior between different components. 

There are Two Rules for Using Hooks:
* Only call Hooks at the top level— you can't use in loops, nested, etc. 
* You can only use Hooks in React components, not regular JavaScript functions

The Effect Hook:
**useEffect**, adds the ability to perform side effects from a function component. It serves the same purpose as componentDidMount, componentDidUpdate, and componentWillUnmount in React classes, but unified into a single API.


