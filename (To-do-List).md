1. Cirq circuit production fix and write out optimisation process for cirq in wiki 

- what to do when the term is not Hermitian (coefficient is complex)

From the paper:
Non-Hermitian terms (i.e. Pauli strings with an imaginary coefficient) cancel out when we consider the sum  
\[
\alpha \, |l\rangle \langle l'| \;+\; \alpha^{*} \, |l'\rangle \langle l|.
\]

- is this to do with taking the hermitian conjugate?
- qiskit does not seem to mind the complex coefficients...

2. CNOT counts and plots for Cirq for all encodings

3. Repeat for Qiskit implementation

4. Repeat for paper intuition

5. Repeat for paper equation

6. Cleanly write out the intuition of the CNOT ladder

7. Clean up the README (use it for the paper)
