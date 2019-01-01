# socket.io
https://socket.io/get-started/chat/
## The web framework
* to set up a chat application:
1) install a package.json - npm init
{
  "name": "socket-chat-example",
  "version": "0.0.1",
  "description": "my first socket.io app",
  "dependencies": {}
}
2) populate with dependencies: npm install --save express
3) create a index.js file
var app = require('express')();
var http = require('http').Server(app);

app.get('/', function(req, res){
  res.send('<h1>Hello world</h1>');
});

http.listen(3000, function(){
  console.log('listening on *:3000');
});
## serving HTML
3) create an index.html file 
4) refactor route handler to use sendFile
app.get('/', function(req, res){
  res.sendFile(__dirname + '/index.html');
});
5) create a space for message in html page with an id of messages
## Integrating Socket.IO
* socket.io is two parts: 
  - a server that mounts on a node.js http server - socket.io
  - a client library that loads on the browser side - socket.io-client
6) npm install --save socket.io
7) in index.js
var app = require('express')();
var http = require('http').Server(app);
var io = require('socket.io')(http);

app.get('/', function(req, res){
  res.sendFile(__dirname + '/index.html');
});

io.on('connection', function(socket){
  console.log('a user connected');
});

http.listen(3000, function(){
  console.log('listening on *:3000');
});
* this creates a new instance of socket.io by passing the http object
* then listens on the connection for incoming sockets
8) to disconnect:
io.on('connection', function(socket){
  console.log('a user connected');
  socket.on('disconnect', function(){
    console.log('user disconnected');
  });
});
## Emitting Events
<script>
  $(function () {
    var socket = io();
    $('form').submit(function(){
      socket.emit('chat message', $('#m').val());
      $('#m').val('');
      return false;
    });
  });
</script>
//////////////////////////
# Socket.IO Tutorial
https://www.tutorialspoint.com/socket.io/
* socket.io enables real-time bidirectional event-based communication
* built on top of the WebSocketsAPI and Node.js

## Real-Time Applications
* instant messages - chat apps
* Push notifications
* Collaboration Apps - like google docs
* Online Gaming

## Environment
* need Node and npm installed - make a package json and install Express and Socket.IO
npm install --save express socket.io
* use nodemon to monitor server

## Hello World
* use app.js to listen on the port and use app.get('/', function (req, res) => {res.sendfile('index.html')});
* make an index.html to render the page
* setting up the basic app:
var app = require('express')();
var http = require('http').Server(app);
var io = require('socket.io')(http);

app.get('/', function(req, res) {
   res.sendfile('index.html');
});

//Whenever someone connects this gets executed
io.on('connection', function(socket) {
   console.log('A user connected');

   //Whenever someone disconnects this piece of code executed
   socket.on('disconnect', function () {
      console.log('A user disconnected');
   });
});

http.listen(3000, function() {
   console.log('listening on *:3000');
});

* in index.html:
<!DOCTYPE html>
<html>
   <head>
      <title>Hello world</title>
   </head>
   <script src = "/socket.io/socket.io.js"></script>
   
   <script>
      var socket = io();
   </script>
   <body>Hello world</body>
</html>

## Event Handling
* reserved events built into socket.io:
Connect
Message
Disconnect
Reconnect
Ping
Join and
Leave
* client-side socket object reserved events:
Connect
Connect_error
Connect_timeout
Reconnect, etc
* sending a message:
io.on('connection', function(socket) {
   console.log('A user connected');

   //Send a message after a timeout of 4seconds
   setTimeout(function() {
      socket.send('Sent a message 4seconds after connection!');
   }, 4000);

   socket.on('disconnect', function () {
      console.log('A user disconnected');
   });
});

* in the HTML page:
<script>
   var socket = io();
   socket.on('message', function(data){document.write(data)});
</script>

* to send a custom event:
io.on('connection', function(socket) {
   console.log('A user connected');

   //Send a message when 
   setTimeout(function() {
      //Sending an object when emmiting an event
      socket.emit('testerEvent', { description: 'A custom event named testerEvent!'});
   }, 4000);

   socket.on('disconnect', function () {
      console.log('A user disconnected');
   });
});

* need a listener in the html:
   <script>
      var socket = io();
      socket.on('testerEvent', function(data){document.write(data.description)});
   </script>

## other things that socket.io can do:
* boradcasting
* namespaces
* rooms
* error handling
* logging and debugging
* internals
* chat application