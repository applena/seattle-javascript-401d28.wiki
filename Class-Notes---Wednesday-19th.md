# folder organiztion for code challenges
-- in folder: index.js node(dir)->nodeModule.js _tests_
-- code-challenges -> arrays(dir) -> shift(dir)
-- arrays(dir)->reverse(dir)

* install jest in the root of data structures and algorthims
* npm init in root as well
* npm test (filepath to the test you want to run) -- so it doesn't run all the tests 
* in root folder: .eslintrc.json .gitignore .travis.yml 

////////////
#Event Loop
* thing that makes JS work/special
* hoisting
  * function declarations and variables move to the top when read
* code executes in order
* call stack - the stack of code to be read - ex a stack of lunch trays - last in first out
* ASYNC
  * callbacks
  * promises
  * set timeout
  * DB queries
* ASYNC goes into a callback que - first in first out
* event loop goes through whole call stack before starting the callback que and then puts it in the call stack. Everything in the .then ends up in the call stack que
* blocking calls: must run a block of code before running next code
  * Async calls are non-blocking
* async allows us to call all the APIs at the same time
* functions are first class citizens: they can be stored in a variable and used as a parameter in another function
* throwing an error will stop the code where the error happens
  * you can console.log an error and it will continue to run - failing silently
* callbacks cannot return - they just run - no .then
  * you can never inspect what you get back from a callback

/////////////
# PROMISES
* asks function to do thing and give me the data so that I can do something with it
* .catch takes care of errors
* when you make a promise, you must declare resolve() and reject()
* .catch doesn't kill a promise chain so you can link multiple .then().catch().then()
*** whatever .then returns becomes the first parameter of the next .then *****
* Promise.all resolves all promises at the same time and then does a .then which returns an array of all the promise resolves

https://repl.it/@applena/callbacks-and-promises

///////////////
# Files
* buffers = binary data
* built into node
## util 

https://repl.it/@applena/FS-File-Systems

///////////////
# Testing Async and Promises
* when testing - do jest.mock('fs'); - this will create a mock version of fs - file must be in the _mocks_ folder
  * this way you don't actually have to test the original file system

https://repl.it/@applena/testing-promises-and-callbacks

///////////
