## Enhanced Property Helper
The enhanced property helper allows for properties to be loaded from a Classpath file, a file within the file system, or property objects programmically created within the java code. 

The helper will log to the log stated in the constructor, or the "bjad.web.properties.EnhancedPropertyHelper" logger if the logger name is blank or null.

### Loading initial properties
You can load properties using the following methods:
- loadProperties(InputStream) - from a java.io.InputStream representing a property file
- loadProperties(File) - From a file on the file system 
- loadProperties(Properties) - From a previously constructed property object
- loadPropertiesFromClasspathFile(String) - Loads from a property file in the class path using the path given to the method

### Loading additional properties during the manual load of properties
When loading properties into the helper, the property files can refer to additional property files within the file system or the classpath. Add the following properties to load additional resources (keep the numbering unique)
- AdditionalPropertyFile.1 = classpath:(class path file path to load)
- AdditionalPropertyFile.2 = file:(relative file path to the current working directory, or full file path to somewhere on the file system)

### Referencing other properties within a property value
Property values (outside of the AdditionalPropertyFile.# properties) can refer to Environment Variables, JVM properties, and other properties contained in the helper. The following options are available to use within property values being loaded:
- ${env.ci.[environment variable]} : Environment variable, case insensitive
- ${env.[environment variable]} : Environment variable, case sensitive
- ${jvm.ci.[jvm property name]} : JVM system property, case insensitive
- ${jvm.[jvm property name]} : JVM system property, case sensitive
- ${ci.[propertyName]} : Property in the collection, case insensitive
- ${[propertyName]} : Property in the collection, case sensitive

## Example of using multiple property files to build a request to get a specific Person bean from an API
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

Loading the properties using properties within the java code from the classpath, which loads will load the additional property file from the classpath.
```java
Properties p = new Properties();
p.put("person.id", "1234");
props = new EnhancedPropertyHelper();
props.loadProperties(p);
props.loadPropertiesFromClasspathFile("WebProps/GetPerson.properties");
``` 