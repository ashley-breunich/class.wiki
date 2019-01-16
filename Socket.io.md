# The Basics 

* Combining sockets and React makes your app more "real-time"
* In order to create a websocket service quickly, you can install socket.io with the following command: ```npm i --save socket.io```
* Socket.io client library: ```npm i --save socket.io-client```
* Socket.IO works mostly by the means of Node.js events: you can listen for a connection event, fire up a function when a new user connects to the server, and emit a message (basically an event) over a socket.

_It's important to keep in mind that Socket.IO is NOT an WebSocket implementation._
  * The authors state that “Socket.IO indeed uses WebSocket as a transport when possible [..] but a WebSocket client will not be able to connect to a Socket.IO server, and a Socket.IO client will not be able to connect to a WebSocket server”.
  * Besides that, the framework behaves exactly like WebSockets.

**Websockets** are long-running duplex channels between the client and server over a single TCP connection. 
  * The most important thing to do on the server is to handle a connection of a client, so that you can publish (emit) events to that client. 
  * With WebSockets, a client and a server will be able to talk to each other in real time, kind of like they were involved in a telephone call: once connected, a client will be able to receive data from the server, without any need to continuously refresh the web page.
  * WebSockets work with an event-driven model: both the server and the client can react to events and messages.

### Sample Code - Server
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

### Sample Code - Client
```
import openSocket from 'socket.io-client';
const  socket = openSocket('http://localhost:8000');
function subscribeToTimer(cb) {
  socket.on('timer', timestamp => cb(null, timestamp));
  socket.emit('subscribeToTimer', 1000);
}
export { subscribeToTimer };
```

### Sample Code - React API File 
```
constructor(props) {
  super(props);
  subscribeToTimer((err, timestamp) => this.setState({ 
    timestamp 
  }));
}

state = {
  timestamp: 'no timestamp yet'
};

render() {
  return (
    <div className="App">
      <p className="App-intro">
      This is the timer value: {this.state.timestamp}
      </p>
    </div>
  );
}
```