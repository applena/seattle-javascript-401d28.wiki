# Lighting Talk - Design Patter: Memento Pattern
* the undo pattern

* originator: vs code editor
* state: what is on your screen - what you've typed
* mementos - each step of the state so that you can undo and go back to an earlier memento

* mementos are managed by the CARETAKER

* originator makes mementos
* caretaker manages mementos but cannot read them
* memento can't be changed

/////////////////////////////////////////////

# UML (read me)
app.get('/books')
get.books(x,y)
x=?
y=?
return: ??

draw arrows to show what calls what
what gets call which functions and what do they do

also include a data flow drawing: user -> server -> foo.js -> ...

///////////////////////////////////////////////
https://repl.it/@applena/auth-server
# Authentication
* Who you are - you are who you say you are

# Authorization
* What you can do

## auth-server
1) create an account
* app.post('/signup', function()=> {})
- get good info => require: username / require: password / optional: email
* sends back a token - JWT (big string of characters) that they can use later on

2) sign in
* app.post('/signin', function()=> {});
- post because we are creating a session with the token 
** session: object with user id and whatever else you want in there - sends the sever info about you - JWT token
** JWT token is the session
* username and password in the header of the request
* get username and password => validate => return token
- to validate the password, we are going to Bcrypt (compare = true/false). If true, return token / false = error

**server.js
-stock
* app.use(authRouter) 
* router.js
 --authRouter will have a Post/signin and a post/signup
* usermodel.js
-- has the schema

* app.get('/money', auth, function()=>{});
- auth middleware
- signin uses auth middleware and then uses auth middleware to restrict access on every path so you can only access if you are signed in

# passwords
* hashing - converts your password into numbers and letters
* uses the algorithm called BCRYPT + SALT
* never store passwords in plain text
* never encrypt in a way that can be unencrypted
* BCRYPT is the new standard - turns 3 letters into 60 letters => this is the hash
* Secret => secret+Hash+secret+another BCRYPT 
* secret = salt
* there is no decrypt => one-way