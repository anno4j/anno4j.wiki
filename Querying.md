Anno4j allows to query triple-stores without writing own SPARQL queries. Therefore it provides hibernate like criteria
queries to query against a particular class. Furthermore Anno4j supports a so-called fluent interface, that allows method chaining
and therefore helps the user to create their respective query more easily, as they are better to read and a query can be seperated into smaller bits and pieces for better convenience.

The following code shows how to get an instance of the *QueryService* (related to a given Anno4j object), which is responsible for all provided querying mechanisms. 
It also gives insight on how to use the method chaining ability of the fluent interface. 

However, before querying can happen, it is important to make sure that every namespace is known to the specific QueryService instance, if you intend to use abbreviations. A custom namespace can be registered with the following command, also displaying of how to create a QueryService ontop of a given Anno4j instance:

```java
	// Create QueryService object
	QueryService queryService = anno4j.createQueryService();
	
	// Register custom namespace with abbreviation ex
	queryService.addPrefix("ex", "http://www.example.com/schema#");
```

Using a custom namespace allows to apply its abbreviation when writing queries, so for example instead of writing *http://www.example.com/schema#SomeClass* you can write *ex:SomeClass*. Some namespaces are predefined and thereby always available without being specified. These are:

    oa:			<http://www.w3.org/ns/oa#>
    cnt:		<http://www.w3.org/2011/content#>
    dc:			<http://purl.org/dc/elements/1.1/>
    dcterms:	<http://purl.org/dc/terms/>
    dctypes:	<http://purl.org/dc/dcmitype>
    foaf:		<http://xmlns.com/foaf/0.1/>
    prov:		<http://www.w3.org/ns/prov/>
    rdf:		<http://www.w3.org/1999/02/22-rdf-syntax-ns#>
    rdfs:		<http://www.w3.org/2000/01/rdf-schema#>
    skos:		<http://www.w3.org/2004/02/skos/core#>

Once all namespaces are added, the next step consists of adding criteria to the QueryService, which will ultimately define the query that can be executed. This is done by using the *addCriteria(String ldPath)* method of the QueryService. The criteria in the *ldPath* parameter therefore must be conform to the [LDPath](http://marmotta.apache.org/ldpath/) specification. LDPath is a simple path-based query language similar to [XPath](https://www.w3.org/TR/xpath/) or [SPARQL Property Paths](https://www.w3.org/TR/sparql11-query/#propertypaths), that is particularly well-suited for querying and retrieving resources from a given RDF graph. LDPath offers a broad variety of tools to form comprehensive queries, extensive examples of how to use it in conjunction with Anno4j can be seen in the test suite found in the *com.github.anno4j.querying* package. A path criteria, testing if an Annotation has a Selector that is of the type *oa:FragmentSelector*, could look as follows:

    oa:hasTarget / oa:hasSelector[is-a oa:FragmentSelector]
    
Next to a solely path-based criteria, comparison criteria are also supported by using the *addCriteria(String ldPath, String value, Comparison comparison)* method. It allows to define the path to an RDF field that is then compared against the supported *value*/*comparison* constraint. The *value* is a basic datatype like numbers or a String, which will be compared against the value of the respective RDF field. Anno4j supports various comparison operators, such as:

- Equal (Comparison.EQ)
- Greater than (Comparison.GT)
- Greater than or equal (Comparison.GTE)
- Lower than (Comparison.LT)
- Lower than or equal (Comparison.LTE)
- String: contains (Comparison.CONTAINS)
- String: starts with (Comparison.STARTS_WITH)
- String: ends with (Comparison.ENDS_WITH)

If a comparison method is not provided, the query service will use Comparison.EQ by default. The following example code shows 
how the addCriteria function could be invoked to query for a specific value (starting from an Annotation, over the relationships *oa:hasBody* and *ex:value*) of a given body:

```java
    queryService.addCriteria("oa:hasBody/ex:value", "Example Value", Comparison.EQ);
```

After adding single or multiple criteria to the QueryService, its query can be executed. Therefore, the QueryService will automatically create a SPARQL query
according to the users' namespaces and criteria that have been defined and issues this query to retrieve the respective data from the defined triple store. To achieve this, the *.execute()* or *.execute(Class<T> type)* method has
to be invoked. The *type* parameter defines the RDF class that is used as starting point and return type for the given query. Its value is supposed to match a given Anno4j Java class. For example, one could add a specific body type (e.g. *EX.EXAMPLE_BODY*) which is also applied to the respective class), in order to start the query from there. If no *type* is supported, the default starting point is the Annotation (*OADM.ANNOTATION*).

A complete QueryService example can be seen in the following code snippet: 

```java
	QueryService queryService = anno4j.createQueryService();
   List<ExampleBody> result = queryService
        .addPrefix("ex", "http://www.example.com/schema#")
        .addCriteria("^oa:hasBody/dcterms:modified, "2016-01-28T12:00:00Z", Comparison.EQ)
        .addCriteria("ex:confidence", 0.5, Comparison.GT)
        .execute(ExampleBody.class);
```

After registering an own namespace *ex*, the query would select and return all those body objects, that ...

- ... are of the type *ExampleBody*,
- ... are associated with an Annotation node (backwards edge indcated by *^oa:hasBody*), that was modified at the exact date of "2016-01-28T12:00:00Z", and
- ... have a confidence value assigned (relationship *ex:confidence*), that is higher 0.5.

# LDPath restrictions

The following selectors are supported for LDPath:
 
**Property Selections**

A path definition selecting the value of a property. Either a URI enclosed in <> or a namespace prefix and a local name separated by :

    <URI> | PREFIX:LOCAL


**Path Traversal**

Traverse a path by following several edges in the RDF graph. Each step is separated by a /.

    PATH / PATH

**Unions**

Several alternative paths can be merged by using a union | between path elements

    PATH | PATH

**Groupings**

Path expressions can be grouped to change precedence or to improve readability by including them in braces:

    ( PATH )

**Value Testing**

The values of selections can be tested and filtered by adding test conditions in square brackets [] after a path selection:

    PATH [TEST]

The current version of Anno4j supports the following value tests:
 
***is-a Test***. 

Tests for a specific rdf:value.

    PATH[is-a VALUE]

***Literal language Test***

Literal language tests allow to select literal values of only the specified language. They can be expressed by @ followed 
by the ISO language tag or the special value none to select literals without language definition: `@LANGUAGE`, 
where LANGUAGE is the ISO language tag.

    "rdfs:label[@de]"
    
***Literal Type Test***

Literal type tests allow to select only literals of a specified type, e.g. to ensure that only decimal values are indexed: `^^TYPE`, 
where TYPE is the XML Schema type to select.

    "rdf:value[^^xsd:decimal]"
    
***Resource Path Value Tests***

Resource path value tests only allow resources where a subpath selection matches a certain value condition: `PATH is VALUE`, 
where PATH is an arbitrary path selection and VALUE is a URI, prefix:local, or literal value definition.

    "foaf:interest[rdf:type is ex:Food]"
    
***Test Conjunction and Disjunction***

Several tests can be connected using & (for conjunction/and) or | (for disjunction/or).

Select all interests of type ex:Food or type ex:Drink:

    "foaf:interest[rdf:type is ex:Food | rdf:type is ex:Drink]"

Select all interests of type ex:Food and type ex:Drink:

    "foaf:interest[rdf:type is ex:Food & rdf:type is ex:Drink]"
    
***Combinations of Tests***

A path traversal can contain several tests.

    "foaf:interest[rdf:type is ex:Food]/rdfs:label[@es]"
    

**Reverse Property Selections**

This is the reverse/inverse operation of the normal Property Selection.

Select all nodes connected to the current node via an incoming link, aka. go the specified link “backwards”:

    ^<URI>

**Recursive Selections**

Recursive selection will apply an selectore recursively. 

	(<SELECTOR>)*  //  zero-and-more 
	(<SELECTOR>)+  //  one-and-more 

**Intersections**

The intersection of several paths can be computed by using an intersection & between path elements: `PATH & PATH`. Where PATH is an arbitrary path selector.

    "foaf:interest & foaf:topic_interest"
