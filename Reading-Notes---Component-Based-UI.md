# React Hello World
https://reactjs.org/docs/hello-world.html

## Introducing JSX
* JSX => syntax extension to JavaScript
* you can put any JavaScript expression inside the curly braces in JSX
```
const element = <h1>Hello, {name}</h1>;
```
```
const element = (
  <h1>
    Hello, {formatName(user)}!
  </h1>
);
```
* wrap it in () to avoid automatic semicolon insertion
* can use JSX inside of if statements and for loops:
```
function getGreeting(user) {
  if (user) {
    return <h1>Hello, {formatName(user)}!</h1>;
  }
  return <h1>Hello, Stranger.</h1>;
}
```
* use quotes to specify string literals as attributes
* use curly braces to embed a JS expression in an attribute
```
const element = <img src={user.avatarUrl}></img>;
```
### specifying children with JSX
* You can nest elements just like html
```
const element = (
  <div>
    <h1>Hello!</h1>
    <h2>Good to see you here.</h2>
  </div>
);

```
### JSX prevents injection attacks
* React DOM escapes any values embedded in JSX before rendering them so you can't inject anything that is not explicitly written in your app. 
* everything is converted to a string before being rendered

### JSX represents objects
* everything is a React.createElement() call - turns everything into objects
* these objects are called React Elements => descriptions of what you want to see on the screen

## Rending Elements
* element -> building blocks of react - describe what you want to see on the page
* elements => objects

### Rendering an Element into the DOM
* to render, pass both to ReactDOM.render();
```
const element = <h1>Hello, world</h1>;
ReactDOM.render(element, document.getElementById('root'));
```

### updating the rendered element
* elements are immutable
* elements represent the UI at a certain point in time

### React Only Updates What Is Necessary
* React DOM compares the element and its children to the previous one and only changes what it has to 

## Components and Props
* components => split the UI into independent, reusable pieces and think about each piece in isolation
* like functions
* props = parameters
```
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}
```
* can also be a class:
```
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
```
```
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

const element = <Welcome name="Sara" />;
ReactDOM.render(
  element,
  document.getElementById('root')
);
```
* Let’s recap what happens in this example:

1. We call ReactDOM.render() with the <Welcome name="Sara" /> element.
2. React calls the Welcome component with {name: 'Sara'} as the props.
3. Our Welcome component returns a <h1>Hello, Sara</h1> element as the result.
4. React DOM efficiently updates the DOM to match <h1>Hello, Sara</h1>.

* always start component names with a capital letter. Lower case letter represents an HTML tag

### Extracting Components
* components can be broken down into smaller components

### Props are Read-Only
* components must never modify its own props
* all React components must act like pure functions with respect to their props

## State and Lifecycle
* state => similar to props but it is private and fully controlled by the component
* state is only available to classes

### converting a function to a class
1. create an ES6 class, wiht the same name that extends React.Component
2. Add a single empty method to it called `render()`
3. Move the body of the function into the `render()` method
4. Replace `props` with `this.props` in the `render()` body
5. Delete the remaining empty function declaration
```
class Clock extends React.Component {
  render() {
    return (
      <div>
        <h1>Hello, world!</h1>
        <h2>It is {this.props.date.toLocaleTimeString()}.</h2>
      </div>
    );
  }
}
```
### Adding Local State to a Class
1. Replace `this.props.date` with `this.state.date` in the `render()` method
2. Add a class constructor that assigns the initial `this.state`
```
class Clock extends React.Component {
  constructor(props) {
    super(props);
    this.state = {date: new Date()};
  }

  render() {
    return (
      <div>
        <h1>Hello, world!</h1>
        <h2>It is {this.state.date.toLocaleTimeString()}.</h2>
      </div>
    );
  }
}
```
* pass props to the base constructor
* class components should always call the base constructor with props

3. Remove the date prop from the <Clock /> element

