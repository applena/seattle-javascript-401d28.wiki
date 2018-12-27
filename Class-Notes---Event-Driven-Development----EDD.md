Lighting Talk: 10 point assignment BONUS 
10 - 15 minutes
power point
1/7 - Liskov Substitution Principle
---------------------------------------------------
next('putting anything in this is a catastrophic error and will render to the page');

let x = 10
console.log(x++)//10 - increments after it console.logs
console.log(++x)//11 - increments before it console.logs

------------------------------------------------------

# Event Driven Development
https://repl.it/@applena/event-driven-development

* document.getElementById('foo').addEventListener('click', function() {})
* $('span').on('click', function(e) {});
* app.get('/contnet', (req, res) => {});

* non-linear code
* something needs to trigger an event for the code to run
// a function that listens to the time and tells another function that x minutes have passed. The second function does something like removes the cache and fetches the data from the database to refill the cache

##EDD - event driven development
* a style or pattern -> a way to develop a system
* issue:
  1) if an event isn't heard, what do we do?
    - require that I get heard with a pingback - the event tracks everyone who is listening

##TDD - test driven development
* unit testing -> does this function always work the way I expect
* integration testing => does my module work with other modules (no mock apps)
* acceptance testing -> does the app work as intended (does the site work the way I think by testing on the site)

##BDD - behavior driven development

##ATDD - acceptance test driven development


