### OWL classes handling
```java
public static void main(String[] args) throws BrainException {

  //Creates a Brain object, containing an empty knowledge base.
  Brain brain = new Brain();
  
  //Add a new class called 'Nucleus' to the knowledge base.
  brain.addClass("Nucleus");
  
  //An exception will be thrown (BadNameException)
  //because the name is not encodable as a URI (blank spaces are not allowed).
  brain.addClass("Blood Coagulation");
  
  //Retrieves a class previously added to the knowledge base.
  OWLClass nucleus = brain.getOWLClass("Nucleus");
  
  //An error will be thrown (NonExistingClassException)
  //because the class in unknown in the knowledge base.
  brain.getOWLClass("Cell");
  
  //An exception (ExistingClassException) will be thrown because
  //the class already exists in the knowledge base.
  brain.addClass("Nucleus");
}
```

### OWL object properties handling
```java
public static void main(String[] args) throws BrainException {

  Brain brain = new Brain();  
  brain.addClass("Cellular-Component");
  
  //Add an object property
  brain.addObjectProperty("part-of");
  
  //Make an object property transitive
  brain.transitive("part-of");
  
  //Make an object property reflective
  brain.reflective("part-of");
  
  //Declare domain for the property
  brain.domain("part-of", "Cellular-Component");
  
  //Declare range for the property
  brain.range("part-of", "Cellular-Component");
  
  brain.addObjectProperty("regulates");
  brain.addObjectProperty("positively-regulates");
  
  //Declare a that the 'positively-regulates' object property
  //is a sub-property of the 'regulates' property
  brain.subPropertyOf("positively-regulates", "regulates");
  
  //Declare chained properties. Here the chain expressed
  //is 'regulates o part-of' --> 'regulates'
  brain.chain("regulates o part-of", "regulates");  
}
```

### OWL data properties handling
```java
public static void main(String[] args) throws BrainException {

  Brain brain = new Brain();
  
  //Declare the OWL data property
  brain.addDataProperty("has-id");
  
  //Declare the property as functional 
  brain.functional("has-id");
  
  //Declare the range of the property using XML data type
  //here for instance: http://www.w3.org/2001/XMLSchema#integer
  brain.range("has-id", brain.INTEGER);
  
  //Declare the domain of the property
  brain.domain("has-id", "Thing");
}
```

### OWL annotation properties handling
```java
public static void main(String[] args) throws BrainException {

  Brain brain = new Brain();
  brain.addClass("BRAIN01");
  
  //Label the class using rdfs:label
  brain.label("BRAIN01", "This is the content of the label");
  
  //Label the class using rdfs:comment
  brain.comment("BRAIN01", "This is a useless comment");
  
  //Add a custom annotation property
  brain.addAnnotationProperty("creator");
  
  //Annotate the class with 
  brain.annotation("BRAIN01", "creator", "Bob Marley");
  
}
```

### File handling
```java
public static void main(String[] args) throws BrainException {

  Brain brain = new Brain();
  brain.addClass("Nucleus");
  
  //Save the ontology at the specified path
  brain.save("your/path/knowledge-base.owl");
}
```

The default prefix for the classes is 'brain#'. The default ontology IRI is 'brain.owl'.
The ontology is formated using Manchester OWL syntax.
```xml
Prefix: xsd: <http://www.w3.org/2001/XMLSchema#>
Prefix: owl: <http://www.w3.org/2002/07/owl#>
Prefix: : <brain#>
Prefix: xml: <http://www.w3.org/XML/1998/namespace>
Prefix: rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
Prefix: rdfs: <http://www.w3.org/2000/01/rdf-schema#>

Ontology: <brain.owl>

Class: Nucleus
```

It is possible to modify the default prefix by passing it to the constructor:
```java
public static void main(String[] args) throws BrainException {

  //Specifiy a custom prefix (argument 1) and a custom IRI for
  //the ontology (where the ontology will be located on the web). 
  Brain brain = new Brain("htt://www.example.org/", "http://www.example.org/demo.owl");
  brain.addClass("Nucleus");
  brain.save("your/path/knowledge-base.owl");
}

```

Notice that the prefix changed in the file:
```xml
Prefix: : <http://www.example.org/>

Ontology: <http://www.example.org/demo.owl>

Class: Nucleus
```

### Assigning a prefix to your ontology
```java
//The first parameter is the prefix (has to finish by either '/' or '#')
//The second parameter is the ontology IRI
Brain brain = new Brain("http://www.example.org/", "http://www.example.org/demo.owl");
```