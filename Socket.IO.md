## The Basics 

* Combining sockets and React makes your app more "real-time"
* In order to create a websocket service quickly, you can install socket.io with the following command: ```npm i --save socket.io```

**Websockets** are long-running duplex channels between the client and server. 
  * The most important thing to do on the server is to handle a connection of a client, so that you can publish (emit) events to that client. 

#### Sample Code
```
const io = require('socket.io')();

io.on('connection', (client) => {
  client.on('subscribeToTimer', (interval) => {
    console.log('client is subscribing to timer with interval ', interval);
    setInterval(() => {
      client.emit('timer', new Date());
    }, interval);
  });
});

const port = 8000;
io.listen(port);
console.log('listening on port ', port);
```