# Using React Routers

There are three primary components of the React Router: 
* routers `(BrowserRouter or HashRouter)`
* route matchers `(<Route> or <Switch>)`
* navigation `(<Link>, <Navlink>, or <Redirect>)`

All of these have to be imported from react-router-dom. 

To start, you need a React Router component, such as a BrowserRouter or a HashRouter. 
— A BrowserRouter uses normal URL paths
— A HashRouter stores the current location in the hash portion of the URL: http://example.com/#/your/page

To use your Router, you have to make sure it is rendered at the root of your element hierarchy. Normally you can do this in your App component.

Switch and Route are Route Matchers. When you use Switch, it searches through its children <Route> elements to find one whose path matches the URL. When it finds the correct one, it renders that specific <Route> and ignores all the others. If there's not a matching <Route> null will be rendered.

### To Keep In Mind:
"A <Route path> matches the beginning of the URL, not the whole thing. So a <Route path="/"> will always match the URL. Because of this, we typically put this <Route> last in our <Switch>." ([source](https://reacttraining.com/react-router/web/guides/primary-components))

### On Navigation:
* To create links in your application, we use a <Link> component. When <Link> is rendered, an anchor tag <a> is rendered in the HTML document.
* <Navlink> is a specific type of <Link> component. It can style itself to "active" when its to prop matches the location.

`<NavLink to="/react" activeClassName="hurray">
  React
</NavLink>`

* If you ever should want to force navigation, you can render <Redirect>. When you use this it will navigate using its to prop.
