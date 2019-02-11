# Context API
https://reactjs.org/docs/context.html

## When to Use Context
* context lets us pass a value deep into the component tree without explicitly threading it through every component. 
```const ThemeContext = React.createContext('light');```
* use a provider to pass the context
```      
<ThemeContext.Provider value="dark">
  <Toolbar />
</ThemeContext.Provider>
```

* used when some data needs to be acceessible by MANY components at different nesting levels

* a way to avoid context is to bind the props to a larger component and pass that one component down:
```
function Page(props) {
  const user = props.user;
  const userLink = (
    <Link href={user.permalink}>
      <Avatar user={user} size={props.avatarSize} />
    </Link>
  );
  return <PageLayout userLink={userLink} />;
}

// Now, we have:
<Page user={user} />
// ... which renders ...
<PageLayout userLink={...} />
// ... which renders ...
<NavigationBar userLink={...} />
// ... which renders ...
{props.userLink}
```
## API
### React.createContext
```const MyContext = React.createContext(defaultValue);```
* creates a context object that components can subscribe to. They can then access the context
* use defaultValue for testing component in isolation

### Context.Provider
```<MyContext.Provider value={/* some value */}>```
* every context obj comes with a provider react component that allows consuming components to subscribe a context changes

### Class.contextType
```
class MyClass extends React.Component {
  componentDidMount() {
    let value = this.context;
    /* perform a side-effect at mount using the value of MyContext */
  }
  componentDidUpdate() {
    let value = this.context;
    /* ... */
  }
  componentWillUnmount() {
    let value = this.context;
    /* ... */
  }
  render() {
    let value = this.context;
    /* render something based on the value of MyContext */
  }
}
MyClass.contextType = MyContext;
```
### Context.Consumer
```
<MyContext.Consumer>
  {value => /* render something based on the context value */}
</MyContext.Consumer>
```
* a component that subscribes to context changes

# Hooks API
https://reactjs.org/docs/hooks-overview.html

### State Hook
* useState() => hook that returns a pair: the current state value and a function to update that state
* The only argument is the initial state
* can be used more than once
```
function ExampleWithManyStates() {
  // Declare multiple state variables!
  const [age, setAge] = useState(42);
  const [fruit, setFruit] = useState('banana');
  const [todos, setTodos] = useState([{ text: 'Learn Hooks' }]);
  // ...
}
```
### What is a hook?
* functions that let you hook into React state and lifecycle from a function
* don't work in classes

### Effect Hook {#-effect-hook}
* side effects/ effects => affect other components and can't be done during rendering
* useEffect() => effect hook => lets you perform side effects from a function component
* making a change after React updates teh DOM
* useEffect => telling React to run your 'effect' function after making the changes to the DOM
* declared inside the component so they have access to its props and state. 

## Rules of Hooks:
* only call at the top level - never in a loop, condition or nested function
* only call hooks from react function components NOT regular JS functions

## Building Your Own Hooks
