# Combining React with Socket.io for Real-Time goodness
https://medium.com/dailyjs/combining-react-with-socket-io-for-real-time-goodness-d26168429a34

## Setting up the basics
* create-react-app socket-timer
* npm i --save socket.io
* create server.js
* in your server: const io = require('socket.io')();
```
io.on('connection', (client) => {
  // here you can start emitting events to the client 
});
```
* then tell socket.io to start listening
```
const port = 8000;
io.listen(port);
console.log('listening on port ', port);
```
## Socket.io on the client
* wire up the client socket code that'll communicate with the server side socket

# Going Real Time with Socket.IO, Node.Js and React
https://www.valentinog.com/blog/socket-io-node-js-react/

* WebSocket = internet communication protocol
* it provides a full-duplex channel over a single TCP connection