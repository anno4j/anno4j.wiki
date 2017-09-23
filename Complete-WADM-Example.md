## Complete Running WADM Example

The following will guide through an exemplary process of producing a whole annotation from scratch. The exemplary annotation that is
used is conform to the [complete example](http://www.w3.org/TR/2014/WD-annotation-model-20141211/#complete-example) that
is shown at the end of an older version of the [Web Annotation Data Model specification](http://www.w3.org/TR/annotation-model/). We adopted some of the values to newer namings, although most of the old ones are still supported as deprecated methods.

The first step is to create an annotation using the *.createObject* method of the Anno4j object, which will be typed accordingly 
(via the relationship *rdf:type* as an *oa:Annotation*) on its own:

```java
    Anno4j anno4j = new Anno4j();
    
    // Create the base annotation
    Annotation annotation = anno4j.createObject(Annotation.class);
```

Then, provenance information is supported for the annotation. The timestamps *oa:annotatedAt* and *oa:serializedAt* are
supported by simply filling the members of the Annotation class:

```java
	// formerly annotatedAt
    annotation.setCreated("2014-09-28T12:00:00Z");
    // formerly serializedAt
    annotation.setGenerated("2013-02-04T12:00:00Z");
```

The motivation is defined by creating a new *Motvation* object, which is then added to the annotation. For Motivation objects, the *MotivationFactory* is to be used, which supports various functions for the different Motivation types:

```java
    Motivation commenting = MotivationFactory.getCommenting(anno4j);
    annotation.addMotivation(commenting);
```

As the annotation is created by a human being, the provenance feature of an *Agent*, in this case a *foaf:Person*, is utilized.
A *Person* object is created, filled with respective information, and then added to the annotation by setting the *creator*
field (formerly the *annotatedBy*) via the *.setCreator()*-method. All of this corresponds to the *agent1* entity of the example, which is connected to the annotation via the relationship
*oa:annotatedBy*.

```java
    // Create the person agent for the annotation
    Person person = anno4j.createObject(Person.class);
    person.setName("A. Person");
    person.setOpenID("http://example.org/agent1/openID1");
    
    annotation.setCreator(person);
```

In this example, the annotator made use of a homepage to create the annotation. This is implemented by a *prov:SoftwareAgent*
(corresponding to *agent2* in the example), which is also created and then added to the annotation via the field *generator*
(relationship *as:generator* in the RDF graph).

```java
    // Create the software agent for the annotation
    Software software = anno4j.createObject(Software.class);
    software.setName("Code v2.1");
    software.setHomepage("http://example.org/agent2/homepage1");

    annotation.setGenerator(software);
```

The next step contains the actual content of the annotation, aka the body (bottom left side of the example picture). **Disclaimer**: At this point, the new draft of the WADM supports the *TextualBody*, which already contains most of the fields needed to support the desired information. However, for explanatory reasons, the following example is kept as it is.

As the example is a text annotation, it is typed being a *oa:EmbeddedContent* with the property *dc:format* and the value *"text/plain"*. The
text of the annotation is supported via the *rdf:value* property of the body node, its language is specified by the
property *dc:language*.

In Anno4j, all this is done by specifying an own body interface (extending the interface
*Body*). The type of the body is supported in the first line (@Iri("http://www.w3.org/ns/oa#EmbeddedContent")) as a Java-annotation,
the respective attributes are defined using the *@Iri* Java-annotation above the respective setter **and** getter methods.
See the documentation of the class [here](anno4j-core/src/test/java/com/github/anno4j/example/TextAnnotationBody.java).

```java
    @Iri("http://www.w3.org/ns/oa#EmbeddedContent")
    public interface TextAnnotationBody extends Body {
    
        @Iri(DC.FORMAT)  
        String getFormat();
        
        @Iri(DC.FORMAT)
        void setFormat(String format);

        @Iri(RDF.VALUE)
        String getValue();

        @Iri(RDF.VALUE)
        void setValue(String value);
        
        @Iri(DC.LANGUAGE)
        String getLanguage();

        @Iri(DC.LANGUAGE)
        void setLanguage(String language);
    }
```

An instance of this class is then created, filled accordingly, and added to the annotation as body:

```java
    // Create the body
    TextAnnotationBody body = anno4j.createObject(TextAnnotationBody.class);
    body.setFormat("text/plain");
    body.setValue("One of my favourite cities");
    body.setLanguage("en");

    // Adding the body to the annotation object
    annotation.setBody(body);
```

The last thing that has to be added is the target (bottom right side of the picture), the "thing" that the annotation is about. In this case, the target
is specified in a more detailed fashion, as a subpart rather than the whole media item is to be selected. This requirement is
implemented by a combination of specific resource and a selector. A specific resource (which has the *rdf:type* *oa:SpecificResource*)
is an entity, that joins the actual target with its selector, and therefore the case that only a subpart of the whole media item is selected. The subpart represents a fragment, spatial and/or temporal part of the given multimedia item. In the example, a *oa:TextPositionSelector* selects a part of the
text that is annotated by supporting a start- (property *oa:start*) and end position (property *oa:end*). Lastly,
the actual target is connected with the specific resource node via the *oa:hasSource* relationship.

In Anno4j, a specific resource and a selector has to be created and then joined accordingly:

```java
    // Create the specific resource
    SpecificResource specificResource = anno4j.creatObject(SpecificResource.class);

	// Create the selector
    TextPositionSelector textPositionSelector = anno4j.createObject(TextPositionSelector.class);
    textPositionSelector.setStart(4096);
    textPositionSelector.setEnd(4104);

    specificResource.setSelector(textPositionSelector);
```

Afterwards, a target is created and then joined with the specific resource node. The last step connects the annotation with
the target. As the target is not specified any further in the example, we make use of a simple resource URI entity (interface *ResourceObject*).

```java
    // Create the actual target
    ResourceObject source = anno4j.createObject(ResourceObject.class);
    source.setResourceAsString("http://example.org/source1");
    
    specificResource.setSource(source);

    annotation.setTarget(specificResource);
```

The whole example implementation can be seen [here](anno4j-core/src/test/java/com/github/anno4j/example/ExampleTest.java).