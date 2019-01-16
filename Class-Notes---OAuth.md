# Authentication Protocol
# OAuth 
https://repl.it/@applena/OAuth
* connecting through someone else (connecting via facebook)
* logging in AND giving access (ex to facebook)
* app then becomes you (ex can post AS you in facebook)
* both authentication and authorization

* user asks for access => gets sent to Google to get permission => grants permission => google sends server a "code." => server sends Google Token Server the 'code' => Google Token Server agrees that it is valid => Google token server sends a token back => server sends the token to the google server to act just like the user
- that token makes the server the user

## Three authentications
1) Basic Auth  - username/ password and token
2) Oauth - token
3) Bearer - token

## www-server
* creates a link to a popup or login form

## in auth server
 - .get('/oauth') => google class this path
 -- 'doGoogle()' => handshakes => get data objects (cat pics) => in model - add user and send a token

CLI command to see DB: db.users.find().pretty()