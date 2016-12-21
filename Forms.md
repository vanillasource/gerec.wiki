Some HTTP-based APIs are described based on what URIs and what parameters a client should use. For example to search, use this URI:

```
GET /search?q=<searchterm>
```

In a RESTful HTTP environment such a statement does not make sense, because the API has to be described using *media-types*. Clients are not allowed to "know" the structure of a URI, they are only allowed to know media-types, and how to interpret and use them.

Still, when creating the REST-based server side, we might want to communicate to the client to make exactly the above request. How can we communicate that without telling the developer of the client to just use that URI with the parameter appended at the end? The solution is exactly what Google is doing with their search page: There is a HTML Form telling the browser what the URI for the submission should be.

So what is the difference? The Forms, and how to construct the GET (or POST) request is described in the HTML Specification, which has its own media-type!

When designing a Media-Type the exact same concept is used. The Media-Type describes the Form, what Parameters the client can use and what they mean, and how to construct the request.

### Forms in Gerec

Most of the work to support Forms is generic, therefore Gerec has its own Forms, which can be easily used and customized to fit most of the use-cases. There is no inherent "format" for the Forms, but with the bundled Jackson media-type supports Forms in this format:

```json
{ 
  "target": "/search",
  "method": "GET"
}
```
This structure is mapped to the interface `Form`, which has a `submit()` method, and can be used to set specific parameters. The `submit()` method will submit the form through the method given by the server side, and to the target URI given by the server.

### Mapping a Form

So, to implement something similar like the Google search page for a programmatic API with Jackson, first we need the protocol class:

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
    new JacksonMediaType<>(SearchForm.class, "application/vnd.company.searchpage-v1+json")
```

Then a search page can be accessed exactly like every other resource:

```java
SearchPage searchPage = searchPageReference.get(SEARCH_PAGE_TYPE).getContent();
```

### Using Forms

As the media-type of the search page defines which controls are supposed to be on the forms, these parameters can be set directly into the Form to be submitted like this:

```java
Form searchForm = searchPage.getSearchForm();
searchForm.put("q", "my search term");
Response<ResultPage> resultPage = searchForm.submit(RESULT_PAGE_TYPE);
```

After setting the necessary values, the `submit()` method needs to be called with the expected (known) result media-types.