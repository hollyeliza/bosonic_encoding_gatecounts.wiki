These files take in the QubitOperator object (sum of all of the ordered Pauli strings), appends to a circuit and then figures out how to order the gates such that you get cancellations and fewer cnots.

Cirq method

Qiskit method

Paper method

The circuit optimization was performed as follows. In the optimizer, every gate is represented in a data structure that contains its attributes, e.g. its inverse gate, its commutation properties with other gates, and whether it is a rotation gate. For each gate, the optimizer looks for an opportunity to cancel it with its inverse or merge it with another rotation gate by commuting it as far forwards and backwards as possible. The optimizer also looks for a limited set of commonly occurring patterns that allow for gate reductions. For the circuits used in this study, this pattern-searching allows us to reduce some sets of three CNOT gates to two: any gate sequence CNOT(i0,i1) × CNOT(i1 ,i2 ) × CNOT(i0 ,i1 ) is changed to the equivalent CNOT(i0 ,i2 ) × CNOT(i1 ,i2 ). Merging and cancelling gates, as well as this pattern-searching, are performed for several passes until the circuit converges.