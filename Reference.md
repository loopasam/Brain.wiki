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

## I/O
- Loading an ontology: `brain.learn("http://www.example.org/ontologyToLoad.owl")`