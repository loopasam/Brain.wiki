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
        <td>atomic concept</td>
        <td>A</td>
        <td>Declaration(Class(A))</td>
        <td>Class: A</td>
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
        <td>Not supported</td>
    </tr>
      <tr>
        <td>complement</td>
        <td>¬C</td>
        <td>ObjectComplementOf(C)</td>
        <td>not&nbsp;C</td>
        <td>Not supported</td>
    </tr>
     <tr>
        <td>top concept</td>
        <td>⊤</td>
        <td>owl:Thing</td>
        <td>owl:Thing</td>
        <td>brain.getOWLClass("Thing");</td>
    </tr>
</table>