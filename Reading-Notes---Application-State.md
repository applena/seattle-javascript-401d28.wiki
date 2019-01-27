# World Easiest Guide to Redux
https://medium.freecodecamp.org/understanding-redux-the-worlds-easiest-guide-to-beginning-redux-c695f45546f6

* the redux store can be likened to the bank vault. It holds the state of your application and keeps it safe

## Redux principle #1
* Have a single source of truth: The state of your whole application is stored in an object tree within a single Redux Store
* One application state object managed by one store

## Redux principle #2
* Sate is read-only: The only way to change the state is the emit an action, an object describing what happened
* actions always have a type field that describe the action you want to preform.
* when you want to change/update the state of your Redux app, you need to dispatch an action
* The only way to change the state is to emit an action, an object describing what happened

### dispatching an action
* you convey your action to the reducer (the cashier)

## Redux principle #3
* To specify how the state tree is transformed by actions, you write pure reducers
* To specify how the state tree is transformed by actions, you write pure reducers

# Test with Redux and Enzyme
https://medium.com/netscape/testing-a-react-redux-app-using-jest-and-enzyme-b349324803a9

# Testing Reducers
https://medium.com/@netxm/testing-redux-reducers-with-jest-6653abbfe3e1

# Getting Started with Redux - Video
https://egghead.io/courses/getting-started-with-redux

# Redux Docs
https://redux.js.org/

# Enzyme-Redux
https://www.npmjs.com/package/enzyme-redux

# Middleware Tests with a Mock Store
https://github.com/codefellows/seattle-javascript-401n4/blob/master/lectures/36-asynchronous-actions/demos/todo/client/src/app/middleware/__test__/reporter.test.js