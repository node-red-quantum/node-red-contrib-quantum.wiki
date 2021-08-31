## Measure

<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/measure/node-appearance.png" alt="Node appearance" width="150px"/>
<br /><br />

**This node measures the value of a qubit ('0' or '1') and saves the result on a classical bit.**
<br /><br />

To do so, open the node properties and select on which classical bit to save the measurement result:
<ul>
    <li>If using registers, select a classical bit from the appropriate classical register.</li>
    <li>If not using registers, select a classical bit from the list.</li>
</ul>
It is very important to understand that, even though a qubit can take an infinite number of states, 
our technology only allows us to measure '0' or '1', like on a classical bit. <br/>
Since we measure and interpret a qubit state using classical machines, this can be seen as a projection 
of quantum computing back to classical computing: from quantum states back to binary values. 
<br/><br />
This leads to probabilistic measurement results.
In terms of the <b>Bloch Sphere</b>, the closest the qubit state is from the '1 state', the more likely we are to measure a '1'.
<br /><br />
<b>Careful -</b> The act of measuring a qubit collapses the qubit state: the state of the qubit after being measured 
is not representative of the qubit state before the measurement.<br/>
Please measure the qubits at the end of the quantum circuit or reset them after a measurement.
<br/>

### Input
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/measure/input.png" alt="Node input" width="650px"/><br />

### Output
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/measure/output.png" alt="Node output" width="650px"/><br />

<a href="https://qiskit.org/textbook/ch-states/representing-qubit-states.html#rules-measurement">Qubit measurement - Qiskit textbook</a><br/>
<a href="https://qiskit.org/documentation/stubs/qiskit.circuit.QuantumCircuit.html#qiskit.circuit.QuantumCircuit.measure">Qubit measurement - Qiskit documentation</a>
<br/><br/>





## Bloch Sphere

<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/bloch-sphere/node-appearance.png" alt="Node appearance" width="150px"/>
<br /><br />

**This node is used to generate a bloch sphere representation of the state of each qubit.**
<br /><br />

To do so, place this node at the end of the quantum circuit and 
connect all qubit objects from the circuit.
<br />
If not all qubit objects are connected, the node will assume that 
the circuit has not finished running and will wait indefinitely.
<br /><br />
To visualise the generated bloch spheres into the Node-RED editor, we recommend to download the 
<a href="https://flows.nodered.org/node/node-red-contrib-image-output">node-red-contrib-image-output</a> 
module and connect it to the output of the <i>Bloch Sphere</i> node.
<br /><br />
<b>Careful -</b> <i>Measure</i> nodes are not compatible with the <i>Bloch Sphere</i> node because 
the act of measuring a qubit collapses the qubit state.<br/>
Please remove <i>Measure</i> nodes from the circuit before using the <i>Bloch Sphere</i> node.
<br /><br />
For more details on the <b>Bloch Sphere</b> representation of qubit states, please refer to the 
<i>Details</i> section of the <i>Quantum Circuit</i> node.
<br />

### Input
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/bloch-sphere/input.png" alt="Node input" width="650px"/><br />

### Output
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/bloch-sphere/output.png" alt="Node output" width="650px"/><br />

<a href="https://qiskit.org/textbook/ch-states/representing-qubit-states.html#bloch-sphere-2">Bloch Sphere - Qiskit textbook</a><br />
<a href="https://qiskit.org/documentation/stubs/qiskit.visualization.plot_bloch_multivector.html">Bloch Sphere - Qiskit documentation</a>
<br /><br />







## Circuit Diagram

<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/circuit-diagram/node-appearance.png" alt="Node appearance" width="150px"/>
<br /><br />

**This node is used to generate a diagram of your quantum circuit.**
<br /><br />

To do so, place this node at the end of the quantum circuit and 
connect all qubit objects from the circuit.
<br />
If not all qubit objects are connected, the node will assume that 
the circuit has not finished running and will wait indefinitely.
<br /><br />
To visualise the generated diagram into the Node-RED editor, we recommend to download the 
<a href="https://flows.nodered.org/node/node-red-contrib-image-output">node-red-contrib-image-output</a> 
module and connect it to the output of the <i>Circuit Diagram</i> node.
<br /><br />
It is a common feature in Qiskit to generate visual representations of your circuit for
debugging since it is often easier to visualise a quantum circuit rather than reading the equivalent python code.
<br />

### Input
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/circuit-diagram/input.png" alt="Node input" width="650px"/><br />

### Output
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/circuit-diagram/output.png" alt="Node output" width="650px"/><br />

<a href="https://qiskit.org/documentation/stubs/qiskit.circuit.QuantumCircuit.html#qiskit.circuit.QuantumCircuit.draw">Circuit Diagram - Qiskit documentation</a>
<br /><br />






## Script

<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/script/node-appearance.png" alt="Node appearance" width="150px"/>
<br /><br />

**This node is used to generate the python Qiskit script of the quantum circuit.**
<br /><br />

To do so, place this node at the end of the quantum circuit and 
connect all qubit objects from the circuit.
<br />
If not all qubit objects are connected, the node will assume that 
the circuit has not finished running and will wait indefinitely.
<br />

### Input
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/script/input.png" alt="Node input" width="650px"/><br />

### Output
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/script/output.png" alt="Node output" width="650px"/><br />

<a href="https://qiskit.org/textbook/preface.html">Qiskit textbook</a>
<br /><br />






## Histogram Simulator

<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/histogram-simulator/node-appearance.png" alt="Node appearance" width="150px"/>
<br /><br />

**This node simulates the operation of the quantum circuit and returns a histogram representation of the outputs.**
<br /><br />

To do so, indicate the number of times you would like to simulate the circuit (shots), 
place this node at the end of the quantum circuit and 
connect all qubit objects from the circuit.
<br />
If not all qubit objects are connected, the node will assume that 
the circuit has not finished running and will wait indefinitely.
<br /><br />
To visualise the generated diagram into the Node-RED editor, we recommend to download the 
<a href="https://flows.nodered.org/node/node-red-contrib-image-output">node-red-contrib-image-output</a> 
module and connect it to the output of the <i>Circuit Diagram</i> node.
<br /><br />
The <b>output of a quantum circuit</b> correspond to the value of the classical bits that were set up with the circuit. <br />
The <i>Measure</i> node is the only node capable of changing a classical bit value. Simulating a quantum circuit
without any <i>Measure</i> nodes will simply result in all the shots generating the same number: the default classical 
bits value (e.g. 000 for 3 bits).
<br /><br />
The number of shots refers to the number of times the circuit is run to obtain
a probability distribution of results. This is due to the probabilistic nature of qubit measurements.<br />
The 'counts' refer to the number of shots that resulted in each output of the circuit.<br />
For more information about qubit measurements, please refer to the <i>Measure</i> node documentation.
<br /><br />
This node makes use of Qiskit's local QASM simulator.
<br/>

### Input
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/histogram-simulator/input.png" alt="Node input" width="650px"/><br />

### Output
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/histogram-simulator/output.png" alt="Node output" width="650px"/><br />

<a href="https://qiskit.org/documentation/stubs/qiskit.providers.aer.QasmSimulator.html">QASM simulator - Qiskit documentation</a> <br/>
<a href="https://qiskit.org/documentation/stubs/qiskit.result.Result.html#qiskit.result.Result.get_counts">Counts output - Qiskit documentation</a> <br/>
<a href="https://qiskit.org/documentation/stubs/qiskit.visualization.plot_histogram.html">Histogram - Qiskit documentation</a>
<br /><br />







## Local Simulator

<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/local-simulator/node-appearance.png" alt="Node appearance" width="150px"/>
<br /><br />

**This node simulates the operation of a quantum circuit and returns a simulated output.**
<br /><br />

To do so, indicate the number of times you would like to simulate the circuit (shots),
place this node at the end of the quantum circuit and 
connect all qubit objects.
<br />
If not all qubit objects are connected, the node will assume that 
the circuit has not finished running and will wait indefinitely.
<br /><br />
The <b>output of a quantum circuit</b> correspond to the value of the classical bits that were set up with the circuit. <br />
The <i>Measure</i> node is the only node capable of changing a classical bit value. Simulating a quantum circuit
without any <i>Measure</i> nodes will simply result in all the shots generating the same number: the default classical 
bits value (e.g. 000 for 3 bits).
<br /><br />
The number of shots refers to the number of times the circuit is run to obtain
a probability distribution of results. This is due to the probabilistic nature of qubit measurements.<br />
The 'counts' refer to the number of shots that resulted in each output of the circuit.<br />
For more information about qubit measurements, please refer to the <i>Measure</i> node documentation.
<br /><br />
This node makes use of Qiskit's local QASM simulator. 
<br />

### Input
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/local-simulator/input.png" alt="Node input" width="650px"/><br />

### Output
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/local-simulator/output.png" alt="Node output" width="650px"/><br />

<a href="https://qiskit.org/documentation/stubs/qiskit.providers.aer.QasmSimulator.html">QASM simulator - Qiskit documentation</a> <br/>
<a href="https://qiskit.org/documentation/stubs/qiskit.result.Result.html#qiskit.result.Result.get_counts">Counts output - Qiskit documentation</a>
<br /><br />







## IBM Quantum System

<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/ibm-quantum-system/node-appearance.png" alt="Node appearance" width="150px"/>
<br /><br />

**This node sends the quantum circuit to be run on an actual quantum system and outputs the results.**
**The quantum backends are provided by IBM Quantum Services.**
<br /><br />

**This node requires an internet connection.**
<br /><br />

<b>1 -</b>
First, you need to open an <a href="https://www.ibm.com/account/">IBMid account</a> (free) and use it to 
sign in with <a href="https://quantum-computing.ibm.com/">IBM Quantum</a>. From the dashboard, 
you will be able to copy your API token and paste it into the node's properties. 
<br/><br/>
<b>2 -</b>
Then, you can either choose to run your circuit on:
<ul>
    <li>The least busy remote IBM quantum simulator</li>
    <li>The least busy actual IBM quantum system</li>
</ul>
<b>OR</b>
<br />
If you want to use a specific quantum backend from IBM, you can indicate 
its name in the 'Specific Quantum Backend' input field (e.g. 'ibmq_lima'). If empty, the node 
will use the least busy backend with enough qubits to run your circuit.
<br /><br />
You can find a list of 
<a href="https://quantum-computing.ibm.com/services?services=systems&systems=yours">quantum backends</a>
in your IBM Quantum account. <br/>
Please be aware that because of cloud services availability, your circuit will be put in a queue, 
waiting to be executed on an IBM backend which can take some time. You can check your 
<a href="https://quantum-computing.ibm.com/jobs?jobs=circuit">job status</a> from your IBM Quantum account.
<br /><br />
<b>3 -</b> 
Indicate the number of times you would like to simulate the circuit (shots). 
<br /><br />
<b>4 -</b>
By default, this node only returns the results (counts) of the quantum circuit. 
However, you can select the 'Verbose' output option to include more information such as the
quantum machine it was run on, the job ID, the time it took to run etc.
<br /><br />
<b>5 -</b>
Finally, place this node at the end of the quantum circuit and connect all qubit objects.
<br />
If not all qubit objects are connected, the node will assume that 
the circuit has not finished running and will wait indefinitely.
<br /><br />
The <b>output of a quantum circuit</b> correspond to the value of the classical bits that were set up with the circuit. <br />
The <i>Measure</i> node is the only node capable of changing a classical bit value. Simulating a quantum circuit
without any <i>Measure</i> nodes will simply result in all the shots generating the same number: the default classical 
bits value (e.g. 000 for 3 bits).
<br /><br />
The number of shots refers to the number of times the circuit is run to obtain
a probability distribution of results. This is due to the probabilistic nature of qubit measurements.<br />
The 'counts' refer to the number of shots that resulted in each output of the circuit.<br />
For more information about qubit measurements, please refer to the <i>Measure</i> node documentation.
<br />

### Input
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/ibm-quantum-system/input.png" alt="Node input" width="650px"/><br />

### Output
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/ibm-quantum-system/output.png" alt="Node output" width="650px"/><br />s

<a href="https://quantum-computing.ibm.com/services/docs/services/manage/systems/">About IBM Quantum Systems</a> <br/>
<a href="https://qiskit.org/documentation/stubs/qiskit.result.Result.html#qiskit.result.Result.get_counts">Counts output - Qiskit documentation</a>
<br /><br />
