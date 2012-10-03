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

### OWL object property axioms declaration

### OWL data property axioms declaration

### OWL annotation property axioms declaration

## I/O
- Loading an ontology: `brain.learn("http://www.example.org/ontologyToLoad.owl")`