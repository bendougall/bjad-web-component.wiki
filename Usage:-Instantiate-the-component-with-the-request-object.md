# Usage: Instantiate the component with the request object by 

The `bjad.web.BJADWebComponent` can be created with or without the request object as a constructor argument. 
The request object can also be set via the setRequest(BJADWebRequest) method in `bjad.web.BJADWebComponent`.

### Example
This example show the request created from the Property Helper, and request modified and re-used for a second call

#### Parent.properties
```properties
BaseURL = http://localhost:52526/person
CharacterSet = UTF-8
ConnectionTimeout = 5000
ReadTimeout = 5000
```
#### GetPerson.properties
```properties
AdditionalPropertyFile.1 = classpath:Parent.properties

URL = ${BaseURL}/${person.id}
HTTPMethod = GET
```

#### Java Code:
```java
final String ID_PROPERTY = "person.id";
Properties p = new Properties();
p.put(ID_PROPERTY, "1234");
props = new EnhancedPropertyHelper();
props.loadProperties(p);
props.loadPropertiesFromClasspathFile("WebProps/GetPerson.properties");

// Create the request using the property helper defined above.
BJADWebRequest req = BJADWebRequestFactory.createRequest(props);
// Create the component with the request.
BJADWebComponent component = new BJADWebComponent(req);
// Get the person object.
BJADWebResponse<Person> response = component.performWebCall(Person.class);

// Get another person may changing the person ID in the existing request object.
req.setUrl(req.getUrl().replace(p.getProperty(ID_PROPERTY), "4321");
// Get the second person.
response = component.performWebCall(Person.class);
```