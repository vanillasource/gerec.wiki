Gerec, the generic REST HTTP Client
===================================

This is a short tutorial on how to get started with Gerec, writing
your custom RESTful HTTP Client for your server side resources.

### Concepts

The concepts of Gerec are pretty much coupled with HTTP. The main model element
is the `ResourceReference`, which represents a reference to a remote resource. It contains
all the usual HTTP methods (GET, POST, PUT, DELETE, HEAD, OPTIONS), and is implemented by
keeping a URI to the remote resource.

When using a HTTP method through a `ResourceReference` which can have a content or response body,
a `MediaType` has to be specified. These come in two separate forms, `AcceptMediaType`s specify
types that can be parsed from a response, and `ContentMediaType`s that can be sent to a
server. A `MediaType` is both an `AcceptMediaType` and a `ContentMediaType`.

All methods in a `ResourceReference` are asynchronous and return a `CompletableFuture` object.
Based on the content of this future object, methods can be grouped into three categories:

1. Methods that return the response body. For example `CompletableFuture<T> get(AcceptMediaType<T> type)`,
and similarly `post()`, `put()`, `delete()`.

2. Methods that return `Response` or `ContentResponse`. For example 
`CompletableFuture<ContentResponse<T>> getResponse(AcceptMediaType<T> type)`, and similarly
`postResponse()`, `putResponse(), `deleteResponse()`, `headResponse()`, `optionsResponse()`.

3. Methods that return a `Request`, and intermediate step that can be either suspended
or sent to the server. For example `Request prepareGet()`, and similarly
`preparePost()`, `preparePut()`, `prepareDelete()`, `prepareHead()`, `prepareOptions()`.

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
ResourceReference rootReference =
   new HttpClientResourceReference(
      new AsyncApacheHttpClient(httpClient), 
      URI.create("http://api.company.com/"));
```
The `HttpAsyncClient` from Apache can be configured according to the requirements of the client. Caching should be usually added, cookie management, authentication management, etc. See [Apache HttpAsyncClient](https://hc.apache.org/httpcomponents-asyncclient-dev/) documentation for more details.

Usually the `HttpAsyncClient` from Apache can not be serialized, which makes the whole reference non-serializable. Either the passed object must be turned serializable, which some dependency injection libraries do by creating a serializable wrapper transparently, or there is another constructor of the `AsyncApacheHttpClient` which takes a `Supplier<HttpAsyncClient>`, which enables an indirection to produce a serializable `Supplier` object.

The second argument to the `HttpClientResourceReference` is the actual initial URI.

### Design of a Client

The design of the client should follow normal API design principles. The interface should be designed to hide the fact, that the functionality is implemented through accessing remote RESTful HTTP resources.

Let's consider a simple service to switch a remote appliance (a virtual server or a docker image, etc.) on and off. An interface for such a function would maybe look like this:

```java
public interface Appliance {
   Appliance on();

   Appliance off();

   boolean isOn();

   default boolean isOff() {
      return !isOn();
   }
}
```
This object is written in an immutable style, where the mutating operations return a new version of the object itself. It
is a bit safer and easier to do it this way, but mutable objects can also work if needed.
Then the appliance could be implemented through REST this way:

```java
public final class RestAppliance implements Appliance {
   private final boolean on;
   private final Form onForm;
   private final Form offForm;

   public RestAppliance(boolean on, Form onForm, Form offForm) {
      this.on = on;
      this.onForm = onForm;
      this.offForm = offForm;
   }

   @Override
   public Appliance on() {
      return onForm
         .submit(Appliance.TYPE)
         .join();
   }

   @Override
   public Appliance off() {
      return offForm
         .submit(Appliance.TYPE)
         .join();
   }

   @Override
   public boolean isOn() {
      return on;
   }
}
```

The REST style implies that clients choose server provided options to execute functionality against it. Just as in normal
HTML web-applications this is done through *Forms*. The REST Appliance is therefore created with the current state
(whether it's on) and the two forms necessary to switch it to a certain state.

Note, that there are no URIs, paths, or path templates that are hardcoded in this object.

The only things missing is the definition of `Appliance.TYPE`. While it is perfectly possible to
manually define how a message is to be parsed, for this simple example an automatic, reflection-based
library like Jackson is good enough. See below.

### Reflection based types with Jackson

Instead of manually implementing `MediaType`s, there is an integration available to [Jackson](https://github.com/FasterXML/jackson), the reflection-based JSON generating and parsing library.

Using it is for the example above it is as easy as:

```java
public static final MediaType<RestAppliance> TYPE =
   new JacksonMediaType<>(RestAppliance.class, "application/vnd.company.appliance-v1+json");
```

Notice, that the protocol object can contain `Form` objects, as well as `AsyncForm`, `ResourceReference` or `AsyncResourceReference` objects as fields. These will be automatically generated as URI values, and will be parsed as URI values as well.

That's it! This will parse this json message:

```json
{
   "on": "true",
   "onForm": { "href": "/appliance/123/on", "method": "post" },
   "offForm": { "href": "/appliance/123/off", "method": "post" }
}
```

### Where to go from here

Please read the other topics in this Wiki, or ask questions on StackOverflow. You can also create issues here if you encounter problems!