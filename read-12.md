## OAuth
 serves as a way to give users the ability to grant application access to services, without giving the application their password. it's work as series of handshakes by asking the user to login to some remote server  then it's will start the authorization process by this steps :
1-the app ask the user to login 
2- the user agree 
3- and the server start connect the app with one time use (Code)then
 4- the app CB exchange the (code ) to (token)

there is something call
 ### Access Code
 that you can make it  you need to provide an <a> tag that will take them to the service’s authorization page.

### access token 
Once you have this code, you can exchange it for an access token by making a POST request to the authorization server 
