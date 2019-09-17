# What is Context?

Context, in JavaScript, refers to the object to which a function belongs. It is commonly confused with Scope. 

##### There are three methods to change context:
* Call
* Apply
* Bind

Call and Apply are essentially the same methods, but Apply only takes two arguments— the new context and an array of whatever arguments are included in the original function. Bind takes only one argument and it returns a bound function.

##### Example

const obj = {
foo: function();
}

^ In this function above, the context of foo is obj. In the line below, we're changing the context to window. 

obj.foo.call(window);