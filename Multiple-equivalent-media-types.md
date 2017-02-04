Sometimes servers support multiple equivalent media-types (representation formats) for the same resource. For example the same data is represented as *json* or *xml*, based on the client's preferences. For example: "application/vnd.company.person-v1+**json**" and "application/vnd.company.person-v1+**xml**". Because this is the same data, it should also be mapped to the same class.

Another example is to support multiple versions of the same representation format. For example a client prepares to support both old and new formats in order to be compatible with old and new server instances. This assumes that these formats do not have any incompatibilities. For example: "application/vnd.company.person-**v1**+json" and "application/vnd.company.person-**v2**+json".

When the client library would like to support both (or more) formats mapped to the same class seamlessly, this is possible with following code for example:

```java
Person person = personReference.get(
   new SameTypesMediaType<>(asList(PERSON_JSON_TYPE, PERSON_XML_TYPE))
).getContent();
```

This would help make the client more forward compatible in case one of the formats would be deprecated, no longer supported, or if there are multiple servers some of which support only *json* and others only *xml*.
