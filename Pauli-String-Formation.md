These files take in whatever and output the full quantum circuit as a sum of Pauli strings.

The Pauli string contains a sum of terms that have been simplified (identical terms combined, coefficients combined and also pseudo-alphabetical order).

Pauli terms were listed in a pseudo-alphabetical order, such that all terms (0) (0) (0) (1) (1) containing σx are listed first, followed by terms beginning in σy , σz , σx , σy , etc. Quantum circuits were first synthesised by converting each Pauli term to a CNOT ladder, in the order described. One can see by inspection that circuit reductions will often occur. Pairs of CNOT, Hadamard, or iRx+y(π) gates, which appear after placing CNOT ladders next to each other, can be eliminated as they cancel to unity. 

These Pauli strings are then compile into circuits (made into gates for the ladder operation) and optimized to get the lowest cnot count.