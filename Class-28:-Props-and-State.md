# Props and State

## setState()
* React components with state render UI based on that state, when the state of components changes, so does the component UI.
* setState() is the only legitimate way to update state after the initial state setup
* The reconciliation process is the way React updates the DOM, by making changes to the component based on the change in state
* When the request to setState() is triggered, React creates a new tree containing the reactive elements in the component (along with the updated state)
* This tree is used to figure out how the Search component’s UI should change in response to the state change by comparing it with the elements of the previous tree
* React knows which changes to implement and will only update the parts of the DOM where necessary

## Handling Events
* React events are named using camelCase
* With JSX you pass a function as the event handler, rather than a string
* You cannot return false to prevent default behavior in React
     * You must call preventDefault explicitly `e.preventDefault();`
* In JavaScript, class methods are not bound by default
     * If you forget to bind this.handleClick and pass it to onClick, this will be undefined when the function is actually called