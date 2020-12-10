Optimistic locking is the mechanism by which parallel/conflicting modifications on the server can be prevented, even in a distributed, stateless environment such as HTTP.

Assuming the following workflow in a client:
 1. Get data from server
 2. Modify the data
 3. Send data back to server

If there was another parallel modification during step 2., step 3. might send inconsistent/wrong data to the server. To prevent this, HTTP can support following workflow (differs only in step 3.):
 1. Get data from server
 2. Modify the data
 3. Send data back to server, _but only if not changed since step 1_!

These are called _conditional requests_, and can be applied to `PUT`, `POST`, or `DELETE` as well, if the server supports it.

The condition can be any of the following (supporting not just the optimistic locking use-case):
 * Only if data did _not_ change since given request (uses request time)
 * Only if data did change since given request (uses request time)
 * Only if data did _not_ change since last modification (uses last modification time)
 * Only if data did change since last modification (uses last modification time)
 * Only if data content did _not_ change (uses ETag)
 * Only if data content did change (uses ETag)

Implementing a conditional request workflow as above is easy, and no direct header manipulation is required:

```java
// 1. Get data from server
ContentResponse<Person> personResponse = personReference.getResponse(PERSON_TYPE).join(); 

// 2. Modify data
Person john = personResponse.getContent();
john.renameTo("Jack");

// 3. Send data back to server, but only if not modified since step 1.
personReference.put(PERSON_TYPE, john, personResponse.ifUnmodifiedSince()).join();
```
In step 3., the condition for the operation is supplied through the last parameter. The condition does not have to come from a response received from the same resource, it might be from some previous response if the workflow is more complex and involves more steps for example. It might even come from some response received long ago, that was not even part of this "transaction".

Note, that *Etags* and *last modification dates* might not always be supported by the server (request time is always present), so there are methods to determine whether the `Response` object has them, they are called: `hasIdentity()` and `hasLastModified()` respectively.
