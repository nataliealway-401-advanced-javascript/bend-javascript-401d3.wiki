# Redux Thunk
Redux Thunk is a middleware that lets you call action creators that return a function instead of an action object. That function receives the store’s dispatch method, which is then used to dispatch regular synchronous actions inside the body of the function once the asynchronous operations have completed.
### Easy to get started:
`npm install redux-thunk` <br>
Then require it in your application: <br>
`import thunk from 'redux-thunk;`

# React Suspense
* React suspense aims to help with handling async operations respectively in regard to CPU power and data fetching
* It allows you to defer rendering part of your application tree until some condition is met 
   * example: data from an endpoint or a resource is loaded