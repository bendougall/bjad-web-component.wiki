## Creating BJADWebRequest objects
There are two options for building the request objects for the BJAD Web Component to use. Both options are outlined below.

### Creating the request from property files.
Using the bjad.web.properties.EnhancedPropertyHelper class (Full Details: https://github.com/bendougall/bjad-web-component/wiki/Enhanced-Property-Helper), you can create BJADWebRequest beans from properties and/or property files.
The following properties are looked for when this option is used:
- URL = The url to call
- HTTPMethod = The HTTP method to call against the remote web server. Must match one of the options in bjad.web.HTTPMethodType
- LoggerName = The name of the logger the component will be using to log its information
- ObjectToJSONProvider = the implementation of bjad.web.provider.ObjectToJSONProvider to use that will provide the request with a customized GSON implementation
- SSLContextProvider = the implementation of bjad.web.provider.SSLContextProvider to use that will provide the request with a customized SSL Context to use to call secured web resources
- CharacterSet = The character set to use when building the String from the web operation's response
- ConnectionTimeout = The number of milliseconds that need to elapse when attempting to connect to the web operation before causing a timeout exception
- ReadTimeout = The number of milliseconds that need to elapse after the connection has been made before causing a timeout exception.

See full information about each parameter on the [Usage: BJADWebRequest Parameters](https://github.com/bendougall/bjad-web-component/wiki/Usage:-BJADWebRequest-parameters) page.


Within these properties, the property files call refer to additional property files within the file system or the classpath. Add the following properties to load additional resources (keep the numbering unqiue)
AdditionalPropertyFile.1 = classpath:(class path file path to load)
AdditionalPropertyFile.2 = file:(relative file path to the current working directory, or full file path to somewhere on the file system)

Properties in these files can also refer to other properties within the loaded resources. 

#### Example of using multiple property files to build a request to get a specific Person bean from an API
Parent.properties
```properties
BaseURL = http://localhost:52526/person
CharacterSet = UTF-8
ConnectionTimeout = 5000
ReadTimeout = 5000
```
GetPerson.properties
```properties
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

### Manually
By standard object instantiation and using the getters and setters within the object. Each of the parameters for the request are defined [Usage: BJADWebRequest Parameters](https://github.com/bendougall/bjad-web-component/wiki/Usage:-BJADWebRequest-parameters)