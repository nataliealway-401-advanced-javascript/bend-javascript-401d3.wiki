# Async
In Javascript, asynchronous programming helps us to be able to carry out multiple tasks at the same time. Javascript by itself runs from the beginning of the script until the end, and will not move on to the next line of code until the current line of code is first executed. This is fine for simple applications, but this becomes a problem when we need to bring in a large file and we don't want the rest of the program to freeze until the file is downloaded. This can happen when downloading files, when sending files, when going to retrieve information to be used in the current session. It's most common with API calls. If we set a variable equal to the data received from an API, we can't move on in the program and use that value until we've received it from API server. If it weren't for asynchronous functionality in Javascript, this kind of multi tasking wouldn't be possible.
<br>
We used to handle this with callbacks, but that runs into the problem of callback "hell", in which callback are nested inside callback, which are nested inside MORE callbacks. Thats a debugging nightmare . Now we can use Promises in JS. 
### Promises 
Promises are naturally asynchronous in nature, and provide us the tools we need to be able to seamlessly handle asynchronous tasks in JS without crashing or freezing the rest of the program while we wait to retrieve the necessary data. And because this is a feature built specifically for that purpose (as opposed to callbacks, which are more of a duct tape solution), we avoid the problem of callback hell and we gain some ease when it comes to troubleshooting.

# Additional Resources
### [Videos]
[what the heck is the event loop anyway](https://www.youtube.com/watch?v=8aGhZQkoFbQ)
### Bookmarks
[fs module docs](https://nodejs.org/dist/latest-v6.x/docs/api/fs.html) /
[error first callbacks](http://fredkschott.com/post/2014/03/understanding-error-first-callbacks-in-node-js/) /
[mdn - promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) /
[mdn - async/await](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function) /
[understanding jest mocks](https://medium.com/@rickhanlonii/understanding-jest-mocks-f0046c68e53c) /
[Mock Functions](https://jestjs.io/docs/en/mock-functions) /
[Manual Mocking](https://jestjs.io/docs/en/manual-mocks) /