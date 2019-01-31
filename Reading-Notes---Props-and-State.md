# setState explained
https://css-tricks.com/understanding-react-setstate/

* setState is the only legit way to update state after the initial state setup

* reconciliation: the way React updates the DOM by making changes to the component based on the change in state

* when setState() is triggered, React creates a new tree containing the reactive elements in the comment

## passing a function to setState()
* Object.assign() - used to copy data from a source object to a target object.
* if the data has the same keys, the last object wins

## Access Previous State Using Updater
* an updater allows you access the current state and put it to use immediately to update other items

``
changeCount = () => {
  this.setState((prevState) => {
    return { count: prevState.count - 1}
  })
}
```
* setState() should be treated async
* do no expect state to change after calling setState()

# functional vs class components
https://medium.com/@Zwenza/functional-vs-class-components-in-react-231e3fbd7108

## differences between functional and class-components
1) syntax: 
### functional components
* functional is just plain JS function which accepts props and returns and react element
** CanNOT setState in your component
** will not have its own state
* cannot use lifecycle hooks because they come from React.Component
#### benefits
1. easier to read and test
2. less code
3. help you use best practices
4. performance boost

* use when you are writing a presentational component which doesn't have its own state or needs to access a lifecycle hook.

### class components
* class component requires you to extend from React.Component to create a render function which returns a React element.

# handling events
https://reactjs.org/docs/handling-events.html

* react events are named using camelCase
* JSX - pass a function as the event handler rather than a string
* cannot return false to prevent default behavior in React.
* don't need 'addEventListener' - just provide a listener when the element is initially rendered
* must use arrow functions
```
class LoggingButton extends React.Component {
  handleClick() {
    console.log('this is:', this);
  }

  render() {
    // This syntax ensures `this` is bound within handleClick
    return (
      <button onClick={(e) => this.handleClick(e)}>
        Click me
      </button>
    );
  }
}
```

# forms
https://reactjs.org/docs/forms.html

## controlled Components
* an input form element whose value is controlled by React is called "controlled component"
* set the value on the input to {this.state.value}