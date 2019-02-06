# async actions
https://redux.js.org/advanced/async-actions

## Actions
* two important moments: the moment you start the call adn the moment when you receive an answer

### an action informing the reducers that the request began
### an action informing the reducers that the request finished successfully
### an action informing the reducers that the request failed

## synchronous Action Crators

# redux thunk
https://alligator.io/redux/redux-thunk/
* actions are dispatched synchronously by default
* for async functions, use middleware that sits between an action and the action reaching the reducers
* two popular libraries that do this:
### Redux thunk and Redux Saga

## Redux thunk
* middleware that lets you call action creators that return a function instead of an action object
* that function receives the store's dispatch method, which is then used to dispatch regular synchronous actions inside the body of hte funciton once the async part is done
* thunk = a funciton is used to delay the evaluation of an operation

### npm i redux-thunk

# suspense(alpha/beta)
https://blog.logrocket.com/async-rendering-in-react-with-suspense-5d0eaac886c8
## Async Rendering in React using React Suspense
* react feature that allows you to defer rendering part of your app until somne condition is met