# Usage: Executing the call to the Web Server

Once the request is created, and the optional body content is created, the Component will trigger the call to the web server by calling one of following performWebCall methods.

##### Class parameter
The return type that will be found in the BJADWebResponse's getData() function. If the class is byte[].class, no string conversions are done and if the class type is String.class, the object mapper is not used once the string is returned.

### performWebCall(Class)
Operation not requiring a body in the send to the server.
### performWebCall(Class, AbstractBodyModel)
Send with one of the [body types defined within the library](https://github.com/bendougall/bjad-web-component/wiki/Usage:-Applying-a-body-within-the-BJADWebRequest)
### performWebCall(Class, HttpEntity)
Send with one of the body types defined within the HTTP Client library. Only use this option if the body type options within the library do not satisfy the needs of your use of the component.

## BJADWebResponse<T>
The response bean from the component. <T> is the data type the getData() function will return. 
#### getData()
Returns the data from the operation, can be null
#### getStatusCode()
Returns the http status code from the operation (aka 200 for good, 401 for unauthorized, etc...)
#### isGoodResponse()
Returns true if the status code is between 200 and 299
#### getHeaders()
Returns the list of headers returned by the web server after the operation
#### getDuration()
The number of milliseconds elapsed between connecting to the server and waiting for its response