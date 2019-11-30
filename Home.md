# Welcome to the QCSimulationPackage Wiki!

This page aims to provide some information about the modules of the QCircuit (Quantum Circuit) classes.

First, when initializing either **QCircuit** or **QCChain**, we can specify the number of qubits in our system (if not specified, we have a single qubit) like so:
> qlearn = QCircuit(10) # initializing 10 qubits

Now we have 10 qubits that can be simulated. Warning: do not use too many qubits, otherwise you're computer may take too much time to perform the necessary calculations.

Adding single qubit gates like the famous **X** (Not) or **H** (Hadamard) gate, is very straightforward. It's the same for both QCircuit and QCChain. We can specify on which qubit we want to apply the gate (default is the first one).
> qlearn.X() # adds an X gate to the first qubit

> qlearn.H(5) # adds an H gate to the fifth qubit

Similarly, adding a two qubit gate like **CNOT** (controlled X) is easy in both cases. We have to first specify the control (the qubit that is going to be evaluated) and the target (the qubit on which the X gate may be applied). There is a limitation however, *the control and target have to be next to each other*. This is due to the way the state is computed. Maybe this could be addressed in a next update.
> qlearn.CNOT() # when nothing is specified, this adds a CNOT on the first and second qubit

> qlearn.CNOT(7,6) # CNOT gate that evaluates the seventh qubit and acts on the sixth one
