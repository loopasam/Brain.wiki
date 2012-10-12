### 1.1 - October 12, 2012
- Performance improved for multiple consecutive queries.
- Control over Elk threading: It's possible to set the number of workers assigned for the classification.
- `sleep()` method added to free the resources used by the reasoner. Could lead to performance drawbacks as 
the ontology has to be re-classified.