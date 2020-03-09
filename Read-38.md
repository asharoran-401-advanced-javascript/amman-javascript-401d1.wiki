## Thunking for Data…
Using Redux actions to connect to remote APIs via Thunk Middleware

Normally, action generators return a function, like this:

But often, you’ll need your actions to do some asynchronous action before you dispatch it to the reducer. For example, you may need to get something from a remote api.

In this case, we want to set it up like this, where the action you dispatch from your React App returns a function, not an actual action object, which is what Redux expects and requires
 it gets invoked with the store’s dispatch() and getState() methods.