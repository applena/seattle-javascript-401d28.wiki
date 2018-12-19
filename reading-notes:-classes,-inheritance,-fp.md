3 Different Kinds of Prototypal Inheritance: ES6+ Edition
1) Delegation / Differential Inheritance
  * Method delegation can preserve memory resources because you only need one copy of each method to be shared by all instances. 
2) Concatenative Inheritance / Cloning / Mixins
  * Concatenative inheritance is the process of copying the properties from one object to another, without retaining a reference between the two objects.
  * achieved using `Object.assign()
3) Functional Inheritance
  * makes use of a factory function, and then tacks on new properties using concatenative inheritance
  * Functions created for the purpose of extending existing objects are commonly referred to as functional mixins
4) Composition Over Class Inheritance
  * Composition is:
    *Simpler
    *More expressive
    *More flexible
5) Stamps
  * Stamps are composable factory functions.
6) Descriptor
A descriptor contains:

`methods` — A set of methods that will be added to the object’s delegate prototype.
`properties` — A set of properties that will be added to new object instances by assignment.
`initializers` — An array of functions that will run in sequence. Stamp details and arguments get passed to initializers.
`staticProperties` — A set of static properties that will be copied by assignment to the stamp.
////////////////////////
# functional programming
*  console has a function viewHTML that can be used to look at HTML documents.
/////////////////
# You don't know JS - OBJECT PROTOTYPES and THIS
## i took written notes on this prior to the start of class
//////////////////