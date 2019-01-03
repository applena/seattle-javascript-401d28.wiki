# Socket.IO
https://repl.it/@applena/socketio

* TCP and HTTP = protocols
- HTTP = stateless - no state maintained - asking the server for something then the next time ask for something, you are not remembered. Uses TCP.
- TCP = rules for transmitting data - bit by bit / buffer by buffer - stateful because connection is stable 

## WEB SOCKETS
* combines both TCP and HTTP
* connect to what looks like a TCP server over HTTP

## socket.io => library that implements web sockets
* web sockets maintains a connection that socket.io falls back onto when socket.io is not supported

* server - has listeners (.on()) and responders (.emit())
* clients - make requests and attach to server when they want to
