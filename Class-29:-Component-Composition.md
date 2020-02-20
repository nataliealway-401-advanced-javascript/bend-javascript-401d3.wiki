## Composition vs Inheritance
Facebook hasn't found any use cases where inheritance would be better in the case of creating a inheritance hierarchy of components 
* Props and composition give you the flexibility you need to customize a component’s look and behavior in an explicit and safe way. 
   * Components may accept arbitrary props, including primitive values, React elements, or functions.


## What does this.props.children do?
It is used to display whatever you include between the opening and closing tags when invoking a component.

### Example :
Here’s an example of a stateless function that is used to create a component, since this is a stateless function, there is no ‘this’ keyword so just use props.children.

`const Picture = (props) => { return ( <div> <img src={props.src}/> {props.children} </div> ) }`
