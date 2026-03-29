- Cirq circuit production fix and write out optimisation process for cirq in wiki 

- CNOT counts and plots for Cirq for all encodings

- Repeat for Qiskit implementation

- Repeat for paper intuition

- Repeat for paper equation

- Cleanly write out the intuition of the CNOT ladder

- Calculate CNOT counts for:

1. Equation in the paper (naive)
2. Optimization 'described' in the paper and attempted to be implemented here
3. Optimization via cirq (note: I used cirq as well as qiskit as in the OpenFermion paper
for the QubitOPerator class, qiskit wasn't explicitly listed as compatible... although 
seems to be okay)
4. Optimization via qiskit

- Clean up the README (use it for the paper)
