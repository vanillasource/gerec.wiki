Gerec, the generic REST HTTP Client
===================================

This is a short tutorial on how to get started with Gerec, writing
your custom RESTful HTTP Client for your server side resources.

### Concepts

The concepts of Gerec are pretty much coupled with HTTP. The main model element
is the `ResourceReference`, which represents a reference to a remote resource. It contains
all the usual HTTP methods (GET, POST, PUT, DELETE, HEAD, OPTIONS), and is implemented by
keeping a URI to the remote resource.

`ResourceReference`s are serializable objects, suitable for storage, or sharing between JVMs.

When using a HTTP method through a `ResourceReference` which can have a content or response body,
a `MediaType` has to be specified. These come in two separate forms, `AcceptMediaType`s specify
types that can be parsed from a response, and `ContentMediaType`s that can be sent to a
server. A `MediaType` is both an `AcceptMediaType` and a `ContentMediaType`.

After any method is called, there is a `Response` object returned, which contains meta-information
about the response from server. Most methods however also contain a typed body, this is represented
by the `ContentResponse<T>`, where `T` is the type defined by the given `AcceptMediaType`.

### Intended usage

Unlike pure HTTP clients, the `ResourceReference` objects are not supposed to be created by
the user, but by following links in the returned content. The only exception is the very first
reference, which is usually created out of a configured or hard-coded bookmark to some point
(usually the root) of the web of resources.

There is also no way to directly add HTTP parameters or headers for a specific request, as this would imply some out-of-band knowledge which REST clients should not have. The implementation should exclusively rely on the `MediaType`s used, which of course can define additional headers if needed, and can define how to add parameters to some requests.

### Initialization with Apache HttpClient

As described above, the very first `ResourceReference` has to be instantiated manually. This is the only time such an object is created explicitly by the user, all others should be created by following links in the returned contents.

This is an example code to create the initial reference with Apache HttpClient backend:

```java
CloseableHttpAsyncClient httpClient = HttpAsyncClients.createDefault();
AsyncResourceReference rootReference =
   new AsyncHttpClientResourceReference(
      new AsyncApacheHttpClient(httpClient), 
      URI.create("http://api.company.com/"));
```
The `HttpAsyncClient` from Apache can be configured according to the requirements of the client. Caching should be usually added, cookie management, authentication management, etc. See [Apache HttpAsyncClient](https://hc.apache.org/httpcomponents-asyncclient-dev/) documentation for more details.

Note, that the very first `ResourceReference` is actually an asynchronous one. This is because of the asynchronous-first design, which means that all operations are asynchronous under the hood. This fact can be hidden however, by converting the asynchronous reference to a synchronous one:

```java
ResourceReference syncRootReference = rootReference.sync();
```

Usually the `HttpAsyncClient` from Apache can not be serialized, which makes the whole reference non-serializable. Either the passed object must be turned serializable, which some dependency injection libraries do by creating a serializable wrapper transparently, or there is another constructor of the `AsyncApacheHttpClient` which takes a `Supplier<HttpAsyncClient>`, which enables an indirection to produce a serializable `Supplier` object.

The second argument to the `AsyncHttpClientResourceReference` is the actual initial URI.

### Design of a Client

The design of the client should follow normal API design principles. The interface should be designed to hide the fact, that the functionality is implemented through accessing remote RESTful HTTP resources.

Let's consider a simple service to switch a remote virtual server (or docker image, etc.) on and off. An interface for such a function would maybe look like this:

```java
public interface Appliance {
   void on();

   void off();

   boolean isOn();

   default boolean isOff() {
      return !isOn();
   }
}
```

Let's also assume, that there is a `MediaType` defined (see relevant chapter on how to do that) for a state of an appliance that maps to the following object:

```java
public enum PowerState {
   ON, OFF;
}
```

Then the appliance could be implemented this way:

```java
public class RestAppliance implements Appliance {
   private ResourceReference applianceReference;

   public RestAppliance(ResourceReference applianceReference) {
      this.applianceReference = applianceReference;
   }

   @Override
   public void on() {
      applianceReference.put(POWERSTATE_TYPE, PowerState.ON);
   }

   @Override
   public void off() {
      applianceReference.put(POWERSTATE_TYPE, PowerState.OFF);
   }

   @Override
   public boolean isOn() {
      return applianceReference.get(POWERSTATE_TYPE).getContent() == PowerState.ON;
   }
}
```

The first thing to notice, that there is no instantiation of the `ResourceReference`. This is intentional, as the service itself could be created by following links from another client. All implementations *should* get their required `ResourceReference` as constructor parameters.

The `isOn()` method always makes a request to determine whether the appliance is on. This is also a best practice. Remember, that the server, if implemented correctly will include cache control information into the responses, which the HttpClient can interpret. In effect the HttpClient will probably cache the responses, so there won't be always a physical request to the server made. When calling `on()` or `off()` the cache will automatically invalidate any respones it may have cached, so the next response from `isOn()` will be consistent.

While this example might be trivial, more complex clients should still share the same basic design.

### Reflection based types with Jackson

Instead of manually implementing `MediaType`s, there is an integration available to [Jackson](https://github.com/FasterXML/jackson), the reflection-based JSON generating and parsing library.

To use it, it is assumed that anemic protocol objects will be created to be used as protocol definitions. These objects *should not* be re-used as model objects, and should be clearly separated.

A person protocol object might look like this:

```java
public class Person {
   private String name;
   private int age;
   private ResourceReference spouse;

   ...ctor, getters, setters...
}
```

Notice, that the protocol object can contain `ResourceReference` objects as fields. These will be automatically generated as URI values, and will be parsed as URI values as well.

To create a `MediaType` for this person protocol class:

```java
new JacksonMediaType<>(Person.class, "application/vnd.company.person-v1+json");
```

That's it! This will generate and parse this json message:

```json
{
   "name": "John",
   "age": "39",
   "spouse": { "href": "/jane" }
}
```

### Where to go from here

Please read the other topics in this Wiki, or ask questions on StackOverflow. You can also create issues here if you encounter problems!