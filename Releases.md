### 1.5.1-SNAPSHOT (in progress)
- TODO: getEntity should also deal with external classes
- TODO: It should be possible to run query from any type of annotations and not only labels
- TODO doc for Jaccard similarity
- TODO documentation for `learnAndDisambiguate()`

### 1.5 - March 2014
- Update to OWL-API from 3.4.2 to 3.4.10
- Update ELK reasoner from 0.3.2 to 0.4.1
- Update build target to Java 1.7
- `getAnnotations()` implemented to retrieve arrays of annotation values.

### 1.4.2 - June 18, 2013
- Named individuals handling, as in ELK 0.3.2:
- Type (class) assertion
- Object property assertion (facts or triples)
- Instances retrieval via reasoning
- Documentation about individuals
- Implementation of semantic similarity measure: Jaccard coefficient

### 1.4.1 - March 4, 2013
- Updated to Elk 0.3.2 - Fixed an issue causing a deadlock with many workers in the saturation stage.
- Updated dependencies for OWL API to v.3.4.2.
- Rewording on the website + wiki
- Fixed a bug with `flush()` for axioms

### 1.4 - January 11, 2013
- Javadoc extended
- Constructor from ontology implemented (requirement from VFB)
- Bug fixed while removing the external entities.
- GetSub/Super/Equivalent classes are now synchronized in order to better match web server requirements
and consistency.
- Fixed problem in `classify()`
- Javadoc available on GitHub site
- It is possible to `learn()` a brain now
- Class expression can be expressed with their `rdfs:label` for queries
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
