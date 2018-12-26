# Event Driven Applications - https://medium.com/technoetics/node-js-event-emitter-explained-d4f7fd141a1a
* Node.js core API is async in which objects called emitters peridodically emit events that cause listener objects to be called
* all objects that emit events are members of EventEmitter class
 * eventEmitter.on() - allows one or more functions to be attached to named events emitted by the object
* when the Eventemitter object emits an event, all the functions attached to it are called synchronously in the order in which they are registered
* To switch to async mode => setImmediate() or process.nextTick()
* to invoke the listener only once -> eventEmitter.once()

# Event-Driven Programming in Node.js - https://alligator.io/nodejs/event-driven-programming/
* Event driven programming makes use of the following:
1) an event handler - a callback function - that is called when an event is triggered
2) a main loop listens for event triggers and calls the associated event handler for that event
## EventEmitter
* EventEmitter is a native class in node.js
const EventEmitter = require('events').EventEmitter;
const myEventEmitter = new EventEmitter;
* example: alert when a new user joins a chat room:
-------------
function userJoined(username){
  // Assuming we already have a function to alert all users.
  alertAllUsers('User ' + username + ' has joined the chat.');
}

// Run the userJoined function when a 'userJoined' event is triggered.
chatRoomEvents.on('userJoined', userJoined);
----------
* emit() - a method used to trigger an event
function login(username){
  chatRoomEvents.emit('userJoined', username);}

## removing listeners
* removeListener() or removeAllListeners()
* removeListener refrences a function so make sure you name all your eventListeners so that you can easily refrence them later

## object oriented programming + event-driven programming
* event driven programming: rather than an object needing ot reach inside another object to trigger a function, our objects can just emit events and whichever objects are listening to those events will process it in the way they have been told to
  * the source of the object behavior is contained inside itself rather than needing to be accessed by external objects



