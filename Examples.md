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
  brain.annotation("A", "definitionCorrupted", "this is the definition of the entity");
  
  //Declare the domain of the property
  brain.domain("has-id", "Thing");
}
```

### Assigning a prefix to your ontology
```java
//The first parameter is the prefix (has to finish by either '/' or '#')
//The second parameter is the ontology IRI
Brain brain = new Brain("http://www.example.org/", "http://www.example.org/demo.owl");
```