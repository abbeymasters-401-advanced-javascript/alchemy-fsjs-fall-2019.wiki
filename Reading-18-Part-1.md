# What is Event-Driven Programming?

Event-Driven Programming is a programming pattern in which the flow of the computer program is set by events, such as user actions, messages from outside programs, sensor outputs, and more. 

Event Driven Programming uses the two following functions:
* An Event Handler: A callback function that is called when an event is triggered
* A Loop: listens for events triggers and calls the associated handler with that event

_All objects that emit events are members of EventEmitter class. These objects expose an eventEmitter.on() function that allows one or more functions to be attached to named events emitted by the object._ ([source](https://medium.com/technoetics/node-js-event-emitter-explained-d4f7fd141a1a))

When an EventEmitter object emits an event, all of the functions attached to that specific event are called synchronously. 

