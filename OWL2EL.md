http://www.w3.org/TR/owl-primer/

[DL primer](https://raw.github.com/wiki/loopasam/Brain/DL-primer.pdf)
[OWL2 profiles](https://raw.github.com/wiki/loopasam/Brain/OWL2-profiles-primer.pdf)

+ primer DL + OWL 2 profiles

<table>
    <tr>
       <th></th>
        <th>Description Logic (DL) Semantics</th>
        <th>Description Logic (DL) Syntax</th>
        <th>OWL Functional-Style Syntax</th>
        <th>OWL Manchester Syntax</th>
        <th>Example of Brain Implementation</th>
    </tr>
    <tr>
        <td>atomic concept</td>
        <td>AI</td>
        <td>A</td>
        <td>Declaration(Class(A))</td>
        <td>Class: A</td>
        <td>brain.addClass("A")</td>
    </tr>
    <tr>
        <td>intersection</td>
        <td>C∩DI</td>
        <td>C⊓DA</td>
        <td>ObjectIntersectionOf(C D)</td>
        <td>C and D</td>
        <td>brain.equivalentClasses("A", "C and D")</td>
    </tr>
    <tr>
        <td>union</td>
        <td>C∩DI</td>
        <td>C⊔D</td>
        <td>ObjectUnionOf(C D)</td>
        <td>C or D</td>
        <td>Not supported</td>
    </tr>
      <tr>
        <td>complement</td>
        <td>∆I \ CI</td>
        <td>¬C</td>
        <td>ObjectComplementOf(C)</td>
        <td>not C</td>
        <td>Not supported</td>
    </tr>
</table>