# Bearer Authorization
### Bearer tokens
Bearer tokens are encoded JSON objects that contain enough information for the server to assert. Any client request presenting a valid token must prove they come from a client where they were authenticated using OAuth or Basic

### What is JSON Web Token?
JSON web token is a standard way to create used to create access tokens for an application.

#### How it works:  
The server generates a token that certifies the user identity, and sends it to the client. The client will send the token back to the server for every request, so that the server knows that the request is coming back from a particular identity or source. 
