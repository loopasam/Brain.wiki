## Brain

Facade for typeless interaction with the OWL-API. Brain is designed for the manipulation of biomedical 
knowledge-bases expressed in [OWL 2 EL](http://www.w3.org/TR/owl2-profiles/#OWL_2_EL). 
The library relies on [Elk](http://elk-reasoner.googlecode.com/) for reasoning tasks.

**Version:** 1.0

**Release date version:** October 2012

**Author:** [Samuel Croset](http://www.samuelcroset.com)

**Documentation:** [Wiki](https://github.com/loopasam/Brain/wiki)

[Website](http://loopasam.github.com/Brain/) |
[Bug reports](https://github.com/loopasam/Brain/issues) | [Feedback](http://samuelcroset.com/contact)

## Installation

### Local

//TODO github site

### Maven

//TODO synchro with sonatype OSS

## Core concept

Brain is a [facade](http://en.wikipedia.org/wiki/Facade_pattern) for the [OWL-API](http://owlapi.sourceforge.net/), wrapping 
the [Elk reasoner](https://code.google.com/p/elk-reasoner/) for reasoning task, such as query or consistency checking. 
Brain has been designed with biomedical knowledge in mind. In this domain, knowledge bases are usually very large 
and mostly focused on the [TBox](http://en.wikipedia.org/wiki/Tbox) (mostly classes, very few instances). Biomedical ontologies are therefore very often
following an OWL 2 EL profile, suitable for fast reasoning (decidable in polynomial time).

The initial goal of Brain is to provide a simplified interaction with the OWL-API. Classes and expressions are entered using the 
[Manchester syntax](http://www.co-ode.org/resources/reference/manchester_syntax/).

In order to understand how to program using Brain, you should understand the following core concepts.

### Unique ontology

Basically, a instance of a Brain object hold a reference to only one ontology or one knowledge base. You can of course import some external ontologies,
 refer to external terms, but at the end it will resolve to only one ontology.

### Unique names

The names of OWL entities handled by a Brain object have to be unique, other

### Type-less interaction

### Error-handling driven

## Examples

```
Parent ≡ Person ⊓ ∃hasChild.Person
```

### Population of the knowledge-base

```java
Brain brain = new Brain();
brain.addClass("A");
brain.addClass("B");
brain.subClassOf("A", "B");
```