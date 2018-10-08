## Understanding Error-First Callbacks

* Continuation-Passing Style (CPS) is the old-school name for how Node.js uses callbacks today. In CPS, a “continuation function” (read: “callback”) is passed as an argument to be called once the rest of that code has been run. This allows different functions to asynchronously hand control back and forth across an application.

### There’s really only two rules for defining an error-first callback:
1. The first argument of the callback is reserved for an error object. If an error occurred, it will be returned by the first err argument.
2. The second argument of the callback is reserved for any successful response data. If no error occurred, err will be set to null and any successful data will be returned in the second argument.

```
fs.readFile('/foo.txt', function(err, data) {
  // If an error occurred, handle it (throw, propagate, etc)
  if(err) {
    console.log('Unknown Error');
    return;
  }
  // Otherwise, log the file contents
  console.log(data);
});
```
* With a solid callback protocol in hand, you are no longer limited to using one callback at a time. Callbacks can be called in parallel, in a queue, in serial, or any other combination you can imagine. 
    * If you want to read in 10 different files, or make 100 different API calls, there’s no reason to make them 
    one-at-a-time.

## File System 
* File I/O is provided by simple wrappers around standard POSIX functions. 
* To use this module do require('fs'). 
* All the methods have asynchronous and synchronous forms.

Asynchronous

```
const fs = require('fs');

fs.unlink('/tmp/hello', (err) => {
  if (err) throw err;
  console.log('successfully deleted /tmp/hello');
});
```

Synchronous

```
const fs = require('fs');

fs.unlinkSync('/tmp/hello');
console.log('successfully deleted /tmp/hello');
```
_In busy processes, the programmer is strongly encouraged to use the asynchronous versions of these calls. The synchronous versions will block the entire process until they complete — halting all connections._

## Asynchronous Programming - Eloquent JavaScript

* In a synchronous programming model, things happen one at a time. When you
call a function that performs a long-running action, it returns only when the action has finished and it can return the result. This stops your program for the time the action takes.
* An asynchronous model allows multiple things to happen at the same time.
When you start an action, your program continues to run. When the action
finishes, the program is informed and gets access to the result (for example, the data read from disk).

### Callbacks
* One approach to asynchronous programming is to make functions that perform a slow action take an extra argument, a callback function.
     * The action is started, and when it finishes, the callback function is called with the result.
* In a way, asynchronicity is contagious. Any function that calls a function
that works asynchronously must itself be asynchronous, using a callback or
similar mechanism to deliver its result.

### Promises
* A promise is an asynchronous action that may complete at some point and produce a value. It is able to notify anyone who is interested when its value is available.
* The easiest way to create a promise is by calling Promise.resolve. This
function ensures that the value you give it is wrapped in a promise.

```
let fifteen = Promise.resolve(15);
fifteen.then(value => console.log(`Got ${value}`));
// → Got 15
```
* To get the result of a promise, you can use its then method. This registers a
callback function to be called when the promise resolves and produces a value.
* The then method returns another promise, which resolves to the value that the handler function returns or, if that returns a promise, waits for that promise and then resolves to its result.
* To create a promise, you can use Promise as a constructor 
   * It expects a function as an argument (which it immediately calls), passing it a function that is can use to resolve the promise. 

```
function storage(nest, name) {
return new Promise(resolve => {
nest.readStorage(name, result => resolve(result));
});
}
storage(bigOak, "enemies")
.then(value => console.log("Got", value));
```

### Failure 
* Regular JavaScript computations can fail by throwing an exception.
* A widely used convention is that the first argument to the callback is used
to indicate that the action failed, and the second contains the value produced
by the action when it was successful. Such callback functions must always
check whether they received an exception and make sure that any problems
they cause, including exceptions thrown by functions they call, are caught and
given to the right function.
* RESOLVED = The action finished successfully.
* REJECTED = The action failed. 
* Resolve handlers (then) are called ONLY when the action is successful and rejections are automatically propagate to the new promise that is returned by then. 
* Much like resolving a promise provides a value, rejecting one also provides
one, usually called the reason of the rejection.
* To explicitly handle such rejections, promises have a catch method that
registers a handler to be called when the promise is rejected, similar to how
then handlers handle normal resolution.

```
new Promise((_, reject) => reject(new Error("Fail")))
.then(value => console.log("Handler 1"))
.catch(reason => {
console.log("Caught failure " + reason);
return "nothing";
})
.then(value => console.log("Handler 2", value));
// → Caught failure Error: Fail
// → Handler 2 nothing
```

* To build an asynchronous loop, for the retries, we need to use a recursive
function — a regular loop doesn’t allow us to stop and wait for an asynchronous
action.
* Promise.resolve is used to convert the value returned by handler to a
promise if it isn’t already.
* When working with collections of promises running at the same time, the
Promise.all function can be useful. It returns a promise that waits for all of
the promises in the array to resolve and then resolves to an array of the values
that these promises produced (in the same order as the original array).

```
requestType("ping", () => "pong");
function availableNeighbors(nest) {
let requests = nest.neighbors.map(neighbor => {
return request(nest, neighbor, "ping")
.then(() => true, () => false);
});
return Promise.all(requests).then(result => {
return nest.neighbors.filter((_, i) => result[i]);
});
}
```
_* When a neighbor isn’t available, we don’t want the entire combined promise_
_to fail since then we still wouldn’t know anything. So the function that is_
_mapped over the set of neighbors to turn them into request promises attaches_
_handlers that make successful requests produce true and rejected ones produce_
_false._
_ In the handler for the combined promise, filter is used to remove those_
_elements from the neighbors array whose corresponding value is false. This_
_makes use of the fact that filter passes the array index of the current element_
_190 as a second argument to its filtering function (map, some, and similar higherorder array methods do the same)._

### Network Flooding
* This style of network communication is called flooding—it floods the network
with a piece of information until all nodes have it.

## Async Functions
* An async function is marked by the word async before the function keyword. Methods can also be made async by writing async before their name. When
such a function or method is called, it returns a promise. As soon as the body
returns something, that promise is resolved. If it throws an exception, the
promise is rejected.
* Inside an async function, the word await can be put in front of an expression
to wait for a promise to resolve and only then continue the execution of the
function.

## Generators
* This ability of functions to be paused and then resumed again is not exclusive
to async functions. JavaScript also has a feature called generator functions.
These are similar, but without the promises.
* You can define a function with function* to make it a generator function

```
function* powers(n) {
for (let current = n;; current *= n) {
yield current;
}
}
for (let power of powers(3)) {
if (power > 50) break;
console.log(power);
}
// → 3
// → 9
// → 27
```
* An async function is a special type of generator 
