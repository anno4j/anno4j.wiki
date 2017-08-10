Anno4j features the annotation of schema information directly in the Java classes, which is translated into
OWL and stored in the Anno4j connected triplestore.
This schema annotation can then be used to ensure consistency of the database by using [validated transactions](Schema+Validation).
Currently annotations for all schema features of [RDFS](https://www.w3.org/TR/rdf-schema/), [OWL Lite](https://www.w3.org/TR/2004/REC-owl-features-20040210/#s3) and some features of OWL DL are available. You can find an extensive list of all available annotations below. 

Schema annotations can be added to `@Iri` annotated getter- and/or setter-methods or `@Iri` annotated fields in [support classes](Support+Classes).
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
When a new `Anno4j` instance is created these schema annotations will be translated into RDFS/OWL statements and stored in the triple-store connected.
Please note that the constraints defined by the annotations do not directly imply a validation of the values set for objects. In order to get a validation of your objects you must do that in the context of a [ValidatedTransaction](Schema+Validation).

## Available schema annotations

This is a list of all schema annotations currently available.

### `@AllValuesFrom`
States that all values set for this property must have all types given and corresponds to [`owl:allValuesFrom`](https://www.w3.org/TR/owl-ref/#allValuesFrom-def). E.g. the following annotation says that all values must be instance of both `Person` and `EmployedThing`.
```java
@AllValuesFrom({Person.class, EmployedThing.class})
```

### `@SomeValuesFrom`
States that at least one of the values set for this property must have all types given and corresponds to [`owl:someValuesFrom`](https://www.w3.org/TR/owl-ref/#someValuesFrom-def). E.g. the following annotation says that at least one value must be instance of `Professor`.
```java
@AllValuesFrom({Professor.class})
```

### `@MinCardinality`
States that there is a lower bound on the number of values that property must have. The annotation corresponds to [`owl:minCardinality`](https://www.w3.org/TR/owl-ref/#minCardinality-def)/[`owl:minQualifiedCardinality`](https://www.w3.org/TR/2009/WD-owl2-quick-reference-20090611/). E.g. the following annotation says that there must be at least two values:
```java
@MinCardinality(2)
```
It is also possible to state that a certain number of values must have a specific type:
```java
@MinCardinality(value = 1, onClass = Professor.class)
```
If you want to combine more than one annotation of this type for a property use the container annotation `@MinCardinalities`:
```java
@MinCardinalities(
   @MinCardinality(2)
   @MinCardinality(value = 1, onClass = Professor.class)
)
```

### `@MaxCardinality`
States that there is a upper bound on the number of values that property can have. The annotation corresponds to [`owl:maxCardinality`](https://www.w3.org/TR/owl-ref/#maxCardinality-def)/[`owl:maxQualifiedCardinality`](https://www.w3.org/TR/2009/WD-owl2-quick-reference-20090611/). E.g. the following annotation says that there must be at most five values:
```java
@MaxCardinality(5)
```
It is also possible to state that there is a limit on the number of values with a certain type:
```java
@MaxCardinality(value = 2, onClass = Professor.class)
```
If you want to combine more than one annotation of this type for a property use the container annotation `@MaxCardinalities`.

### `@Cardinality`
States that there is a exact number of values that property can have. The annotation corresponds to [`owl:cardinality`](https://www.w3.org/TR/owl-ref/#cardinality-def)/[`owl:qualifiedCardinality`](https://www.w3.org/TR/2009/WD-owl2-quick-reference-20090611/). E.g. the following annotation says that there must be exactly three values:
```java
@Cardinality(3)
```
It is also possible to state that there must be a a given number of values with a certain type:
```java
@Cardinality(value = 2, onClass = Professor.class)
```
If you want to combine more than one annotation of this type for a property use the container annotation `@Cardinalities`.

### `@SubPropertyOf`
States that the values of the property are a subset of the values of another property.
This annotation corresponds to the RDFS property [`rdfs:subPropertyOf`](https://www.w3.org/TR/rdf-schema/#ch_subpropertyof). 
E.g. that a persons best friends are a subset of all friends and all known persons:
```java
@SubPropertyOf({EX.HAS_FRIEND, EX.KNOWS_PERSON})
```
Subproperty-relationship is a OWL property characteristic and thus holds also in other classes mapping that property.

### `@InverseOf`
States that one property is the inverse of another and corresponds to [`owl:inverseOf`](https://www.w3.org/TR/owl-ref/#inverseOf-def).
```java
@InverseOf({EX.IS_FRIEND_OF})
```
InverseOf-relationship is a OWL property characteristic and thus holds also in other classes mapping that property.

### `@Functional`
States that there can be only one value for the property and object. Corresponds to [`owl:FunctionalProperty`](https://www.w3.org/TR/owl-ref/#FunctionalProperty-def).
Functionality is a OWL property characteristic and thus holds also in other classes mapping that property.

### `@InverseFunctional`
States that only one object can have each of the values by the property. Corresponds to [`owl:InverseFunctionalProperty`](https://www.w3.org/TR/owl-ref/#InverseFunctionalProperty-def)
Inverse functionality is a OWL property characteristic and thus holds also in other classes mapping that property.

### `@Bijective`
This is a shorthand for stating both `@Functional` and `@InverseFunctional`.

### `@Symmetric`
States that the property is symmetric, i.e. if X has Y by the property then Y has also X by the same property.
Corresponds to [`owl:SymmetricProperty`](https://www.w3.org/TR/owl-ref/#SymmetricProperty-def)
Symmetry is a OWL property characteristic and thus holds also in other classes mapping that property.

### `@Transitive`
States that the property is transitive, i.e. if X has Y by the property and Y has Z by the property then Z is also part of the properties values of X.
Corresponds to [`owl:TransitiveProperty`](https://www.w3.org/TR/owl-ref/#FunctionalProperty-def)
Transitivity is a OWL property characteristic and thus holds also in other classes mapping that property.
