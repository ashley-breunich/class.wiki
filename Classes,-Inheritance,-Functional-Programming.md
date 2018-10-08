* One of JavaScript's best features is the ability to create and inherit from objects without classes and class inheritance.
* A delegate prototype: An object that serves as a base for another object. 
    * When you inherit from a delegate prototype, the new object gets a reference to the prototype.
* Method delegation can preserve memory resources because you only need one copy of each method to be shared by all instances.

## Constructor Function:

```
function Greeter (name) {
  this.name = name || 'John Doe';
}

Greeter.prototype.hello = function hello () {
  return 'Hello, my name is ' + this.name;
}

var george = new Greeter('George');

var msg = george.hello();

console.log(msg); // Hello, my name is George
```
