Anno4j's persistence and querying can be enhanced with a transactional behaviour. This means that the library runs their commands in atomic units of work. Consequenctly, one array of commands is either fully executed (*commited*) or not at all (*rolled back*). This enables the database to be consistent at every possible time.

Many of Anno4j's basic methods are set to auto-commit, but it also supports the *createTransaction()* method to create a transaction of your own, which needs to be started, and then committed or rolled back manually in order to have effect.

An exemplary code snippet can be seen here (note that the begin and commit of the transaction are essential!):

```java
	Anno4j anno4j = new Anno4j();
	
	Transaction transaction = anno4j.createTransaction();
	transaction.begin();
	
	// Create and query different things over the transaction
	transaction.createObject(...);
	QueryService qs = transaction.createQueryService();
	
	transaction.commit();
```

### Graph Context

Anno4j does support the RDF graph functionality which uses subgraphs and turns triples into quadruples to allow further structuring of ones data in a more fine-grained way. This can be done either at the Anno4j object or at the Transaction object directly. Two out of the four *createObject(...)* methods of the Anno4j class support an URI parameter called *context* which is uzilised for the subgraph. The Transaction class supports a *setAllContexts(URI context)* method to set a subgraph for the whole transaction.

```java
	URI uri = new URIImpl("http://www.somePage.com/");

	Annotation annotation = anno4j.createObject(Annotation.class, uri);
	
	Transaction transaction = anno4j.createTransaction();
	transaction.setAllContexts(uri);
```