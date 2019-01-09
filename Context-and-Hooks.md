## Context 

* **Context**: Provides a way to pass data through the component tree without having to pass props down manually at every level.
  * Data is normally passed top-down (parent to child) via props but this can be an issue when many components need access to data. Context provides a way to share values like these between components without having to explicitly pass a prop through every level of the tree.

Context is designed to share data that could be considered _global_. Examples of context are a current authenticated user, theme or preferred language. 

#### See below code sample of how context can help in a situation like making a theme available to an entire component:
```
const ThemeContext = React.createContext('light');

class App extends React.Component {
  render() {
    return (
      <ThemeContext.Provider value="dark">
        <Toolbar />
      </ThemeContext.Provider>
    );
  }
}

function Toolbar(props) {
  return (
    <div>
      <ThemedButton />
    </div>
  );
}

class ThemedButton extends React.Component {
  static contextType = ThemeContext;
  render() {
    return <Button theme={this.context} />;
  }
}
```

