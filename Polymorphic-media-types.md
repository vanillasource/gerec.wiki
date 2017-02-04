It is possible to create media-types in which the response class is not fixed, but can be subclasses of a given base-class, depending on what the server deems appropriate.

This might be appropriate, where the server supports multiple representations of a single resource, where these representations contain different amount of data based on some hierarchical relationship between different types of the resource.

Let's assume that a server is capable of supplying a representation of a *person* on some URI. Let's also assume, that the server implements content-negotiation, and will select different representations of a *person* based on what kind of *person* it is (employee, manager or neither), and the capabilities of the client asking.

For example let's assume the following protocol classes for the client (with appropriate media types):

```java
public class Person {
   private String name;
   private int age;
}

public class Employee extends Person {
   private String employeeId;
}

public class Manager extends Employee {
   private List<ResourceReference> managedEmployees;
}
```

If we were to make the following request:

```java
Person person = personReference.get(PERSON_TYPE).getContent();
```

Then the resulting `person` will be always exactly `Person` Class, since the given media-type will always send "application/vnd.company.person-v1+json" (or something similar), to which the server will only respond with the minimal dataset for a generic person. The client may not know in advance what kind of *person* the reference points to, therefore can only define the very generic *person* type.

It would be better however, if the client could specify that it can parse either a `Manager` or an `Employee` or a `Person`, whichever fits best according to the server. This is indeed possible with the following code:

```java
Person person = personReference.get(
   new PolymorphicAcceptType<>(asList(PERSON_TYPE, EMPLOYEE_TYPE, MANAGER_TYPE))
).getContent();
```

This constructs a new `AcceptMediaType` inline, that will offer all of the given types as options to the server, with a header like this:

```
Accept: application/vnd.company.person-v1+json, application/vnd.company.employee-v1+json, application/vnd.company.manager-v1+json
```

The server is expected to select the best fitting representation, with the result that the returned `person` will be now either a `Person` or `Employee` or `Manager`, based on what the server answered, with all the data belonging to that protocol class.

