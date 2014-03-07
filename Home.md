**Brain** helps you to quickly and easily buid OWL ontologies and knowledge bases. It aims at bridging the gap
 between graphical user interfaces (GUI) such as [Protege](http://protege.stanford.edu/) and the 
 [OWL-API](http://owlapi.sourceforge.net/).

The library is
useful to develop Semantic Web applications and particularly suited for the biomedical domain.
Brain wraps the interaction with the OWL-API an relies on [Elk](http://elk-reasoner.googlecode.com/) 
for reasoning tasks.
 
[Documentation](https://github.com/loopasam/Brain/wiki) | [Website](http://loopasam.github.com/Brain/) |
[Issues](https://github.com/loopasam/Brain/issues) | [Feedback](http://samuelcroset.com/contact)
| [Reference](https://github.com/loopasam/Brain/wiki/Reference) | [Examples](https://github.com/loopasam/Brain/wiki/Examples) | 
[OWL 2 EL](https://github.com/loopasam/Brain/wiki/OWL-2-EL) 
| [Presentation](http://loopasam.github.com/Brain/presentation/brain-presentation.html#1)
| [Javadoc](http://loopasam.github.com/Brain/javadoc/)

**Author:** [Samuel Croset](http://www.samuelcroset.com)

**Version:** 1.5.1 ([release notes](https://github.com/loopasam/Brain/wiki/Releases))

**Release date version:** March 2014

**Licence:** [Apache License 2.0](http://www.apache.org/licenses/LICENSE-2.0). The OWL-API and ELK are available under the same licensing.

**Questions and problems:** [Stack Overflow](http://stackoverflow.com/tags/owl/info) with tag `owl`.

**Publication and citation:** [Brain: biomedical knowledge manipulation.](http://bioinformatics.oxfordjournals.org/content/29/9/1238.long)

## Installation

### Local

Download the `.jar` file from the [website](http://loopasam.github.com/Brain/) and add it to your classpath.

### Maven

The library is available from the [Central Repository](http://search.maven.org/#search%7Cga%7C1%7Cbrain). Add the following to your `pom.xml`:

```xml
<dependency>
  <groupId>uk.ac.ebi.brain</groupId>
  <artifactId>Brain</artifactId>
  <version>1.5.1</version>
</dependency>
```

## Core concepts

**Brain** is a [facade](http://en.wikipedia.org/wiki/Facade_pattern) for the [OWL-API](http://owlapi.sourceforge.net/), wrapping 
the [Elk reasoner](https://code.google.com/p/elk-reasoner/) for reasoning task, such as query or consistency checking. 
**Brain** has been designed with biomedical knowledge in mind, which can expressed as an OWL ontology or knowledge-base. In this domain, 
knowledge bases are usually very large 
and mostly focused on the [TBox](http://en.wikipedia.org/wiki/Tbox) (lots of classes, few instances). Biomedical ontologies are therefore very often
following an [OWL 2 EL](http://www.w3.org/TR/owl2-profiles/#OWL_2_EL) profile, suitable for fast reasoning (decidable in polynomial time). The initial goal 
of **Brain** is to provide a simplified interaction with the OWL-API. Classes and expressions are entered using the 
intuitive [Manchester syntax](http://www.co-ode.org/resources/reference/manchester_syntax/). In order to understand how to program using **Brain**, you
 should understand the following core concepts:

### Unique ontology

Basically, a instance of a **Brain** object hold a reference to only one ontology (also called knowledge-base). You can of course import some external ontologies,
 refer to external terms, but at the end it will resolve to only one ontology.
 
### Unique names

The names of OWL entities handled by a **Brain** object have to be unique. This is motivated by the fact that **Brain** hides as much as possible the cumbersome
 interaction with prefixes, IRI and URIs. Everything resolves to names.

### Typeless

The interaction with the ontology is done via strings (type-less). Expressions and queries are formulated in Manchester syntax. 
It results in less and more explicit code.

### Error-handling driven

Because the interaction with **Brain** is built around strings rather than Java objects, special care has to be put on exception handling, in order 
to preserve the consistency. **Brain** throws a lot of possible exceptions, depending the type of operation you want to carry. All exceptions are
subclasses of `BrainException`.

### Example of axiom implemented using Brain

Natural language: `A nucleus is part of some cells.`

Description Logic: `Nucleus ⊆ ∃part-of.Cell`

OWL (Manchester syntax): `Nucleus subClassOf part-of some Cell`

**Brain** implementation:
```java
//Main method - All exceptions are thrown (BrainException)
public static void main(String[] args) throws BrainException {
  //You will always need a Brain object
  Brain brain = new Brain();
  //Add the OWL classes
  brain.addClass("Nucleus");
  brain.addClass("Cell");
  //Add the OWL object property
  brain.addObjectProperty("part-of");
  //Assert the axiom
  brain.subClassOf("Nucleus", "part-of some Cell");
}
```

Serialised ontology:
```xml
Prefix: xsd: <http://www.w3.org/2001/XMLSchema#>
Prefix: owl: <http://www.w3.org/2002/07/owl#>
Prefix: : <brain#>
Prefix: xml: <http://www.w3.org/XML/1998/namespace>
Prefix: rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
Prefix: rdfs: <http://www.w3.org/2000/01/rdf-schema#>

Ontology: <brain.owl>

ObjectProperty: part-of

Class: owl:Thing
    
Class: Cell

Class: Nucleus

    SubClassOf: 
        part-of some Cell
```

## Documentation and examples

If you want to know more about Description Logic or OWL 2 EL, you can visit [this page](./wiki/OWL-2-EL).
The best way to learn **Brain** is via the [examples provided](./wiki/Examples). 
There is also a [reference](./wiki/Reference) summarising the methods as well as [a big table](./wiki/OWL-2-EL) comparing OWL with Description Logic. 
If you think that a feature is missing or if you need some more help, feel free to [contact me](http://samuelcroset.com/contact).

## Credits

Thanks to [pagekite](https://pagekite.net/) for supporting the debug and development of the library by providing a free account.
