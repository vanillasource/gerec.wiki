An important feature of HTTP is that servers can retain some form of control over their data, even after they are sent to the clients, through possible intermediary caches. This control specifies whether, when and how long responses might be cached. Since the server controls the data, it makes sense for the server to know how long it can be cached without losing its validity for example.

However, sometimes the clients have access to some knowledge which suggests or requires that the cache be controlled from the client side. Examples include:
 * Client that modifies some resource and wants to immediately check another resource's state that is probably dependent on this change would want to disallow caching on the latter request
 * Client that "only" displays some data might allow for longer caching, possibly expired documents
 * Client that don't want to generate load on the server might specify that *only* cached responses are acceptable

These functionalities are available from the `CacheControl` class, with following methods:
* `maxAge(seconds)`: Specifies that the client is unwilling to accept a response that has an 'age' of more than the given amount. Age is the amount of time from when a response was generated to now.
* `maxStale(seconds)`: Specifies that the client is willing to accept a response which is stale, but only the given seconds at most. A stale response is one that exceeded its server provided caching time.
* `minFresh(seconds)`: Specifies that the client is only willing to accept a response that is still fresh for the given amount of seconds.
* `noCache()`: Specifies that the client is only willing to accept validated responses. That is, either straight from the server, or if the responding cache first validates with the server.
* `noStore()`: Specifies that request and response should not be stored by intermediate caches. Has no effect if response is already cached.
* `onlyIfCached()`: Specifies that the client is only interested in cached responses. The request will fail if there is no cached response.

To use one of these controls, a request might look like this:

```java
import static com.vanillasource.gerec.http.CacheControl.*;

...
Person person = personReference.get(PERSON_TYPE, maxAge(10)).getContent();
```

Multiple controls can be combined, even with conditions (see [[Optimistic locking]]):

```java
Person person = personReference.get(PERSON_TYPE, maxAge(10).and(maxStale(10))).getContent();
```

Which in this case means that the client is willing to accept responses that are at most 10 seconds old, even if they are stale (the server did not intend for it to be cached for example).