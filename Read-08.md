I read bout 👍 
## Routing : it's the endpoint of URL , it's the address of client sent request and the server send response  to the client .
 ### route method :
it's one of http methods that we can use it when we have same  express class .
 ### Route paths,
 in combination with a request method, define the endpoints at which requests can be made. Route paths can be strings/string patterns/ or regular expressions.
### Route parameters 
are named URL segments that are used to capture the values specified at their position in the URL. The captured values are populated in the req.params object, with the name of the route parameter specified in the path as their respective keys.
### Response methods
The methods on the response object (res) in the following table can send a response to the client, and terminate the request-response cycle. If none of these methods are called from a route handler, the client request will be left hanging.

### app.route()
You can create chainable route handlers for a route path by using app.route(). Because the path is specified at a single location, creating modular routes is helpful, as is reducing redundancy and typos.

### express.Router
Use the express.Router class to create modular, mountable route handlers. A Router instance is a complete middleware and routing system; for this reason, it is often referred to as a “mini-app”.