* asynchronous model allows multiple things to happen at the same time.
# Callbacks
* a function that runs when an action is complete
ex: setTimeout(() => console.log("Tick"), 500);
  * waits 1/2 a second and then console.log tick
* storage bulbs store pieces of JSON data under names
* must nest callback functions to get them to happen in a particular order
* defineRequestType function defines a new type of request
* done = 4th argument given to the handler. Callback function that calls when it is done with request
  * can't use return because then we would exit the function before the async opperation was performed

# Promises
* Promise = an async action that may complete at some point and produce a value

*** to create a promise: Promise.resolve(value)**
**ex: let fifteen = Promise.resolve(15);**
**fifteen.then(value => console.log(`Got ${value}`));**
**// → Got 15**

* .then() = registers a callback function to be called when a promise resolves and produces a value
* you can add multiple .then() to a single promise
* .then() returns another promise which = value that the handler function returns
* to create a promise => use the Promise constructor
  * expects a function as an argument
    * that function gets passed a function to run once the first function is resolved

**ex: **
**function storage(nest, name) {**
**return new Promise(resolve => {**
**nest.readStorage(name, result => resolve(result));**
**});**
**}**
**storage(bigOak, "enemies")**
**.then(value => console.log("Got", value));**

# Failure
* In callbacks -> error first callbacks. First param is error and second is data
* In Promises -> reject()
  * .then() is only called if promise was resolved (success)
  * if a promise fails, this automaticlly causes the promise produced by its .then() call to be rejected

* Promise.reject => creates a new immediately rejected promise

* .catch() is called when a promise is rejected
  * just like .then(), it returns a new Promise which resolves to the original promise's value or the result of the .catch() handler

* .then() also accepts a reject handler as a second argument

* to build an async loop, we use a recursive function
  * try() => makes a single attempt to send a request and sets a timeout so that if no response in that time, starts on the next attempt or rejects the promise

# Promise.all()
* returns a promise that waits for all of the promises in an array to resolve and then produces an array of responses to those promises

////////////YDKJS - Async & Performance////////////
