Anno4j features the annotation of schema information directly in the Java classes, which is translated into
OWL and stored in the Anno4j connected triplestore. This way it is easy to define a schema for your RDF data when working with Anno4j in Java.
Currently annotations for all schema features of [RDFS](https://www.w3.org/TR/rdf-schema/), [OWL Lite](https://www.w3.org/TR/2004/REC-owl-features-20040210/#s3) and some features of OWL DL are available.

Annotations can be added to `@Iri` annotated getter- and/or setter-methods or `@Iri` annotated fields in [support classes](Support+Classes).
The following example states that each menu must contain at least one drink and one main dish.
In order to add multiple annotations of the same type they must be enclosed in a container annotation, e.g. `@MinCardinalities`.
Adding the `@InverseOf` annotation to the second property requires that the corresponding restaurant objects have the menu as value of their `http://example.de/serves_dish` property.

```java

@Iri("http://example.de/menu")
public interface Menu extends ResourceObject {
    
    @MinCardinalities({
        @MinCardinality( value = 1, onClass = Drink.class ),
        @MinCardinality( value = 1, onClass = MainDish.class )
    })
    @Iri("http://example.de/has_dishes")
    Set<Dish> getDishes();
    
    @InverseOf("http://example.de/serves_dish")
    @Iri("http://example.de/served_at")
    Set<Restaurant> getServedAt();
}

```

