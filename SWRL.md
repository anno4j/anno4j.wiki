# SWRL inference in Anno4j
*(Coming in 2.5)*

Anno4j comes with an inference engine for SWRL. This allows to encode expert knowledge into a set of rules and use them to automatically infer new knowledge from a RDF-graph.

## SWRL in a nutshell

A SWRL rule is an implication `r := a1 ∧ a2 ∧ ... ∧ am ⇒ b1 ∧ b2 ∧ ... ∧ bn` where the antecedent (called body) and the consequent (called head) are both conjunctions of atoms. It can be read as "If `a1 ∧ a2 ∧ ... ∧ am` holds on my data then also `b1 ∧ b2 ∧ ... ∧ bn` holds". The atoms are predicates which receive variables, individuals or literals as their arguments. Also all atoms must be of one of the following types:
- `C(x)` is a class atom meaning that `x` has the `rdf:type` `C`
- `P(x, y)` is a role atom meaning that `x` is related to `y` by property `P`
- `b(x1, x2, ...)` is a built-in atom which are predefined [here](https://www.w3.org/Submission/SWRL/#8)

If the body of a rule is empty it is considered always true. If the head is empty the body does never hold.

## Constraints placed on SWRL rules in Anno4j

The Anno4j inference engine for SWRL places some constraints on the SWRL rules used in order to ensure decidability and efficiency of reasoning. To understand those we need some brief definitions:

**DL-bound variables**
A variable is said to be DL-bound in a rule `r` if it occurs in at least one class or role atom of the body of `r`. Otherwise it's free.

**Computable variable**
A free variable `x` occurring in a built-in atom `b` is said to be computable by `b` if:
- Every other variable `y` in `b` is either DL-bound or is computable by another built-in `b'`.
- Computation for `b` is supported (see below)

**Dependent built-in**
A built-in `b` is dependent on `b'` if `b` has a computable variable that is computable by `b'` and not by `b`. (i.e. in precedural means `b'` needs to "compute" first such that the result can be used in `b`)

Now a SWRL rule `r := a ⇒ h` is supported if:
- `r` only uses OWL Lite constructs (classes/roles must be named)
- `a` contains at least one class or role atom
- Every built-in atom `b` in `a` has at most one variable that is computable by it
- `a` contains no free variables that are not computable
- The dependency relation of built-ins in `a` is cycle free
- `h` consists entirely of class and role atoms
- All variables of `h` are DL-bound or computable in `a`

## Using the SWRL inference engine

Now that everything that may be used is well defined, we can have a look at how to use the SWRL inference engine.
For this we need to instantiate `SWRLInferenceEngine`, which is tied to an `ObjectConnection` and a rule base.
To start the inference process simply call `executeSWRLRuleBase()`. The call returns after when no more information can be inferred. 
```java
// Get the connection:
ObjectConnection connection = anno4j.getObjectRepository().getConnection();

// Use all rules that are present in the triplestore:
SWRLInferenceEngine engine = new SWRLInferenceEngine(anno4j.findAll(Rule.class), connection);

// Start inference:
engine.executeSWRLRuleBase();
```

## Configuring the engine

### Limiting the number of rounds
Like with any rule system it can happen that the inference process does not terminate, because the inferred data lets the rules fire again and again. To prevent this you can set a limit on the number of executions round, which corresponds (at least in case of the default sequential conflict resolution (s.b.)) to the number of times each rule is checked. If this limit is reached the inference process  will terminate even if there could be still information inferred.
```java
engine.setMaxExecutionRounds(42); // Run max 42 rounds
```
By default the inference engine continues until no more inference can be done.

### Reordering of rules
Before a rule is checked, its atoms must be in a certain (optimized) order. `SWRLInferenceEngine` determines this order once per rule and overwrites the old one in the triplestore. This can be done because both orders are semantically equivalent. But in some cases you may want to prevent this (e.g. because the order of the atoms is important for understanding of the rules by humans). For this you can turn of storing of the optimized orders:
```java
engine.setStoreOptimizedOrders(false); // Don't store optimized orders in triplestore
engine.executeSWRLRuleBase(); // First call to this method!
```
Of course this must be done before a call to `executeSWRLRuleBase()`. Otherwise the orders are already overwritten. Also performance may be slightly worse because now the rules need to be optimized in every round.

## Advanced features

### Caching
The inference process first determines candidate solution for a certain prefix of the antecedent by using a SPARQL-query. The results can be cached such that other rules with the same prefix can use the values from the cache and don't need to query them again. So less expensive SPARQL-queries are needed, but the inference process might take some rounds longer (because information produced by rules isn't available until the next round). To disable caching use:
```java
engine.setUseCandidateCache(false);
```

### Conflict resolution strategy
Per default every rule in the rule base is fired once per round. But you can override this behaviour by providing your own `ConflictResolutionStrategy`.
```java
engine.setConflictResolutionStrategy(new MostSpecificStrategy()); // Now rules with more atoms in their body are preferred
```
In normal use cases you shouldn't need to change the strategy! But if you prioritize certain rules you can adopt it.

### Writing your own Built-ins
A lot of the predefined built-in functions are already implemented in `com.github.anno4j.schema.model.swrl.builtin`. But if you need some other built-in you can implement it.
A buitl-in implementation is a class which inherits `SWRLBuiltin` and has an `@SWRLBuiltinIri`-annotation.
Additionally it may be possible that the functionality of your built-in can also be expressed as SPARQL FILTER-queries. In this case you can implement `SPARQLSerializable` providing an appropriate SPARQL FILTER expression.
If your built-in should be capable of determining solutions for a computable variable please implement `Computation`.
The following class shows the implementation of the built-in `swrlb:equal` ignoring some Java-specifics:
```java
@SWRLBuiltinIri(SWRLB.EQUAL) // Defines the URI of the built-in implemented
public class SWRLBEqual extends SWRLBuiltin implements SPARQLSerializable, Computation {

    public SWRLBEqual(List<Object> arguments) { super(arguments); }

    /**
    * Returns whether the predicate holds for the given solution (which contains bindings for all variables).
    */
    @Override
    public boolean evaluate(Bindings bindings) {
        Object value1 = getParameterValue(0, bindings);
        Object value2 = getParameterValue(1, bindings);
        // Compare the values:
        return value1.equals(value2);
    }

    /**
    * Returns an FILTER expression expressing equity, i.e. "arg1 = arg2".
    */
    @Override
    public String asSPARQLFilterExpression() {
        // Translate arguments to SPARQL and construct expression:
        return getArgumentAsFilterExpression(0) + " = " + getArgumentAsFilterExpression(1);
    }

    /**
    * "Calculates" the value of a free variable by assigning y to x (if x is free) or x to y (if y is free).
    */
    @Override
    public SolutionSet solve(Bindings bindings) throws InfiniteResultException, IllegalArgumentException, UnderDeterminedSolutionException {
        SolutionSet solutions = new SolutionSet(); // Our result set. Will contain the solution
        // Get concrete values for x and y based on the given bindings:
        Object x = getParameterValue(0, bindings);
        Object y = getParameterValue(1, bindings);

        // Because of the way we've constrained SWRL rules, either x or y is still free:
        if (getArgument(0) instanceof Variable && !(getArgument(1) instanceof Variable)) { // x is free
            // Add a solution containing the given bindings and the additional binding for x (which is y):
            solutions.add(new Bindings(bindings, (Variable) getArgument(0), y));
        } else if (getArgument(1) instanceof Variable && !(getArgument(0) instanceof Variable)) { // y is free
            solutions.add(new Bindings(bindings, (Variable) getArgument(1), x)); // Add binding for y
        } else {
            throw new UnderDeterminedSolutionException(); // More than one variable was free
        }

        return solutions;
    }
```