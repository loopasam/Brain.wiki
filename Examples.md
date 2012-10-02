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
  
  //Assert domain relationship for the property
  brain.domain("part-of", "Cellular-Component");
  
  //Assert range relationship for the property
  brain.range("part-of", "Cellular-Component");
}
```

### Assigning a prefix to your ontology
```java
//The first parameter is the prefix (has to finish by either '/' or '#')
//The second parameter is the ontology IRI
Brain brain = new Brain("http://www.example.org/", "http://www.example.org/demo.owl");
```