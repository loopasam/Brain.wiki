http://www.w3.org/TR/owl2-profiles/#OWL_2_EL

# OWL 2 EL

The OWL 2 EL profile [EL++,EL++ Update] is designed as a subset of OWL 2 that is particularly suitable for applications employing ontologies that define very large numbers of classes and/or properties,
captures the expressive power used by many such ontologies, and
for which ontology consistency, class expression subsumption, and instance checking can be decided in polynomial time.
For example, OWL 2 EL provides class constructors that are sufficient to express the very large biomedical ontology SNOMED CT [SNOMED CT].

## Feature Overview
```
Individual := NamedIndividual

ObjectPropertyExpression := ObjectProperty

ClassExpression :=
    Class | ObjectIntersectionOf | ObjectOneOf |
    ObjectSomeValuesFrom | ObjectHasValue | ObjectHasSelf |
    DataSomeValuesFrom | DataHasValue

ObjectOneOf := 'ObjectOneOf' '(' Individual ')'

DataRange := Datatype | DataIntersectionOf | DataOneOf

DataOneOf := 'DataOneOf' '(' Literal ')'

ClassAxiom := SubClassOf | EquivalentClasses | DisjointClasses

ObjectPropertyAxiom :=
    EquivalentObjectProperties | SubObjectPropertyOf |
    ObjectPropertyDomain | ObjectPropertyRange |
    ReflexiveObjectProperty | TransitiveObjectProperty

DataPropertyAxiom :=
    SubDataPropertyOf | EquivalentDataProperties |
    DataPropertyDomain | DataPropertyRange | FunctionalDataProperty
```