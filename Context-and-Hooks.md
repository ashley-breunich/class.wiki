# [Context](https://reactjs.org/docs/context.html)

* **Context**: Provides a way to pass data through the component tree without having to pass props down manually at every level.
  * Data is normally passed top-down (parent to child) via props but this can be an issue when many components need access to data. Context provides a way to share values like these between components without having to explicitly pass a prop through every level of the tree.

Context is designed to share data that could be considered _global_. Examples of context are a current authenticated user, theme or preferred language. 

#### See below code sample of how context can help in a situation like making a theme available to an entire component:
```
// Context lets us pass a value deep into the component tree
// without explicitly threading it through every component.
// Create a context for the current theme (with "light" as the default).
const ThemeContext = React.createContext('light');

class App extends React.Component {
  render() {
    // Use a Provider to pass the current theme to the tree below.
    // Any component can read it, no matter how deep it is.
    // In this example, we're passing "dark" as the current value.
    return (
      <ThemeContext.Provider value="dark">
        <Toolbar />
      </ThemeContext.Provider>
    );
  }
}

// A component in the middle doesn't have to
// pass the theme down explicitly anymore.
function Toolbar(props) {
  return (
    <div>
      <ThemedButton />
    </div>
  );
}

class ThemedButton extends React.Component {
  // Assign a contextType to read the current theme context.
  // React will find the closest theme Provider above and use its value.
  // In this example, the current theme is "dark".
  static contextType = ThemeContext;
  render() {
    return <Button theme={this.context} />;
  }
}
```
### React.createContext API
```
const MyContext = React.createContext(defaultValue);
```
_The defaultValue argument is only used when a component does not have a matching Provider above it in the tree._

### Context.Provider
```
<MyContext.Provider value={/* some value */}>
```
Every Context object comes with a Provider React component that allows consuming components to subscribe to context changes.


# [Hooks](https://reactjs.org/docs/hooks-overview.html)
Hooks allow you to use state and other React features without writing a class.
* Backwards compatible.
* Call it inside a function component to add some local state to it.
* React will preserve this state between re-renders.

Hooks are functions that let you “hook into” React state and lifecycle features from function components. 
  * They don’t work inside classes — they let you use React without classes.
  * **useState** is a built-in hook
    * useState returns a pair: the current state value and a function that lets you update it. 
   * You can call this function from an event handler or somewhere else. 
   * It’s similar to this.setState in a class, except it doesn’t merge the old and new state together.

The **Effect Hook**, useEffect, adds the ability to perform side effects from a function component. It serves the same purpose as componentDidMount, componentDidUpdate, and componentWillUnmount in React classes, but unified into a single API.
```
import { useState, useEffect } from 'react';

function Example() {
  const [count, setCount] = useState(0);

  // Similar to componentDidMount and componentDidUpdate:
  useEffect(() => {
    // Update the document title using the browser API
    document.title = `You clicked ${count} times`;
  });

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}
```

### Rules of Hooks 
1. Only call Hooks at the top level. Don’t call Hooks inside loops, conditions, or nested functions.
2. Only call Hooks from React function components. Don’t call Hooks from regular JavaScript functions.