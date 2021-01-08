While it is possible to manually code a REST client with the other mechanisms of Gerec,
there are [some constraints](https://roy.gbiv.com/untangled/2008/rest-apis-must-be-hypertext-driven) of RESTful HTTP communication that are still not addressed.

It is not enough to have hypermedia, there are some other things too, like:

* The server must be able to control its own namespace. This is not just about the clients
not hardcoding URIs, but also hardcoding the *hierarchy* of resources. Some clients, even
when following links assume that a certain resource and/or representation will result at the link followed.
This assumption restricts the server's ability to control / update the use-case at hand.

* The client can only enter a RESTful HTTP api with no prior knowledge of its structure, URIs,
organization, etc. The only knowledge "allowed" are the Media-Types that the client supports,
and a single, or a very limited amount of start URIs.

* The client can not process responses to any request directly. Directly processing the response
would mean that the client assumes to know what the server will send. This assumption again
codes implicit knowledge into the client.

This all means that the client can only define its work in terms of actions in response to specific
representations, which may come in at any time and in any order. 

The client may however hold its own state or progress regarding the task at hand.

## Example: Searching for a Person

Let's assume the following RESTful HTTP application:

* There is a *search page*, which has a single string search field in a form. This is the start of the API.
* When a search is submitted there is a *result page*. This has "hits" as links to resources that fit
the query. It may also optionally have a "next page" link on it to more hits.
* Let's assume all found resources are *people*.

The task we want to solve is to *search for all people named Jack, and then iterate the results until we
find a retired one*. Note: this is of course a contrived example, and if there is such a use-case
the best option is of course to have a specific search term or even a separate resource for it.

The code for this would be written like this:

```java
Optional<Person> retiredJackMaybe = new Navigation<Person>(rootReference)
  .navigate(SearchPage.MEDIA_TYPE, follow(searchPage -> searchPage.search("jack")))
  .navigate(ResultsPage.MEDIA_TYPE, first(ResultsPage::iterate))
  .navigate(Person.MEDIA_TYPE, (person, context) -> {
    if (person.isRetired()) {
      return context.finish(person);
    } else {
      return context.back();
    }
  })
  .execute()
  .join();
```

This `Navigation` is described purely based on how to react to specific representations and has no
notion of structures, ordering, let alone URIs or parameters. Note that the ordering of
`navigate()` calls has no bearing on what the navigation expects to receive, they merely configure
the navigation instance. This example would work in any ordering of the `navigate()` calls.

The two page types are pretty simple:

```java
public final class SearchPage {
  public static final AcceptType<SearchPage> MEDIA_TYPE = ...;
  private final Form searchForm;

  public SearchPage(Form searchForm) {
    this.searchForm = searchForm;
  }

  public Request search(String query) {
    return searchForm
      .put("q", query)
      .prepareSubmit();
  }
}

public final class ResultsPage {
  public static final AcceptType<ResultsPage> MEDIA_TYPE = ...;
  private final List<ResourceReference> hits;
  private final ResourceReference nextPage;

  public ResultsPage(List<ResourceReference> hits, ResourceReference nextPage) {
     this.hits = hits;
     this.nextPage = nextPage;
  }

  public List<Request> iterate() {
     List<ResourceReference> all = new ArrayList<>(hits);
     if (nextPage != null) {
       all.add(nextPage);
     }
     return all.stream()
       .map(ResourceReference::prepareGet)
       .collect(toList());
  }
}
```

Note that the protocol objects should generally include all knowledge belonging to their media type. Like what links to follow, with what method, what forms to submit and with what data, etc. Protocol objects should not expose their `ResourceReference`s
or `Form`s.