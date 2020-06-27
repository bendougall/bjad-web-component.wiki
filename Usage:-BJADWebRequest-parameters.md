# Usage - Understanding and Building the request object
## Understanding the request object's options
The following section outlines the parameters within the `BJADWebRequest` object and its effect on the `BJADWebComponent`.
#### LoggerName 
The name of the logger to load from the commons-logging factory to use within the component. Default value is _bjad.web.BJADWebComponent_.
#### URL
The URL the web component will call during the `performWebCall `method of the component.
#### Headers
The mapping of strings that represent the names of the headers, and the strings that represent those headers' values.
#### Method
The HTTP Method type the call to the web server will perform (ie. GET, POST, PUT...). The full list of options is available within the `bjad.web.HTTPMethodType` enumeration.
#### ConnectionTimeout / ReadTimeout
The number of milliseconds needed before the connection to the web server times out or the milliseconds needed to elapse while waiting for the web server to respond. Default is 15000 (15 seconds) for both.
#### SSLContext
The SSL context the component will use when dealing with HTTPS resources. By leaving the property null, the component will build its own SSL Context using `javax.net.ssl.SSLContext.getDefault()`.
#### JSONObjectMapper 
The object mapper instance to use when converting data between JSON Strings and Objects, and vice versa. By leaving this property null, the component will build its own Object Mapper with the DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES option set to false.
#### CharacterSetForResponse
The character set to use when converting the data returned from the web server to a string, including the JSON string used to create the return object. By default, no character set will be used to create a [JSON] String returned by the web server.



