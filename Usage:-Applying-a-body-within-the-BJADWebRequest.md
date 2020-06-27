# Usage: Applying a body within the BJADWebRequest

The additional parameter to the performWebCall function is for body options to send to the web server when performing operations. 
The parameter is for an instance of one of the AbstractBodyModel implementations, which include:

## ObjectJSONStringBody
Sets the object the JSON Object Mapper implementation will use to make into a JSON string, and optionally, both the character set the string will be set to and the GSON implementation to use to convert the object to a JSON string.
### Constructors
- Empty: No Object, UTF-8 Encoding, Request's JSON Object Mapper
- Object: The object to convert to JSON, UTF-8 Encoding, Request's JSON Object Mapper
- Object, String: The object to convert, the encoding to use, the Request's JSON Object Mapper
- Object, ObjectMapper: The object to convert, UTF-8 Encoding, the object mapper to use
- Object, String, ObjectMapper: The object to convert, the encoding to use, the object mapper to use

## StringBody
Sets the string to send, and optionally, the character set for the string being sent
### Constructors
- Empty: Blank String, UTF-8 Encoding
- String: String to send, UTF-8 Encoding
- String, String: String to send, the encoding to use

## FormEncodedBody
Sets the body to a URL form encoded string, optionally setting the character to use for the string. _Collection_ type represents an iterable list of `org.apache.http.NameValuePair` or a Map<String, String>. 

Use `addValue(String, String)` to add values to the body after the constructor is called
### Constructors
- Empty: No collection, UTF-8 Encoding
- String: No collection, the encoding to use
- _Collection_: Collection of values to set, UTF-8 Encoding
- _Collection_, String: Collection of values to set, the encoding to use

## FileUploadBody<_Content_>
Sets the body to the byte[] to send, via the byte[] itself, the file to convert, or the input stream to parse and send. Optionally, the content type of the _Content_ can be set. _Content_ type can be a `byte[]`, a `java.io.File` object, or a `java.io.InputStream`.
### Constructors
- _Content_: The content to send
- _Content_, `bjad.web.MediaType`: The content type to apply to the body

# Example
```java
BJADWebRequest req = new BJADWebRequest();
req.setUrl("http://localhost:52525/person");
req.setMethod(HTTPMethodType.POST);

Person p = new Person("FirstName", "LastName");

BJADWebComponent component = new BJADWebComponent();
component.setRequest(req);

BJADWebResponse<Person> response = component.performWebCall(Person.class, new ObjectJSONStringBody(p));
Person addedPerson = response.getData(); // This person object would have the ID property set
System.out.println("Person Added, ID generated = " + addedPerson.getId());
```