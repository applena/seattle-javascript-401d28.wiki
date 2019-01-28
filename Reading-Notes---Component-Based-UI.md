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

