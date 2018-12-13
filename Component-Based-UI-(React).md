Below is a very basic React example (a Hello World display):
```
ReactDOM.render(
  <h1>Hello, world!</h1>,
  document.getElementById('root')
);
```

The h1 tags that you see above are neither a string nor HTML. They are called JSX, a syntax extension to JavaScript. React doesn't request JSX but must people use it as it is really helpful. 

React embraces the fact that rendering logic is inherently coupled with other UI logic: 
1. How events are handled
2. How the state changes over time
3. How the data is prepared for display

Instead of artificially separating technologies by putting markup and logic in separate files, React separates concerns with loosely coupled units called “components” that contain both.

### Embedding Expressions in JSX
```
const name = 'Josh Perez';
const element = <h1>Hello, {name}</h1>;

ReactDOM.render(
  element,
  document.getElementById('root')
);
```

In the above example, you declare a variable called name and then use it inside JSX by wrapping it in curly braces.

You can put any valid JavaScript expression inside the curly braces in JSX.

After compilation, JSX expressions become regular JavaScript function calls and evaluate to JavaScript objects.

##### Example of Logic in JSX
```
function getGreeting(user) {
  if (user) {
    return <h1>Hello, {formatName(user)}!</h1>;
  }
  return <h1>Hello, Stranger.</h1>;
}
```

**" "** = String literals

**{}** = Allow you to embed a JavaScript expression in an attribute

* You should either use quotes (for string values) or curly braces (for expressions), but not both in the same attribute.

_Note: React DOM uses camelCase property naming convention instead of HTML attribute names._

#### JSX Prevents Injection Attacks

By default, React DOM escapes any values embedded in JSX before rendering them. Everything is converted to a string before being rendered. 
   * This helps prevent XSS (cross-site-scripting) attacks.

#### JSX Represents Objects

Babel compiles JSX down to React.createElement() calls: 

ie: These two examples are identical:
```
const element = (
  <h1 className="greeting">
    Hello, world!
  </h1>
);
```
**AND**
```
const element = React.createElement(
  'h1',
  {className: 'greeting'},
  'Hello, world!'
);
```

## Rendering Elements

An element describes what you want to see on the screen. React elements are plain objects. React DOM takes care of updating the DOM to match the React elements

The root div is a "root" DOM node because everything inside it will be managed by React DOM. 

##### How to Render React Element into a Root DOM Node
```
const element = <h1>Hello, world</h1>;
ReactDOM.render(element, document.getElementById('root'));
```
React elements are **immutable**. Once you create an element, you can’t change its children or attributes. An element is like a single frame in a movie: _it represents the UI at a certain point in time_.

**React ONLY updates what is necessary!** React DOM compares the element and its children to the previous one, and only applies the DOM updates necessary to bring the DOM to the desired state.
