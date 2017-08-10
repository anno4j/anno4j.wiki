The `@Iri` annotated [interfaces](Getting+started) can be augmented with a support class in order to define additional functionality for objects mapped by Anno4j.

For example one may want to define a method `addAuthor(Person author)` to a existing `@Iri`-annotated interface `Book`.
```java
@Iri("http://example.de/book")
public interface Book extends ResourceObject {
    @Iri("http://example.de/has_author")
    Set<Person> getAuthors();

    @Iri("http://example.de/has_author")
    void setAuthors(Set<Person> authors);

    void addAuthor(Person author);
}
```
Please note that the new method doesn't receive a `@Iri` annotation and thus no implicit mapping is done for it.
To provide your own implementation you can define a support class for the given type `Book`.
Support classes are `@Partial`-annotated abstract classes implementing the corresponding interface and extend `ResourceObjectSupport`.
```java
@Partial
public abstract class BookSupport extends ResourceObjectSupport implements Book {
   
   public void addAuthor(Person author) {
      Set<Person> authors = getAuthors();
      authors.add(author);
      setAuthors(authors);
   }
}
```

## Common mistakes

When using a type with a support class you may also get the following (little bit cryptic) error:
```error
java.lang.AbstractMethodError: object.proxies._362fc0d859651._EntityProxyf34706291a254c6a.addAuthor(Lcom/github/anno4j/model/impl/agent/Person;)V
```
To fix this please check:
- Is the support class annotated with `@Partial`?
- Are all methods declared in the interface actually implemented?

Another common error is the following:
```error
org.openrdf.repository.object.exceptions.ObjectStoreConfigException: BookSupport must have a default constructor
```
If this is the case please check the following:
- Did you implement a constructor in your support class?
- Does the support class have `public` visibility?
- Is the support class nested in another class? Support classes must not be defined within other classes.