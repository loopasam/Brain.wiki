http://www.w3.org/TR/owl2-profiles/#OWL_2_EL

2 OWL 2 EL

The OWL 2 EL profile [EL++,EL++ Update] is designed as a subset of OWL 2 that

is particularly suitable for applications employing ontologies that define very large numbers of classes and/or properties,
captures the expressive power used by many such ontologies, and
for which ontology consistency, class expression subsumption, and instance checking can be decided in polynomial time.
For example, OWL 2 EL provides class constructors that are sufficient to express the very large biomedical ontology SNOMED CT [SNOMED CT].

2.1 Feature Overview

OWL 2 EL places restrictions on the type of class restrictions that can be used in axioms. In particular, the following types of class restrictions are supported:

existential quantification to a class expression (ObjectSomeValuesFrom) or a data range (DataSomeValuesFrom)
existential quantification to an individual (ObjectHasValue) or a literal (DataHasValue)
self-restriction (ObjectHasSelf)
enumerations involving a single individual (ObjectOneOf) or a single literal (DataOneOf)
intersection of classes (ObjectIntersectionOf) and data ranges (DataIntersectionOf)
OWL 2 EL supports the following axioms, all of which are restricted to the allowed set of class expressions:

class inclusion (SubClassOf)
class equivalence (EquivalentClasses)
class disjointness (DisjointClasses)
object property inclusion (SubObjectPropertyOf) with or without property chains, and data property inclusion (SubDataPropertyOf)
property equivalence (EquivalentObjectProperties and EquivalentDataProperties),
transitive object properties (TransitiveObjectProperty)
reflexive object properties (ReflexiveObjectProperty)
domain restrictions (ObjectPropertyDomain and DataPropertyDomain)
range restrictions (ObjectPropertyRange and DataPropertyRange)
assertions (SameIndividual, DifferentIndividuals, ClassAssertion, ObjectPropertyAssertion, DataPropertyAssertion, NegativeObjectPropertyAssertion, and NegativeDataPropertyAssertion)
functional data properties (FunctionalDataProperty)
keys (HasKey)
The following constructs are not supported in OWL 2 EL:

universal quantification to a class expression (ObjectAllValuesFrom) or a data range (DataAllValuesFrom)
cardinality restrictions (ObjectMaxCardinality, ObjectMinCardinality, ObjectExactCardinality, DataMaxCardinality, DataMinCardinality, and DataExactCardinality)
disjunction (ObjectUnionOf, DisjointUnion, and DataUnionOf)
class negation (ObjectComplementOf)
enumerations involving more than one individual (ObjectOneOf and DataOneOf)
disjoint properties (DisjointObjectProperties and DisjointDataProperties)
irreflexive object properties (IrreflexiveObjectProperty)
inverse object properties (InverseObjectProperties)
functional and inverse-functional object properties (FunctionalObjectProperty and InverseFunctionalObjectProperty)
symmetric object properties (SymmetricObjectProperty)
asymmetric object properties (AsymmetricObjectProperty)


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