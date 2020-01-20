# Basic Auth
Basic access authentication is a method for an HTTP user agent (e.g. a web browser) to provide a user name and password when making a request
### Server side
* When the server wants the user agent to authenticate itself towards the server, the server must respond appropriately to unauthenticated requests
* To unauthenticated requests, the server should return a response whose header contains a HTTP 401 Unauthorized status
### Client side
* When the user agent wants to send authentication credentials to the server, it may use the Authorization field
URL encoding
* A client may avoid a login prompt when accessing a basic access authentication by prepending username:password@ to the hostname in the URL
## Intro to JSON Web Token
* JSON Web Token (JWT) is an open standard that defines a compact and self-contained way for securely transmitting information between parties as a JSON object
* This information can be verified and trusted because it is digitally signed. Signed tokens can verify the integrity of the claims contained within it, and Encrypted tokens hide those claims from other parties
