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
