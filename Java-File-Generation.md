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

## Configuration

The output of the file generation can be controlled by adopting the `OntGenerationConfig` object to your needs.
This subsection covers the most important settings and functionality.

### Base package

If you want to generate Java files directly to your existing project you can specify a base package under which all classes should be generated.
So if you want to write files to the `com.example.model` package of your project set this as the base package and the `package` declaration of all classes will start with this package.

```java
OntGenerationConfig config = new OntGenerationConfig();
config.setBasePackage("com.example.model");

JavaFileGenerator generator = new OWLJavaFileGenerator(anno4j);
// ...
File outputDir = new File("/src/main/java");
generator.generateJavaFiles(config, outputDir);
```
In the above setup a RDF class `http://dbpedia.org/resource/Color` would be generated as Java class `com.example.model.org.dbpedia.Color`.

### Validation of datatypes

Validation code can be automatically generated, checking that the value set for a property is actually allowed by the datatype defined in the ontology.

For example a call `addWeight(-42)` for a property `weight` with datatype `xsd:nonNegativeInteger` will throw a `IllegalArgumentException`.
The generation of such checks can be controlled by providing validators to the `OntGenerationConfig`.

```java
ValidatorChain validators = new ValidatorChain();
validators.add(new NotNullValidator());
config.setValidators(validators);
```
In this example only checks for the value being not null will be added to the generated method implementations.
If no validator chain is explicitly provided, checks for `null` and the XSD datatypes are generated.

### Validators for custom datatypes

Maybe your ontology uses some datatypes that are not from the XSD vocabulary.
In this case you can define your own validators and add them to the `OntGenerationConfig`s validator chain.
Assume there is a datatype `ex:oddInt` which has as value space all integers that are odd.
Lets define a validator class for this datatype:

```java
class OddIntegerValidator implements Validator {

    @Override
    public void addValueSpaceCheck(MethodSpec.Builder methodBuilder, ParameterSpec symbol, RDFSClazz range) {
        // Generate the value space check:
        methodBuilder.addStatement("int i = $T.parseInt($N.toString())", ClassName.get(Integer.class), symbol) // Convert to int
                     .beginControlFlow("if(i % 2 == 0)")
                     .addStatement("throw new $T($S)", ClassName.get(IllegalArgumentException.class), "Value must be odd.")
                     .endControlFlow();
    }

    @Override
    public String getValueSpaceDefinition(RDFSClazz clazz) {
        // Human readable value space definition as used in JavaDoc:
        return "Value must be an odd integer.";
    }

    @Override
    public boolean isValueSpaceConstrained(RDFSClazz clazz) {
        // This validator only constrains ex:oddInt:
        return clazz.getResourceAsString().equals("http://example.de/ont#oddInt");
    }
}
```
The first method generates the actual validation code. For details on the syntax see
[JavaPoet](https://github.com/square/javapoet).
The convention for validators is to throw `IllegalArgumentException` if the value is not in the datatypes value space.
Also note that Anno4j Java file generation maps all unknown datatypes (must be subclass of `rdfs:Literal`) by default to the Java type `CharSequence`.
Thus it may be necessary to convert types, as above with `Integer.parseInt()`. See next section on how to define your own mappings.

The second method above simply returns a human readable definition of the value space, which is used in generated JavaDoc.
The third method checks if the given class is covered by this validator (thus a check should be generated).

Now you can add an instance of your custom validator to the generation configuration object.

```java
ValidatorChain chain = ValidatorChain.getRDFSDefault();
chain.add(new OddIntegerValidator());
config.setValidators(chain);
```

The set- and add-methods of properties with `ex:oddInt` will now throw an exception if they get an value that is even.

```java
public void setHasOddNums(Set<? extends CharSequence> hasOddNums) {
    // ...
    for(CharSequence current : hasOddNums) {
      int i = Integer.parseInt(current.toString());
      if(i % 2 == 0) {
        throw new IllegalArgumentException("Value must be odd.");
      }
    }
    // ...
}
```

### Mappings for custom datatypes

As seen in the above example, Java file generation by default maps all RDF datatypes unknown to it to the Java type
`CharSequence`. This makes conversions necessary and thus using the custom datatypes inconvenient.
But the `OntGenerationConfig` allows you to define your own mappings from RDF datatypes to Java types. To do so you can define a `DatatypeMapper` and add it to the generation configuration:

```java
class OddIntegerMapper implements DatatypeMapper {
    @Override
    public Class<?> mapType(RDFSClazz type) {
        if(type.getResourceAsString().equals("http://example.de/ont#oddInt")) {
            return Integer.class;
        } else {
            return null;
        }
    }
}
// ...
config.setDatatypeMappers(new DatatypeMapper[] {new OddIntegerMapper()});
```
Now the datatype of the parameters of generated methods will be `Integer` for this datatype and you can omit the above conversion in your validation code. Here's the generated code:

```java
public void setHasOddNums(Set<Integer> hasOddNums);
```

### Name disambiguation
The file generator picks names for classes and methods preferably from RDFS label literals and as a fallback from the URI suffix of the respective resource.
Sometimes (especially when mixing different ontologies) it can be the case that the RDFS labels or URI suffixes of different resources would be transformed into the same Java name. For example the URI suffixes of the classes `http://example.de/powerTool` and `http://other.com/Power+Tool` would result in the Java class `PowerTool` because the `+` character must not be part of a Java identifier.
By default such ambiguities are resolved for RDFS labels but not for URI suffixes, because of performance reasons.
Thus if you experience ambiguous names in the generated source code, please try to also turn on the ambiguity check for URI suffixes.
```java
OntGenerationConfig config = new OntGenerationConfig();
config.setFileOrFragmentAmbiguityChecking(true);
```

### Pre-building entity proxies
Anno4j uses [Javassist](http://jboss-javassist.github.io/javassist/) internally for generating bytecode for the objects used in background - the entity proxies. The checks and analyzing done while implementing these proxies is not an issue for smaller use cases. But if you use larger inheritance structures in your ontology this may lead to bad performance.
For these cases Anno4j provides a command line utility for generating the proxies once before deployment and use them later as a library. This way larger ontologies can be used in production without any impact on performance. 

```
$ proxy-compile-tool -i ./source -o ./output -cp anno4j-core-jar-with-dependencies.jar
```
The above example will compile all `.java` files in the `source` directory, implement the proxies and put two libraries in `output` that can be used for deployment:
- `ontology.jar`: The compiled classes that were found in the input.
- `proxies.jar`: Contains the proxies that are needed when using the `@Iri` annotated classes in the input.

The jar provided with `-cp` contains Anno4j (which is needed for compilation) and can be created with the `assembly:single` goal of `anno4j-core`.
Which classes are compiled can be controlled by providing a regex with the `--pattern`