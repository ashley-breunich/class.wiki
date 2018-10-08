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

## Factory Function: 

```
const proto = {
  hello () {
    return `Hello, my name is ${ this.name }`;
  }
};

const greeter = (name) => Object.assign(Object.create(proto), {
  name
});

const george = greeter('george');

const msg = george.hello();

console.log(msg);
```

_* One major drawback to delegation is that it’s not very good for storing state. If you try to store state as objects or arrays, mutating any member of the object or array will mutate the member for every instance that shares the prototype. In order to preserve instance safety, you need to make a copy of the state for each object._

* Concatenative inheritance: The process of copying the properties from one object to another, without retaining a reference between the two objects. It relies on JavaScript’s dynamic object extension feature.

### Functional Inheritance
* Functional inheritance makes use of a factory function and then tacks on new properties using concatenative inheritance.

### Stamps
* A stamp is a composable factory function that returns object instances based on its descriptor.

```
stamp(options?: Object, ...args?: [...Any]) => instance: Object
```

* Stamps have a method called `.compose()`:

```
Stamp.compose(...args?: [...Composable]) => Stamp

```

### Descriptor
* Composable descriptor (or just descriptor) is a meta data object which contains the information necessary to create an object instance.
* A descriptor contains:
1. `methods` — A set of methods that will be added to the object’s delegate prototype.
2. `properties` — A set of properties that will be added to new object instances by assignment.
3. `initializers` — An array of functions that will run in sequence. Stamp details and arguments get passed to initializers.
4. `staticProperties` — A set of static properties that will be copied by assignment to the stamp.

## Objects: 
* Objects come in two forms: the declarative (literal) form, and the constructed form.

* The literal syntax for an object looks like this:

```
var myObj = {
	key: value
	// ...
};
```

The constructed form looks like this:

```
var myObj = new Object();
myObj.key = value;
```

* It's a common mis-statement that "everything in JavaScript is an object". This is clearly not true.

