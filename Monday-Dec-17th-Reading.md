Eloquent Node: Chapter 20
* if you run node w/o specifying a file, it will allow  you to type js into the terminal
* don't need .js in require paths
* if searching a directory, node will look for index.js first
* npm = online repository of JS modules
* when you run NPM install w/o naming a package, it will install the dependencies listed in package.json
* scmantic versioning = encodes info about which versions are compatible
  * three numbers separted by a .
  * ^ means that any version compatible with the given number may be installed
* npm publish = publish a package with the name and version listed in the json file to the registry

## the file system module
* fs module - very common - file system
* UTF-8 = text encoded to binary data
* writeFile - will assume it should write out string using UTF-8

## the HTTP module
* runs http servers and makes http requests
** creating an http server:
const {createServer} = require("http");
let server = createServer((request, response) => {
response.writeHead(200, {"Content-Type": "text/html"});
response.write(`
<h1>Hello!</h1>
<p>You asked for <code>${request.url}</code></p>`);
response.end();
});
server.listen(8000);
console.log("Listening! (port 8000)");

* request is incoming data
* response is outgoing data
* call methods on the response objects
  * response.write() - what you want to send to page
  * response.end() - end of response

## streams
* writable streams = object with a write method that can be passed a stream or buffer
* readable stream
  * have data and end events
  * data is fired when data comes in
  * end is called when stream is at its end
* createReadStream() - function in fs that allows a file to be readable stream

## a file server
* an http server that allows remote access to the file system
  * allows web apps to store and share data
  * gives a group of people shared access to a bunch of files
* http methods
  * GET, PUT, DELETE (read, write and delete)
//////////////////////
# About Node.js
* async event driven JS runtime
* process never blocks
* uses an event loop?????
  * node enters the event loop after excuting the input script
  * node exits the loop when there are no more callbacks
///////////////////////
# JaveScript - Just another introduction to ES6

## Arrow functions and let keywords
* let is a block scope variable
* var is global/local to functions

## classes and inheritance
????? - need more clairfication on this

## Default parameters
* can set a default value if none is provided
function sayMsg(msg='This is a default message.') 

## Destructured Assignmnet
?????????????

## Generators
* subtypes of Iterators that use function* and yield together
  * allow custom iterators

## Iterators for...of
for (let v of arr) {
  sum += v;
}
* loops through an arr giving a keyword value to each term of the array

## Maps
* like objects - store key/value pairs
* stored in two element arrays: [key, value]
* advantage: maps can use ANY value as key - not just strings
* to manipulate its content:
map.has(key)  // boolean
map.set(key, value)
map.get(key) // value
map.delete(key)
* to iterate over it using for..of
for (let value of x) {
  console.log(value);
}

## Promises

## Rest Parameters
* takes a list of parameters and converts them to an array
function format(str, ...args) 

## Sets
* example: let x = new Set([1, 2, 3, 4, 4, 4, 5]);

set.size       returns its size
set.entries()  returns entries in insertion order [v]
set.keys()     returns just values in insertion order [v]
set.values()   returns just values in insertion order [v]

* In order to manipulate its content

set.has(value)  // boolean
set.add(value)
set.delete(value)

## Spread Operator
* takes an array to convert to a list of parameters

let nums = [5, 4];
add(...nums)

## Template literals
* use backticks and ${} to inset code

///////////////////////
# A Gentle Introduction to JavaScript Test Driven Development

## reasons to use TDD
1) it forces you to think about your code
2) it makes debugging easier
3) it makes coding more fun

* BDD - behavior driven development
* use equal when comparing numbers, strings, or booleans
* use eql when comparing arrays or objects

////////////////////////////
# Building a JavaScript and Node.js Project
* the default buld script for projects using nodejs: npm test

//////////////////////////
# TDD in JS
* better for bottom line because it decreases the cost of maintenance
* genericize as you go so that things get simpler over time
* cheaper to do TDD after about a month
1) reproducible builds
2) test-driven development
3) refactoring and evolutionary design
4) KISS principle


