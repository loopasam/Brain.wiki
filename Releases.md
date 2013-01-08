### 1.4-SNAPSHOT (in progress)
- Still to do: Doc for Javadoc in fixing the latest TODOs in code. Modifying also the text in the
home page to make it more web application oriented. Then releasing the 1.4. Put an example with
inconsistent classes while retrieving subclasses (subclasses "G" = 3)

***

- Constructor from ontology implemented (requirement from VFB)
- Bug fixed while removing the external entities.
- GetSub/Super/Equivalent classes are now synchronized in order to better match web server requirements
and consistency.
- Fixed problem in `classify()`
- Javadoc available on GitHub site
- It is possible to `learn()` a brain now
- Class expression can be expressed with their rdfs:label for queries
- Prefixes are conserved while using learn()

### 1.3 - December 4, 2012
- Fixed a memory leak coming from the classify() method.

### 1.2 - November 6, 2012
- Fixed a memory leak coming from the bidishortformMapper.
- Add the knows() method series.
- Fixed bug on learn() method when integrated ontologies.

### 1.1 - October 12, 2012
- Performance improved for multiple consecutive queries.
- Control over Elk threading: It's possible to set the number of workers assigned for the classification.
- `sleep()` method added to free the resources used by the reasoner. Could lead to performance drawbacks as 
the ontology has to be re-classified.