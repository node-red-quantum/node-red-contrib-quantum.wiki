## Quantum Circuit 

<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/quantum-circuit/node-appearance.png" alt="Node appearance" width="100"/>
<br /><br />
<p>
    This node initialises a quantum circuit. 
</p>
<p>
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
    <br /><br />
</p>

<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/quantum-circuit/input.png" alt="Node input" width="500"/><br />
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/quantum-circuit/output.png" alt="Node output" width="500"/>

<p> 
    <br />
    <a href="https://qiskit.org/documentation/stubs/qiskit.circuit.QuantumCircuit.html">Quantum Circuit - Qiskit documentation</a>
    <br /><br />
    <a href="https://flows.nodered.org/node/node-red-contrib-quantum">Node-RED Quantum documentation - Node-RED website</a><br/>
    <a href="https://www.npmjs.com/package/node-red-contrib-quantum">Node-RED Quantum documentation - NPM website</a>
    <br /><br />
</p>





## Quantum Register

<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/quantum-register/node-appearance.png" alt="Node appearance" width="100"/>
<br /><br />

<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/quantum-register/input.png" alt="Node input" width="500"/><br />
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/quantum-register/output.png" alt="Node output" width="500"/>






## Classical Register

<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/classical-register/node-appearance.png" alt="Node appearance" width="100"/>
<br /><br />

<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/classical-register/input.png" alt="Node input" width="500"/>




