# Inheritance
[3 Different Kinds of Prototypal Inheritance: ES6+ Edition](https://medium.com/javascript-scene/3-different-kinds-of-prototypal-inheritance-es6-edition-32d777fa16c9)

> JavaScript is one of the most expressive programming languages ever created. One of its best features is the ability to create and inherit from objects without classes and class inheritance.

#### Delegation / Differential Inheritance
A delegate prototype is an object that serves as a base for another object. When you inherit from a delegate prototype, the new object gets a reference to the prototype.

#### Concatenative Inheritance / Cloning / Mixins
Concatenative inheritance is the process of copying the properties from one object to another, without retaining a reference between the two objects. It relies on JavaScript’s dynamic object extension feature.

#### Functional Inheritance
Functions created for the purpose of extending existing objects are commonly referred to as functional mixins. The primary advantage of using functions for extension is that it allows you to use the function closure to encapsulate private data. In other words, you can enforce private state.

#### Composition Over Class Inheritance
Class inheritance creates is-a relationships with restrictive taxonomies, all of which are eventually wrong for new use-cases. But it turns out, we usually employ inheritance for has-a, uses-a, or can-do relationships.

# Classes

#### Class declarations
Declaring a class is easy! you use the class keyword with the name of the class. For example: \
`class Rectangle {`  
  `constructor(height, width) {` 
    `this.height = height;`  
    `this.width = width;`  
  `}`
}` (example from mdn)
#### Class expressions

A class expression is another way to define a class. Class expressions can be named or unnamed. The name given to a named class expression is local to the class's body.


### Additional Resources
#### Videos
[javascript context tutorial](https://www.youtube.com/watch?v=fjJoX9F_F5g)
#### Bookmark / Skim
[MDN inheritance](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Inheritance_and_the_prototype_chain) /
[MDN this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this) /
[MDN class](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes) /
[node error docs](https://nodejs.org/dist/latest-v6.x/docs/api/errors.html) /
