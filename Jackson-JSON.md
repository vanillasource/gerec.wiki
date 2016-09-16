Media-types can be created easily based on the Jackson base media-type. This reflection based serializer/deserializer requires no additional work to define fields or mapping, and works out-of-the-box, if the server fulfils a few assumptions:

 * Representation can be meaningfully mapped to Java objects
 * Links in the representation are of form: `<fieldname>: { "href": "<uri>" }`

For example a representation of a *person* might look like this:

```json
{
  "name": "John",
  "age": 43,
  "spouse": { "href": "/jane" }
}
```

To create a proper media-type for this representation, first a protocol object needs to be created. This protocol object will be mostly [anemic](http://www.martinfowler.com/bliki/AnemicDomainModel.html), and should *not* be used as a domain model, only for the media-type specification. The object for the above format would look like this:

```java
public class Person {
   private String name;
   private int age;
   private ResourceReference spouse;

   ...ctor, getters, setters...
}
```

Notice, that the link can be mapped to a `ResourceReference` object. The produced reference will be generated out of the reference that produced this response, that means all the settings will be preserved. If the originating reference was constructed with an Apache HttpClient, the same HttpClient will be used to construct the linked reference. It will see the same cookies, use the same cache, etc.

To generate the actual media-type, suitable for both content and accept types is created this way:

```java
MediaType<Person> personMediaType = new JacksonMediaType<>(Person.class, "application/vnd.company.person-v1+json");
```
