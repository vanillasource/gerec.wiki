There is an `AcceptMediaType` specifically designed for long-pull requests, getting real-time events from a server. This involves making a request to a server which never terminates by design, and receives real-time events (objects) from the server. This type is called `LineBasedCollectionAcceptType<T>`.

This type assumes that:
 * The server sends one object in one line (representations newline terminated)
 * The server might send empty lines for keep-alive
 * The request should not terminate, events will be read until explicitly terminated by server or client

The event stream might look like this:

```
{"cpu": "45%", "memory":"100M"}

                          <-- arbitrary newlines for keep-alive
{"cpu": "10%", "memory":"110M"}
{"cpu": "0%", "memory":"120M"}

{"cpu": "99%", "memory":"130M"}
```
To process such an event stream, first an `AcceptMediaType` has to exist for a single item. For the above, that might look like this:

```java
public class MachineStats {
   private Percentage cpu;
   private Size memory;
   
   ...ctor, getters, setters...
}
```

To create a *Jackson* based media-type for this protocol class:

```java
AcceptMediaType<MachineStats> MACHINE_STATS_TYPE = new JacksonMediaType<>(MachineStats.class, "application/vnd.company.machinestats-v1+json");
```

If that all is given, the code to make the long-pull can be implemented like this:

```java
eventsReference.get(
   new LineBasedCollectionAcceptType<>(
      mediaType("application/vnd.company.machinestatsstream-v1"),
      MACHINE_STATS_TYPE,
      stat -> System.out.println("New stat received: "+stat)
   ));
```

This call will never return as long as events are successfully processed, and the server does not terminate the connection. The trick is that the media type will continuously read the server response, and for all complete items (lines) will call the `Consumer` passed as a lambda expression in the above example. It is basically a *callback* defined, which will be called immediately when a new item is parsed from the server.