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


## Creating the request
There are two options for building the request objects for the BJAD Web Component to use. 
### Manually
By standard object instantiation and using the getters and setters within the object.

### Creating the request from property files.
Using the bjad.web.properties.EnhancedPropertyHelper class, you can create BJADWebRequest beans from properties and/or property files.
The following properties are looked for when this option is used:
- URL = The url to call
- HTTPMethod = The HTTP method to call against the remote web server. Must match one of the options in bjad.web.HTTPMethodType
- ObjectToJSONProvider = the implementation of bjad.web.provider.ObjectToJSONProvider to use that will provide the request with a customized GSON implementation
- SSLContextProvider = the implementation of bjad.web.provider.SSLContextProvider to use that will provide the request with a customized SSL Context to use to call secured web resources
- CharacterSet = The character set to use when building the String from the web operation's response
- ConnectionTimeout = The number of milliseconds that need to elapse when attempting to connect to the web operation before causing a timeout exception
- ReadTimeout = The number of milliseconds that need to elapse after the connection has been made before causing a timeout exception.

Within these properties, the property files call refer to additional property files within the file system or the classpath. Add the following properties to load additional resources (keep the numbering unqiue)
AdditionalPropertyFile.1 = classpath:(class path file path to load)
AdditionalPropertyFile.2 = file:(relative file path to the current working directory, or full file path to somewhere on the file system)

Properties in these files can also refer to other properties within the loaded resources. 

#### Example of using multiple property files to build a request to get a specific Person bean from an API
Parent.properties
```
BaseURL = http://localhost:52526/person
CharacterSet = UTF-8
ConnectionTimeout = 5000
ReadTimeout = 5000
```
GetPerson.properties
```
AdditionalPropertyFile.1 = classpath:Parent.properties

URL = ${BaseURL}/${person.id}
HTTPMethod = GET
```

And the following code could be used to build the request with the URL set to http://localhost:52526/person/1234
```java
Properties p = new Properties();
p.put("person.id", "1234");
props = new EnhancedPropertyHelper();
props.loadProperties(p);
props.loadPropertiesFromClasspathFile("WebProps/GetPerson.properties");
 
BJADWebRequest req = BJADWebRequestFactory.createRequest(props);
```
