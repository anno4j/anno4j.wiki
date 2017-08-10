To make working with an existing RDFS or OWL ontology even easier the Java classes required by Anno4j can be generated automatically.

To do so add your ontology data to a `OWLJavaFileGenerator`. It does the inferencing, type checking, schema logic and outputs ready-to-use source code.
The generated classes are annotated with the appropriate [schema annotations](Schema+Annotations) and convenience methods for working with the classes. 

```java
OntGenerationConfig config = new OntGenerationConfig();
// Set your preferences with config (see below)...

JavaFileGenerator generator = new OWLJavaFileGenerator();
generator.addRDF("http://example.com/your_ontology.rdf.xml", "RDF/XML");

File outputDir = new File("/path/to/destination");
generator.generateJavaFiles(config, outputDir);
```

For each RDFS/OWL class a Anno4j interface and a support class is created in `outputDir`.
Consider the following definition of a RDFS class in the input:

```xml
<owl:Class rdf:about="http://example.de/Player">
    <rdfs:comment>A user playing a game.</rdfs:comment>
</owl:Class>

<owl:DatatypeProperty rdf:about="http://example.de/rank">
    <rdf:type rdf:resource="http://www.w3.org/2002/07/owl#FunctionalProperty"/>
    <rdfs:domain rdf:resource="http://example.de/Player"/>
    <rdfs:range rdf:resource="http://www.w3.org/2001/XMLSchema#nonNegativeInteger"/>
</owl:DatatypeProperty>
```

The following resource object class would be generated:

```java
/**
 * A user playing a game.
 * Generated class for http://example.de/Player */
@Iri("http://example.de/Player")
public interface Player extends ResourceObject {

    @Iri("http://example.de/rank")
    @Functional
    Integer getRank();
    
    @Iri("http://example.de/rank")
    void setRank(Integer score);

    // ...
}
```

Furthermore a support class is generated implementing checks on the parameters passed to the methods:

```java
// ...
/**
   *
   * @param value The element to set.
   * @throws IllegalArgumentException If value is not in the value space.
   * The value space is defined as:<ol>
   * 	<li>The value space is the infinite set {0,1,2,...}.</li>
   * </ol> */
  @Override
  public void setRank(Integer value) {
    if(value < 0) {
       throw new IllegalArgumentException("Value must be non-negative.");
    }
  }
// ...
```

If you want to have the ontology information persisted to your Anno4j underlying
triplestore, you can do so by passing the Anno4j object to the generator.

```java
Anno4j anno4j = new Anno4j();
anno4j.setRepository(...);
// ...
JavaFileGenerator generator = new OWLJavaFileGenerator(anno4j);
```