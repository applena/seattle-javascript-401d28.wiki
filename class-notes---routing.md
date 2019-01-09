# routes
https://repl.it/@applena/routing-and-MONGO
router = specialized middleware designed to segment routes

* standard apache common log output - standardized website data
* morgan gives you the full log from apache
* morgan lets you console.log : method, url, status, response-time ms, res

# Mongo DB
* no SQL database
https://repl.it/@applena/routing-and-MONGO
* saves data in json format
* not good for large data dumps - record storage
* good for document storage
- whatever you put in json you can put in mongo
- mongo cheatsheet in resources in class repo
//mongod --dbpath=pathto/some/folder
// ps aux | prep mongo - find mongo in my processes
//CLI: mongo
// show dbs - shows a list of databases
// use baseball - in the baseball database
// show collections - shows the tables in the database - collections = tables
// db.players.find().pretty(); gives you all teh players
// to find: db.players.find({name:"Ben"}.pretty();)

mongo => gets you in
show dbs => shows all databases
use ____ => gets you into a DB
