## Qubit

<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/qubit/node-appearance.png" alt="Node appearance" width="150px"/>
<br /><br />

**This node can be used to improve & simplify the visual structure of the quantum flow.**
<br /><br />

This node can help identifying which wire correspond to which qubit, and
enhancing the circuit readability in case of large flows and overlapping nodes.
<br /><br />
This node does not affect the state of the input qubit. It only displays 
the qubit label under the node and passes the qubit as output.
<br/><br/>

### Input
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/qubit/input.png" alt="Node input" width="650px"/><br />

### Output
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/qubit/output.png" alt="Node output" width="650px"/>

<br /><br />



## Reset

<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/reset/node-appearance.png" alt="Node appearance" width="150px"/>
<br /><br />

**This node resets a qubit back to its initial state: the 0 state.**
<br /><br />

### Input
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/reset/input.png" alt="Node input" width="650px"/><br />

### Output
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/reset/output.png" alt="Node output" width="650px"/>

<a href="https://qiskit.org/documentation/stubs/qiskit.circuit.QuantumCircuit.html#qiskit.circuit.QuantumCircuit.reset">Reset qubit - Qiskit documentation</a>
<br/><br/>





## Barrier

<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/barrier/node-appearance.png" alt="Node appearance" width="150px"/>
<br /><br />

**This node can be used to control the order in which quantum gates are applied accross multiple qubits.**
**It can also be used to visually differentiate qubits objects when they flow through the same wire.**
<br /><br />

The barrier will wait until a specified number of qubit objects have arrived to the node, before they are sent further
along in the quantum circuit.
<br/><br/>
To do this, open the node properties and select the number of qubits objects
that the barrier node will be expecting, before allowing them to continue running.
<br/><br/>

### Input
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/barrier/input.png" alt="Node input" width="650px"/><br />

### Output
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/barrier/output.png" alt="Node output" width="650px"/>

<a href="https://qiskit.org/documentation/stubs/qiskit.circuit.QuantumCircuit.html#qiskit.circuit.QuantumCircuit.barrier">Barrier - Qiskit documentation</a>
<br /><br />





## SWAP

<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/swap/node-appearance.png" alt="Node appearance" width="150px"/>
<br /><br />

**The SWAP node swaps the states of the two input qubits.**
**Each qubit will keep the same label but will end up in the other qubit's state.**
<br /><br />

This node is mostly used for technical quantum backend reasons such as applying
a multiple qubits gate on two qubits that are physically too far in the quantum backend.
<br/><br/>
Such considerations are automatically handled by the quantum computing language to apply SWAP gates acccordingly, so that
the user does not have to worry about the physical position of qubits.
<br/><br/>

### Input
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/swap/input.png" alt="Node input" width="650px"/><br />

### Output
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/swap/output.png" alt="Node output" width="650px"/>

<a href="https://qiskit.org/textbook/ch-gates/more-circuit-identities.html#swapping">SWAP gate - Qiskit textbook</a><br/>
<a href="https://qiskit.org/documentation/stubs/qiskit.circuit.QuantumCircuit.html#qiskit.circuit.QuantumCircuit.swap">SWAP gate - Qiskit documentation</a>
<br/><br/>
