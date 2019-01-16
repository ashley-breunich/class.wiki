## The Basics 

* Combining sockets and React makes your app more "real-time"
* In order to create a websocket service quickly, you can install socket.io with the following command: ```npm i --save socket.io```

**Websockets** are long-running duplex channels between the client and server. 
  * The most important thing to do on the server is to handle a connection of a client, so that you can publish (emit) events to that client. 
```
io.on('connection', (client) => {
  // here you can start emitting events to the client 
});
```