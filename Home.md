# Welcome to the QCSimulationPackage wiki!

This page aims to provide some information about the modules of the QC (Quantum Circuit) classes.

First, when initializing either **QCircuit** or **QCChain**, we can specify the number of qubits in our system (if not specifies, we have a single qubit) like so:
> qlearn = QCircuit(10) # initializing 10 qubits

Now we have 10 qubits that can be simulated. Warning: do not use too many qubits, otherwise you're computer may take too much time to perform the necessary calculations.