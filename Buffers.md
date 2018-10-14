* Prior to the introduction of TypedArray, the JavaScript language had no mechanism for reading or manipulating streams of binary data. 
* The Buffer class was introduced as part of the Node.js API to enable interaction with octet streams in TCP streams, file system operations, and other contexts.
* Instances of the Buffer class are similar to arrays of integers but correspond to fixed-sized, raw memory allocations outside the V8 heap. 
* The size of the Buffer is established when it is created and cannot be changed.
* The Buffer class is within the global scope, making it unlikely that one would need to ever use require('buffer').Buffer.