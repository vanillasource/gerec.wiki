It is possible to create media-types in which the response object is not of fixed type, but an implementation of an interface, or subclasses of some base-class. The selection being deferred to the server side.

This might be appropriate, where the server supports multiple representations of a single resource, where the representations might contain different behavior or different amounts of data based on some hierarchical relationship between different types of the resource.

Let's assume that a server is capable of supplying a representation of a *person* on some URI. Let's also assume, that the server implements content-negotiation, and will select different representations of a *person* based on what kind of *person* it is (employee or manager let's say), and the capabilities of the client asking.

For example let's assume the following classes for the client (with appropriate media types):

```java
public interface Person {
   ...
   Pdf reportSalary();
   ...
}

public class Employee implements Person {
   private int hourlySalary;
   private int hoursWorked;

   @Override
   public Pdf reportSalary() {
      return new SalaryPdf(fixedHourlySalary * hoursWorked);
   }
}

public class Manager implements Person {
   private int monthlySalary;
   private double performanceRatio;

   @Override
   public Pdf reportSalary() {
      return new SalaryPdf(monthlySalary * (1+performanceRatio));
   }
}
```

If we were to make the following request:

```java
Manager manager = personReference.get(MANAGER_TYPE).join();
```

Then the resulting `manager` will be always exactly of type `Manager`, since the given media-type the client requests will always be "application/vnd.company.manager-v1+json" (or something similar). The client may not know in advance what kind of *person* a reference points to however, therefore can not really use either a manager nor an employee.

It would be beneficial in this case, if the client could specify that it can parse either a `Manager` or an `Employee`, whichever fits best according to the server. This is indeed possible with the following code:

```java
Person person = personReference.get(
   new PolymorphicAcceptType<>(asList(EMPLOYEE_TYPE, MANAGER_TYPE))
).join();
```

This constructs a new `AcceptMediaType` inline, that will offer all of the given types as options to the server, with a header like this:

```
Accept: application/vnd.company.employee-v1+json, application/vnd.company.manager-v1+json
```

The server is expected to select the best fitting representation, with the result that the returned `person` will be now either an  `Employee` or `Manager`, based on what the server knows, with appropriate protocol class for that type.

