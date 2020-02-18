# Testing with React
* **Snapshots** - Make assertions on the exact rendered markup (with content) at any state of the application.
* **Render Testing** - Similar to snapshots, but allows for jQuery-like inspection of the virtual DOM tree
* **Shallow Testing** - Executes and renders the called/container component, but does not compose children.
* **Mounting - Executes** the full component and children. Allows for inspection of rendered Virtual DOM as well as the current state

# Deploying a React App
When creating a React application, you are given node service to create a live website that refreshes as you write code. However, this is not an actual live website for outsiders to visit, you still need to deploying your website . <br>
_React is an index.html file that uses Javascript to render components in the browser. The node server is only there to aid in the development process._

## Don't know where to deploy?
* GitHub Pages

* AWS (s3)

* AWS Amplify

* Netlify

* Deploying to an “old school” host, such as godaddy.com