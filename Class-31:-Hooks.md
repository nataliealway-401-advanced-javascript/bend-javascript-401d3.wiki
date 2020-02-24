# Hooks API
* Let you use state and other React features without writing a class
   * useState is a Hook, we call it inside a function component to add some local state to it

* useState returns a pair: the current state value and a function that lets you update it
* The only argument to useState is the initial state

## Declaring multiple state variables

`function ExampleWithManyStates() {` <br>
 `// Declare multiple state variables!` <br>
 `const [age, setAge] = useState(42);` <br>
 `const [fruit, setFruit] = useState('banana');` <br>
 `const [todos, setTodos] = useState([{ text: 'Learn Hooks' }]);` <br>
 `// ...` <br>
 `}`
* Hooks are functions that let you “hook into” React state and lifecycle features from function components

* Only call Hooks at the top level. Don’t call Hooks inside loops, conditions, or nested functions

* Only call Hooks from React function components