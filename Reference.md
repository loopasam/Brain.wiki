## I/O
- Creating an instance of Brain: `Brain brain = new Brain();`
- Creating an instance of Brain with a special prefix and ontology IRI: `Brain brain = new Brain("http://www.example.org/", "http://www.example.org/demo.owl");` 
- Loading an ontology from an URI or a local file: `brain.learn("http://www.example.org/ontologyToLoad.owl");`
- Loading the axioms from another Brain instance: `brain1.learn(brain2);`
- Saving an ontology in Manchester syntax: `brain.save("your/path/ontology.owl");`
- Declaring a shortcut for a prefix: `brain.prefix("http://www.example.org/", "example");`
- Specifying the number of workers (threads) for Elk: `Brain brain = new Brain("http://www.example.org/", "http://www.example.org/demo.owl", 4);`
- Creating an instance of Brain from an OWLOntology object: `Brain brain = new Brain(OWLOntology);`

## OWL entities handling
### OWL classes handling
- Adding a class to the knowledge-base: `brain.addClass("MyClass");`
- Adding a class from an external ontology to the knowledge-base: `brain.addClass("http://example.org/ExternalClass");`
- Retrieving an existing class from the knowledge-base: `brain.getOWLClass("MyClass")`

### OWL object properties handling
- Adding an object property to the knowledge-base: `brain.addObjectProperty("MyObjectProperty");`
- Adding an object property from an external ontology to the knowledge-base: `brain.addObjectProperty("http://example.org/ExternalObjectProperty");`
- Retrieving an existing object property from the knowledge-base: `brain.getObjectProperty("MyObjectProperty")`

### OWL data properties handling
- Adding a data property to the knowledge-base: `brain.addDataProperty("MyDataProperty");`
- Adding a data property from an external ontology to the knowledge-base: `brain.addDataProperty("http://example.org/ExternalDataProperty");`
- Retrieving an existing data property from the knowledge-base: `brain.getDataProperty("MyDataProperty")`

### OWL annotation properties handling
- Adding an annotation property to the knowledge-base: `brain.addAnnotationProperty("MyAnnotationProperty");`
- Adding an annotation property from an external ontology to the knowledge-base: `brain.addAnnotationProperty("http://example.org/ExternalAnnotationProperty");`
- Retrieving an existing annotation property from the knowledge-base: `brain.getDataProperty("MyAnnotationProperty")`

## Axioms declaration
### OWL class axioms declaration
- Declaring a subClassOf axiom: `brain.subClassOf("MySubClass", "MySuperClass");`
- Declaring two classes as equivalent: `brain.equivalentClasses("MyFirstClass", "MySecondClass");`
- Declaring two classes as disjoint: `brain.disjointClasses("MyFirstClass", "MySecondClass");`

### OWL object property axioms declaration
- Declaring the object property as transitive: `brain.transitive("MyObjectProperty");`
- Declaring the object property as reflexive: `brain.reflexive("MyObjectProperty");`
- Declaring the domain of an object property: `brain.domain("MyObjectProperty", "MyDomain");`
- Declaring the range of an object property: `brain.range("MyObjectProperty", "MyRange");`
- Declaring two object properties as equivalent: `brain.equivalentProperties("MyFirstObjectProperty", "MySecondObjectProperty");`
- Declaring an object property as sub-property of another one: `brain.subPropertyOf("MySubObjectProperty", "MySuperObjectProperty");`
- Declaring some chained properties: `brain.chain("MyFirstObjectProperty o MySecondObjectProperty", "MyResultingObjectProperty");`

### OWL data property axioms declaration
- Declaring the data property as functional: `brain.functional("MyDataProperty");`
- Declaring the domain of a data property: `brain.domain("MyDataProperty", "MyDomain");`
- Declaring the range of a data property: `brain.range("MyDataProperty", brain.INTEGER);`
- Built-in data property ranges: `INTEGER`, `FLOAT`, `BOOLEAN`.
- Declaring two data properties as equivalent: `brain.equivalentProperties("MyFirstDataProperty", "MySecondDataProperty");`
- Declaring a data property as sub-property of another one: `brain.subPropertyOf("MySubDataProperty", "MySuperDataProperty");`

### OWL annotation property axioms declaration
- Asserting the value of an annotation property for an OWL entity: `brain.annotation("MyEntity", "MyAnnotationProperty", "MyValue");`
- Asserting the value of rdfs:label of an OWL entity: `brain.label("MyEntity", "MyValue");`
- Asserting the value of rdfs:comment of an OWL entity: `brain.comment("MyEntity", "MyValue");`
- Asserting the value of rdfs:isDefinedBy of an OWL entity: `brain.isDefinedBy("MyEntity", "MyValue");`
- Asserting the value of rdfs:seeAlso of an OWL entity: `brain.seeAlso("MyEntity", "MyValue");`

## Queries

### Resources management
- Put the reasoner into sleep. Should be done when queries are done: `brain.sleep();`
- Checks if a class is already present: `brain.knowsClass("MyClass");`
- Checks if an object property is already present: `brain.knowsObjectProperty("MyClass");`
- Checks if a data property is already present: `brain.knowsDataProperty("MyClass");`
- Checks if an annotation property is already present: `brain.knowsAnnotationProperty("MyClass");`

### OWL class queries
- Retrieving the subclasses of an expression (thread-safe): `brain.getSubClasses("MyObjectProperty some MyClass", true);`
- Retrieving the super classes of an expression (thread-safe): `brain.getSuperClasses("MyObjectProperty some MyClass", true);`
- Retrieving the equivalent classes of an expression (thread-safe): `brain.getEquivalentClasses("MyObjectProperty some MyClass");`

### OWL label class queries
- Retrieving the subclasses of an expression (thread-safe) using `rdfs:label` values: `brain.getSubClassesFromLabel("MyObjectPropertyLabel some MyClassLabel", true);`
- Retrieving the super classes of an expression (thread-safe) using `rdfs:label` values: `brain.getSuperClassesFromLabel("MyObjectPropertyLabel some MyClassLabel", true);`
- Retrieving the equivalent classes of an expression (thread-safe) using `rdfs:label` values: `brain.getEquivalentClassesFromLabel("MyObjectPropertyLabel some MyClassLabel");`

### Annotation queries
- Retrieving the value of rdfs:label of an OWL entity: `brain.getLabel("MyEntity");`
- Retrieving the value of rdfs:comment of an OWL entity: `brain.getComment("MyEntity");`
- Retrieving the value of rdfs:seeAlso of an OWL entity: `brain.getSeeAlso("MyEntity");`
- Retrieving the value of rdfs:isDefinedBy of an OWL entity: `brain.getIsDefinedBy("MyEntity");`
- Retrieving the value of a custom annotation of an OWL entity: `brain.getAnnotation("MyClass", "MyCustomAnnotationProperty");`
- Retrieving the list of values of a custom annotation of an OWL entity: `brain.getAnnotations("MyClass", "MyCustomAnnotationProperty");`

### Logical tests
- Returns whether or not a class is the subclass of an other: `brain.isSubClass("SupposedSubClass", "SupposedSuperClass", true);`
- Returns whether or not a class is the super class of an other: `brain.isSuperClass("SupposedSuperClass", "SupposedSubClass", true);`

## Consistency checking
### OWL 2 EL profile checking
- Returns whether or not the ontology follows a OWL 2 EL profile: `brain.hasElProfile();`
- Returns the list of violations present in the ontology in regards to OWL 2 EL profile: `brain.getElProfileViolations();`

### Unsatisfiable Classes
- Returns the list of unsatisfiable classes present in the ontology: `brain.getUnsatisfiableClasses();`
