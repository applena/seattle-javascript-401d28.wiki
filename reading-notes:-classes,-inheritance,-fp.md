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