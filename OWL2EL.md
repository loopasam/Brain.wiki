http://www.w3.org/TR/owl-primer/
http://www.w3.org/TR/owl2-profiles/#OWL_2_EL
[DL primer](https://raw.github.com/wiki/loopasam/Brain/DL-primer.pdf)
[OWL2 profiles](https://raw.github.com/wiki/loopasam/Brain/OWL2-profiles-primer.pdf)

<table>
    <tr>
       <th></th>
        <th>Description Logic (DL) Syntax</th>
        <th>OWL Functional-Style Syntax</th>
        <th>OWL Manchester Syntax</th>
        <th>Example of Brain Implementation</th>
    </tr>
    <tr>
    <th colspan="5">Individuals</th>
    </tr>
        <tr>
        <td>individual name</td>
        <td>a</td>
        <td>Declaration(NamedIndividual(a))</td>
        <td>Individual:&nbsp;a</td>
        <td>Not supported (To be implemented in a future version)</td>
    </tr>
    <tr>
    <th colspan="5">Roles</th>
    </tr>
    <tr>
        <td>atomic role</td>
        <td>R</td>
        <td>Declaration(ObjectProperty(P))</td>
        <td>ObjectProperty:&nbsp;P</td>
        <td>brain.addObjectProperty("P");</td>
    </tr>
     <tr>
    <th colspan="5">Concepts</th>
    </tr>
    <tr>
        <td>atomic concept</td>
        <td>A</td>
        <td>Declaration(Class(A))</td>
        <td>Class:&nbsp;A</td>
        <td>brain.addClass("A");</td>
    </tr>
    <tr>
        <td>intersection</td>
        <td>C⊓D</td>
        <td>ObjectIntersectionOf(C&nbsp;D)</td>
        <td>C&nbsp;and&nbsp;D</td>
        <td>brain.equivalentClasses("A",&nbsp;"C&nbsp;and&nbsp;D");</td>
    </tr>
    <tr>
        <td>union</td>
        <td>C⊔D</td>
        <td>ObjectUnionOf(C&nbsp;D)</td>
        <td>C&nbsp;or&nbsp;D</td>
        <td>Not supported (Not in EL profile)</td>
    </tr>
      <tr>
        <td>complement</td>
        <td>¬C</td>
        <td>ObjectComplementOf(C)</td>
        <td>not&nbsp;C</td>
        <td>Not supported (Not in EL profile)</td>
    </tr>
     <tr>
        <td>top concept</td>
        <td>⊤</td>
        <td>owl:Thing</td>
        <td>owl:Thing</td>
        <td>brain.getOWLClass("Thing");</td>
    </tr>
     <tr>
        <td>top concept</td>
        <td>⊥</td>
        <td>owl:Nothing</td>
        <td>owl:Nothing</td>
        <td>brain.getUnsatisfiableClasses();</td>
    </tr>
     <tr>
        <td>existential restriction</td>
        <td>∃R.C</td>
        <td>ObjectSomeValuesFrom(P C)</td>
        <td>P&nbsp;some&nbsp;C</td>
        <td>brain.subClassOf("X", "P some C");</td>
    </tr>
     <tr>
        <td>universal restriction</td>
        <td>∀R.C</td>
        <td>ObjectAllValuesFrom(P C)</td>
        <td>P&nbsp;only&nbsp;C</td>
        <td>Not supported (Not in EL profile)</td>
    </tr>
    <tr>
    <th colspan="5">Axioms</th>
    </tr>
    <tr>
    <th colspan="5">ABox (assertional axioms)</th>
    </tr>
     <tr>
        <td>concept assertion</td>
        <td>C(a)</td>
        <td>ClassAssertion(C a)</td>
        <td>Individual:&nbsp;a<br />Types:&nbsp;C</td>
        <td>Not supported (To be implemented in a future version)</td>
    </tr>
     <tr>
        <td>role assertion</td>
        <td>R(a, b)</td>
        <td>ObjectPropertyAssertion(P&nbsp;a&nbsp;b)</td>
        <td>Individual:&nbsp;a<br />Facts:&nbsp;R&nbsp;b</td>
        <td>Not supported (To be implemented in a future version)</td>
    </tr>
     <tr>
        <td>individual equality</td>
        <td>a≈b</td>
        <td>SameIndividual(a b)</td>
        <td>Individual:&nbsp;a<br />SameAs:&nbsp;b</td>
        <td>Not supported (To be implemented in a future version)</td>
    </tr>
     <tr>
        <td>individual inequality</td>
        <td>a≠b</td>
        <td>DifferentIndividuals(a b)</td>
        <td>Individual:&nbsp;a<br />DifferentFrom:&nbsp;b</td>
        <td>Not supported (To be implemented in a future version)</td>
    </tr>
    <tr>
    <th colspan="5">TBox (terminological axioms)</th>
    </tr>
     <tr>
        <td>concept inclusion</td>
        <td>C⊑D</td>
        <td>SubClassOf(C D)</td>
        <td>Class:&nbsp;C<br />SubClassOf:&nbsp;D</td>
        <td>brain.subClassOf("C",&nbsp;"D");</td>
    </tr>
</table>