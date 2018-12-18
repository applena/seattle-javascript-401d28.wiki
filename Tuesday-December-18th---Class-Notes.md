* types of testing:
   * unit - integration - acceptance

# this = CONTEXT
## Call and Apply
* instance created by a constructor
* $(this) - when you are in a callback function - refers to the element that has been hit/clicked on

'use strict';
let john = {
  name: "John", 
  age: 50
};

let cathy = {
  name: 'Cathy',
  age: Nan
}

function sayHello(day) {
  return `
  ${this.name} is 
  ${this.age} on 
  ${day}
  `;
}

console.log(sayHello{`Dec 1`));//will produce undefined
console.log(sayHello.call(john, 'Dec 1'));// "John is 50 on Dec 1st"
console.log(sayHello.call(cathy, 'Dec 1'));// "Cathy is Nan on Dec 1st"

* .call => calls the function using an object to create an instance

/////////////////
'use strict';

let person = {name:"John"};

function sayHello(city, state) {
  return `
  ${this.name} is from ${city}, ${state}
  `;
}

console.log(sayHello.apply(person, ['Seattle', 'WA']));//"John is from Seattle WA"

* .apply lets you send more than one parameter into the function as an array
  * passes the context of one object into a function

** jsdoc in VS Code - gives you documention**

/////////////////
## .bind()

'use strict';

let myObj = {
  foo: function() {
    console.log('foo');
  },
    bar: function() {
    console.log('bar');
  },
    baz: function(fn) {
      fn.call();
  }

  /////////the wrong way//////////
  runBadly: function() {
    this.baz( function() {
      this.bar();//owned by immediate function - doesn't know that it is part of the bigger function so doesn't know what 'this' is
      this.foo();
    });

    ////////the right way////////////
    runGoodly: function() {
      this.baz( function() {
       this.bar();//owned by immediate function - doesn't know that it is part of the bigger function so doesn't know what 'this' is
       this.foo();
    }.bind(this)); // this binds the inner function to the context where it was created
  };
};
//////////////////////////////////////

# Objects, Classes, and Inheritance

## Constructor with prototypes
'use strict';

const Animal = function(name) {
 this.name = name;
}

Animal.prototype.walk = () => {
  console.log('walking');

}

let rosie = new Animal('rosie');

const Dog = function(name) {
  //Become an animal
  Animal.call(this, name);//calling Animal using 'this'
  this.name = this.name.toUpperCase();
}

Dog.prototype.speak = () => {
  console.log('woof');
}

Dog.prototype.walk = () => {
  console.log('skip');
}

let rosie = Dog('rosie') //Dog with name rosie
rosie.walk(); // won't work b/c Dog doesn't inherit the prototype walk
rosie.speak();
console.log(rosie);//Dog { name: 'ROSIE' }

Dog gets everything that Animal has
  * Dog properties can override Animal properties
  * won't inherit the prototypes

## Classes

'use strict';

class Animal {
  constructor(name) {
    this.name = name;
  }

  walk() {
    console.log('walking');
  }
}

class Dog extends Animal {// this means that Dogs are Animals
  speak() {
    console.log('woof');
  }

  run(){
    super.walk()//super will run the walk function on the Animal
  }
}

let rosie = new Animal('Rosie');
console.log(rosie): // Animal {name: "Rosie"}
rosie.walk();
rosie.speak();
rosie.run()

* super calls a method in the parent class
* class ____ extends _________ => creates a child class

///////////////
## Factories
* Object.assign -> builds objects from other objects

'use strict';

const Animal = () => ({
  walk: () => {
    console.log('walking');
  },
}) // anything in parentheses become a statement in JS. Fat arrow will automatically return a statement, but not a code block

function DogFactory(name) {
  let dog = Object.assign(
    {},
    {name},//creates an object {name: Rosie}
    {speak},//creates object {speak(); console.log('woof')
    Animal()
  );
  function speak(){console.log('woof')}
  return dog;
}

let rosie = new DogFactory('Rosie');
console.log(rosie)//name, speak, and walk

Object.assign() - makes a new object in the order that it is created. Empty object is the bottom layer. Top layers can overwrite bottom layers so the bottom ones take precedence.

//////////////////
## List Constructor
**list.js***
'use strict';
const List = require('./lib/list.js');
let myList = new List();

myList.push('Rosie');
myList.push('Cookie');
myList.push('Kohna');

console.log(myList);

let newList = myList.map((item, i) => {
  item.toUpperCase()});


**index.js***
'use strict';

class List {

  constructor(){
    this.length = 0;
  }

  push(item) {
    
    this[this.length++] = item;

  }
  
  pop() {
    //Removes the last one
    //change .length
    //returns what was popped
  }

  map(callback){
    let result = new List();
    for(let i=0; i< this.length; i++){
      console.log([i], this[i]);
      result.push( callback(this[i], i));
    }
    return result;
  }
}

module.exports = List;

///////////////////

Rules of functional programming
1) no side affects => code that affects something outside of itself
2) predictable => should do what you think it will do every time
3) Pure => doesn't alter the parameters that are put in (won't change the original parameter)
4) S.O.C. => separation of concerns - each function should only do one thing