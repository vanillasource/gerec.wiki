It is possible to "suspend" an arbitrary requests with all its data and resume / execute it
at a later point in time. As the "suspended" request is in the form of a byte array, it is
possible to persist, serialize or transfer the call without any additional dependencies.

## Suspending a Reference call

To suspend a call to an `AsyncResourceReference`, use the following code:

```java
byte[] suspendedCall = reference.suspend(ref -> ref.get(Person.TYPE));
```

This will suspend the `GET` request that will get a `Person` representation from the server. The
resulting byte array is completely independent of its environment and can be persisted to database
to be retrieved at a later time, or transferred to a different JVM, etc.

To resume and execute the suspended call a working reference is needed.

```java
Person person = reference.execute(suspendedCall, Person.TYPE).join().getContent();
```

Note, that the `Person.TYPE` is needed again to be able to read the response correctly from the server.

Suspending a call takes the whole request into account, with all headers like cache-control ones or custom headers, and even
the content if there is one.

## Suspending a Form

Submitting forms can also be suspended, since those also translate to an HTTP request. To suspend a form use:

```java
byte[] suspendedCall = form
   .put("newName", "Jack")
   .suspend(Person.TYPE);
```

This suspends the form with all the information already filled out. Executing the suspended call is effectively equal to the
request that would be generated with calling `submit()` here instead of `suspend()`.

Executing the suspended form is the same as executing direct HTTP methods. It is done using an arbitrary reference:

```java
Person person = reference.execute(suspendedCall, Person.TYPE).join().getContent();
```

This executing submits the suspended form above.