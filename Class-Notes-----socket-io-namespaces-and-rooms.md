# Socket.IO
https://repl.it/@applena/socket-io-rooms-and-namespaces

## http://localhost:3000/books
* route (app.get('books');
* path /books
* query string = specific rule or info (/books/?id=8)

## http://localhost:3000/codefellows
* /codefellows = NAMESPACE (in socket.io)
* / = default namespace
* /codefellow = codefellows namepace

* one server can have a billion namespaces

## ROOMS
* a room exists inside of a namespace
* namespace can have 'n' number of rooms
* a room can have 'n' number of namespaces

* namespaces are the areas - channels are rooms

### server
* codefellows
  * students
  * instructors
  * staff
* lynnwood
  * mall
  * chains

* inside a server there are many namespaces and inside the namespaces are many rooms
* clients can connect to a namespace and join a room
  * cannot join more than room in a namespace at a time
  * can have multiple connections to namespaces