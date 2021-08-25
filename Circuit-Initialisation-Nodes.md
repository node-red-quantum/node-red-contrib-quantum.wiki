## Quantum Circuit 

<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/quantum-circuit/node-appearance.png" alt="Node appearance" width="150px"/>
<br /><br />

**This node initialises a quantum circuit.**
<br /><br />

To use this node, first select whether you wish to build a circuit with:
<ul>
    <li><b>Bits only</b> &#8594; qubits & classical bits</li>
    <li><b>Registers & Bits</b> &#8594; quantum & classical registers storing qubits and classical bits respectively</li>
</ul>
Registers are used to group bits with the same role together
for circuit structuring purposes.
<br /><br />
Then, you must inform the number of:
<ul>
    <li>Qubits & Classical bits in <b>Bits only</b> mode</li>
    <li>Quantum & Classical registers in <b>Registers</b> mode</li>
</ul>
This will define the number of outputs of the <i>Quantum Circuit</i> node. 
<br/><br/>
In fact, the node will generate and output:
<ul>
    <li>Qubit objects in <b>Bits only</b> mode: to flow through the quantum gate nodes of the algorithm
    <li>Register objects in <b>Registers</b> mode: must be connected to <i>Quantum Register</i> & <i>Classical Register</i> nodes</li>
</ul>
<br />
By default, qubits are initialised in the '0 state'. <br/>
To initialise the qubits in a specific state ('0' or '1'), you can pass a binary string in <code>msg.payload.binaryString</code> 
to the <i>Quantum Circuit</i> node. The string must have a length equal to the total number of qubits in the circuit: 1 bit 
initialises 1 qubit (e.g. '001101' for a 6 qubits circuit). <br />
The first (visually higher) qubit will be set according to the first bit of the string, second higher qubit by the second bit, etc. 
<br /><br />
Classical bits, either in a register or as individual bits, are crucial in a quantum circuit to store the result of qubit measurements.
<br />

### Input
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/quantum-circuit/input.png" alt="Node input" width="650px"/><br />

### Output
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/quantum-circuit/output.png" alt="Node output" width="650px"/><br />

<a href="https://qiskit.org/documentation/stubs/qiskit.circuit.QuantumCircuit.html">Quantum Circuit - Qiskit documentation</a>
<br /><br />






## Quantum Register

<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/quantum-register/node-appearance.png" alt="Node appearance" width="150px"/>
<br /><br />

**This node implements a quantum register, storing a given number of qubits, and outputs the corresponding qubit objects.** 
<br /><br />

To use this node, specify the number of qubits to be stored in the quantum register and 
connect it to an output of the <i>Quantum Circuit</i> node in 'Register' mode.
<br /><br />
Please be aware that the number of <i>Quantum Register</i> and <i>Classical Register</i> nodes must match 
the numbers specified in the <i>Quantum Circuit</i> node's properties.
<br />

### Input
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/quantum-register/input.png" alt="Node input" width="650px"/><br />

### Output
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/quantum-register/output.png" alt="Node output" width="650px"/><br />

<a href="https://qiskit.org/documentation/stubs/qiskit.circuit.QuantumRegister.html#qiskit.circuit.QuantumRegister">Quantum Register - Qiskit documentation</a>
<br /><br />





## Classical Register

<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/classical-register/node-appearance.png" alt="Node appearance" width="150px"/>
<br /><br />

**This node implements a classical register, storing a given number of classical bits.**
<br /><br />

To use this node, specify the name of the register, the number of bits to be stored and 
connect it to an output of the <i>Quantum Circuit</i> node in 'Register' mode.
<br /><br />
This node does not output anything. The classical bit structure of the quantum circuit is simply saved to be used later on.<br />
Classical bits, either in a register or as individual bits, are crucial in a quantum circuit to store the result of qubit measurements.
<br /><br />
Please be aware that the number of <i>Quantum Register</i> and <i>Classical Register</i> nodes must match 
the numbers specified in the <i>Quantum Circuit</i> node's properties.
<br />

### Input
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/classical-register/input.png" alt="Node input" width="650px"/><br />

<a href="https://qiskit.org/documentation/stubs/qiskit.circuit.ClassicalRegister.html#qiskit.circuit.ClassicalRegister">Classical Register - Qiskit documentation</a>
<br /><br />
