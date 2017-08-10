# Getting started

This page describes how you can add Anno4j to your project and create your first annotations.

## Installation

Add the maven dependency with the respective version (current major version is 2.3.0, Anno4j is in the oss.sonatype.org repository):

```xml
<dependency>
	<groupId>com.github.anno4j</groupId>
	<artifactId>anno4j-core</artifactId>
	<version>...</version>
</dependency>
```     

## Configuration

Unlike the first versions of Anno4j, the current state does not implement the singleton pattern anymore. Without the singleton pattern, 
it is now possible to use multiple Anno4j instances and consecutively multiple triple-stores. To create an Anno4j instance,
simply use the Anno4j class constructor:

```java
    Anno4j anno4j = new Anno4j();
```

The default configuration of Anno4j is set to a local in-memory SPARQL triple-store. Anno4j is based on [Sesame](http://rdf4j.org/). To connect to your personal
local or remote SPARQL endpoint, just create a corresponding repository object (see [here](http://rdf4j.org/sesame/2.7/docs/users.docbook?view#section-repository-api) for the Sesame documentation of repositories) 
and use the corresponding setter of your Anno4j instance.

```java
    anno4j.setRepository(new SPARQLRepository("http://www.mydomain.com/sparql"));
```       

For RDF creation, Anno4j needs a central instance to generate unique identifiers. The ID generator needs to implement 
the *org.openrdf.IDGenerator* interface. To activate your ID generator, create a respective object and set it in the Anno4j instance.

```java
    anno4j.setIdGenerator(new MyIDGenerator());
```       


## Create and Save Annotations

Anno4j uses [AliBaba](https://bitbucket.org/openrdf/alibaba/) to provide an easy way to create RDF by simply annotating Java interfaces with the *@IRI* Java annotation. To indicate for example that a given 
interface is an *Annotation* you need to add "@Iri(OADM.ANNOTAION)" directly above the class declaration. 

```java
	@Iri(OADM.ANNOTATION)
    public interface Annotation extends ResourceObject { ... }
```

OADM.ANNOTATION is a predefined constant for the IRI: *http://www.w3.org/ns/oa#Annotation* (Other predefined namespaces are 
declared in the *com.github.anno4j.model.namespaces* package). When a respective instance is then persisted via Anno4j (merely the creation of the object is enough, see below), the following triple describing the type relationship is created:

    <http://example.org/exampleAnnotation> rdf:type <http://www.w3.org/ns/oa#Annotation>
 
To specify other triples and corresponding relationships, the *@Iri* annotation has to be
added directly above the respective getter/setter pair of the interface. An example for the body of an OADM annotation, utilising the IRI *@Iri(OADM.HAS_BODY)*, would look like this:

```java
    @Iri(OADM.HAS_BODY)
    Body getBody() {...};
    
    @Iri(OADM.HAS_BODY)
    void setBody(Body body) {...};
```

This would result in the following RDF triple:

    <http://example.org/exampleAnnotation> <http://www.w3.org/ns/oa#hasBody> <http://example.org/exampleBody>

Once the interface is set up with its type IRI as well as annotated getters and setters, instances of the respective interface can be created by using the *.createObject()* method. Anno4j automatically persists them at its respectively assigned triple-store. The creation of an annotation that we just defined above would look like this:

```java
	// Create Anno4j instance
	Anno4j anno4j = new Anno4j();

    // Simple Annotation and Body object
    Annotation annotation = anno4j.createObject(Annotation.class);
    
    // Modify the Annotation
    annotation.setBody( ... );
```

This would lead to the persistence of the annotation object and all of its annotated attributes to the preset repository.
