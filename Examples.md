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
}
```

### Assigning a prefix to your ontology
```java
//The first parameter is the prefix (has to finish by either '/' or '#')
//The second parameter is the ontology IRI
Brain brain = new Brain("http://www.example.org/", "http://www.example.org/demo.owl");
```