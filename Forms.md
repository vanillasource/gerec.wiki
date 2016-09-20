Some HTTP-based APIs are described based on what URIs and what parameters a client should use. For example to search, use this URI:

```
GET /search?q=<searchterm>
```

In a RESTful HTTP environment such a statement does not make sense, because the API has to be described using *media-types*. Clients are not allowed to "know" the structure of a URI, they are only allowed to know media-types, and how to interpret and use them.

Still, when creating the REST-based server side, we might want to communicate to the client to make exactly the above request. How can we communicate that without telling the developer of the client to just use that URI with the parameter appended at the end? The solution is exactly what Google is doing with their search page: There is a HTML Form telling the browser to get input, and create the appropriate GET request based on that.

So what is the difference? The Forms, and how to construct the GET request is described in the HTML Specification, which has its own media-type!

### Forms in Gerec

Gerec has its own Forms, which can be used easily used and customized to fit most of the use-cases. Its format depends of course on the exact media-type doing the serializing and deserializing, but with the bundled Jackson media-type forms look like this:

```json
{ 
  "target": "/search",
  "method": "GET",
  "components": [
    {"name": "q" }
  ]
}
```
This structure is mapped to the class `Form`, which has a `submit()` method, and contains the different given `FormComponent` objects. All `FormComponent`s are simple string based input fields, which have a selected value, and potentially a list of available values to be selected. The `submit()` method will submit the form through the method given by the server side, and to the target reference given by the server.

### Mapping a Form

So, to implement something similar like the Google search page for a programmatical API with Jackson, first we need the protocol class:

```java
public class SearchPage {
   private String greetingMessage;
   private Form searchForm;

   ...ctor, getters, setters...
}
```

Then, the media-type needs to be created:

```java
AcceptMediaType<SearchPage> SEARCH_PAGE_TYPE = 
   new FormAwareAcceptMediaType<>(
      new JacksonMediaType<>(SearchForm.class, "application/vnd.company.searchpage-v1+json")
   );
```
The `FormAwareAcceptMediaType` wrapper adds the semantics of a `Form` to the given inner media-type. The inner media-type can be the JSON-based, XML-based or completely custom. This means the appearance of a `Form` can be controlled and customized by the client developer.

Then a search page can be accessed exactly like every other resource:

```java
SearchPage searchPage = searchPageReference.get(SEARCH_PAGE_TYPE).getContent();
```

### Using Forms

As the media-type of the search page defines which controls are supposed to be on the forms, the controls can be used directly to set search parameters, and than make the request:

```java
Form searchForm = searchPage.getSearchForm();
searchForm.getComponent("q").setSelectedValue("my search term");
Response<ResultPage> resultPage = searchForm.submit(RESULT_PAGE_TYPE);
```

After setting the necessary values to the different components, the `submit()` method needs to be called with the expected (known) result media-types. The result page will probably then contain more links to follow individual items, and so on.