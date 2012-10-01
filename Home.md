http://www.w3.org/TR/owl2-profiles/#OWL_2_EL

# Brain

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

### Maven

## Core concept

## Examples

### Population of the knowledge-base

```java
Brain brain = new Brain();
brain.addClass("A");
brain.addClass("B");
brain.subClassOf("A", "B");
```