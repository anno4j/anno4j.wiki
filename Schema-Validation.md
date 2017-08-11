You can validate whether the objects you created and manipulated comply to the RDFS/OWL schema present in the triple-store using a `ValidatedTransaction`. The validation service is independent of Anno4js [schema annotations](Schema+Annotations) and thus can be used with any repository containing RDFS/OWL Lite information.
The [transaction](Transactions) checks at commit time whether the resulting state complies to the schema.
In case of a violation the transaction is rolled back and thus the database is never in an inconsistent state.
Such a transaction can be created by calling `createValidatedTransaction()` on your `Anno4j` object and can be used like normal transactions (see article on [Transactions](Transactions)). 
A `ValidationFailedException ` is thrown at commit time if the state resulting from the transaction is found illegal: 

```java
Transaction transaction = anno4j.createValidatedTransaction();
transaction.begin();

// Create and modify objects using the transaction...
try {
	transaction.commit();
} catch (ValidationFailedException e) {
	System.out.println("Schema violation. Reason: " + e.getMessage());
}
```

Currently all features of RDFS and OWL DL that are related to properties are supported by `ValidatedTransaction`, namely:

- Functionality
- Inverse functionality
- Symmetry
- Transitivity
- Inverse properties
- Sub-property relationship
- All-values-from
- Some-values-from
- Cardinalities (OWL 2 qualified cardinalities supported)

## Example

As an example we'll consider exams offered at an university that have the restriction that they must be examined by at least one professor.
```java
@Iri("http://example.de/exam")
public interface Exam extends ResourceObject {

    @Iri("http://example.de/examined_by")
    @MinCardinality(value = 1, onClass = Professor.class)
    Set<Person> getExaminers();

    @Iri("http://example.de/examined_by")
    void setExaminers(Set<Person> examiners);
}
```

If the above condition is met the transaction will commit successfully and the changes are persisted to the connected triple-store.
```java
Exam exam = transaction.createObject(Exam.class, (Resource) new URIImpl("http://example.de/myExam"));
exam.setExaminers( Sets.newHashSet(transaction.createObject(Professor.class)) );
exam.commit(); // No exception thrown here
```

In case we do not set an examiner or none of its values is a professor, the call to `commit()` throws an `ValidationFailedException`.

```java
Exam exam = transaction.createObject(Exam.class, (Resource) new URIImpl("http://example.de/myExam"));
exam.setExaminers( Sets.newHashSet(transaction.createObject(Student.class)) ); // Only examiner is a student
exam.commit(); // Exception thrown
```
This would result in the following exception:
```
ValidationFailedException: Property http://example.de/examined_by of http://example.de/myExam requires at least 1 values of type http://example.de/Professor but only 0 of 1 have this type.
```