# Single Qubit Quantum Gates

## Identity Gate

<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/identity-gate/node-appearance.png" alt="Node appearance" width="150px"/>
<br /><br />

**This node applies the identity gate to the input qubit.**
**The identity gate corresponds to a null operation.**
**It does not affect the state of the qubit.**
<br />

### Input
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/identity-gate/input.png" alt="Node input" width="650px"/><br />

### Output
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/identity-gate/output.png" alt="Node output" width="650px"/><br />

<a href="https://qiskit.org/textbook/ch-states/single-qubit-gates.html#igate">Identity gate - Qiskit textbook</a><br/>
<a href="https://qiskit.org/documentation/stubs/qiskit.circuit.QuantumCircuit.html#qiskit.circuit.QuantumCircuit.i">Identity gate - Qiskit documentation</a>
<br/><br/>





## NOT Gate

<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/not-gate/node-appearance.png" alt="Node appearance" width="150px"/>
<br /><br />

**Also called the X gate, this node inverses the qubit state: 0 &#8594; 1 & 1 &#8594; 0.**
<br /><br />

In terms of the <b>Bloch Sphere</b>, this corresponds to a reflection of the sphere along the x-axis.
<br/>

### Input
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/not-gate/input.png" alt="Node input" width="650px"/><br />

### Output
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/not-gate/output.png" alt="Node output" width="650px"/><br />

<a href="https://qiskit.org/textbook/ch-states/single-qubit-gates.html#xgate">NOT gate - Qiskit textbook</a><br/>
<a href="https://qiskit.org/documentation/stubs/qiskit.circuit.QuantumCircuit.html#qiskit.circuit.QuantumCircuit.x">NOT gate - Qiskit documentation</a>
<br/><br/>




## Rotation Gate

<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/rotation-gate/node-appearance.png" alt="Node appearance" width="150px"/>
<br /><br />

**This node rotates the input qubit by a given angle about the x, y or z axis.**
<br /><br />

To do so, open the node properties, select the rotation axis & 
drag the slider to specify the angle of rotation (in radians). 
<br /><br />
In terms of the <b>Bloch Sphere</b>, this corresponds to a rotation of the sphere along the specified axis.
<br/>

### Input
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/rotation-gate/input.png" alt="Node input" width="650px"/><br />

### Output
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/rotation-gate/output.png" alt="Node output" width="650px"/><br />

<a href="https://qiskit.org/documentation/stubs/qiskit.circuit.QuantumCircuit.html#qiskit.circuit.QuantumCircuit.rx">X-axis rotation - Qiskit documentation</a><br/>
<a href="https://qiskit.org/documentation/stubs/qiskit.circuit.QuantumCircuit.html#qiskit.circuit.QuantumCircuit.ry">Y-axis rotation - Qiskit documentation</a><br/>
<a href="https://qiskit.org/documentation/stubs/qiskit.circuit.QuantumCircuit.html#qiskit.circuit.QuantumCircuit.rz">Z-axis rotation - Qiskit documentation</a><br/>
<br/><br/>





## Phase Gate

<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/phase-gate/node-appearance.png" alt="Node appearance" width="150px"/>
<br /><br />

**This node allows you to apply a phase of e<sup>i&#955;</sup> to the input qubit.**
<br /><br />

To do this, open the node properties & drag the slider to specify the angle &#955; (in radians) 
by which you would like to shift the input qubit phase.
<br /><br />
A phase shift correspond to adding a factor e<sup>i&#955;</sup> in front of the '1' state of the qubit. 
If the qubit is in a superposition state, only the '1' state is affected by the phase.
<br/><br/>
In terms of the <b>Bloch Sphere</b> representation, this corresponds to a rotation of &#955; radians around the z-axis. 
However, in terms of qubit state, a phase shift differs from a z-rotation by a global phase of e<sup>i&#955;/2</sup>.
<br/>

### Input
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/phase-gate/input.png" alt="Node input" width="650px"/><br />

### Output
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/phase-gate/output.png" alt="Node output" width="650px"/><br />

<a href="https://qiskit.org/textbook/ch-states/single-qubit-gates.html#rzgate">Phase gate - Qiskit textbook</a><br/>
<a href="https://qiskit.org/documentation/stubs/qiskit.circuit.QuantumCircuit.html#qiskit.circuit.QuantumCircuit.p">Phase gate - Qiskit documentation</a>
<br/><br/>




## Unitary Gate

<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/unitary-gate/node-appearance.png" alt="Node appearance" width="150px"/>
<br /><br />

**This node applies the unitary (U) quantum gate to the input qubit.**
**It is the most general single qubit gate, it can apply any rotation and a phase shift.**
<br /><br />

To do so, open the node properties and use the sliders to set the values
of the 3 gate parameters:
<ul>
    <li>Theta (&#952;): the rotation angle in radians along the y-axis</li>
    <li>Phi (&#966;): the rotation angle in radians along the z-axis</li>
    <li>Lambda (&#955;): the angle in radians for the phase shift</li>
</ul> 
A phase shift correspond to adding a factor e<sup>i&#955;</sup> in front of the '1' state of the qubit. 
If the qubit is in a superposition state, only the '1' state is affected by the phase shift.
<br/><br/>
In terms of the <b>Bloch Sphere</b>, this corresponds to rotations around
the y and z-axis along with a phase shift.
<br/>

### Input
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/unitary-gate/input.png" alt="Node input" width="650px"/><br />

### Output
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/unitary-gate/output.png" alt="Node output" width="650px"/><br />

<a href="https://qiskit.org/textbook/ch-states/single-qubit-gates.html#generalU">Unitary gate - Qiskit textbook</a><br/>
<a href="https://qiskit.org/documentation/stubs/qiskit.circuit.QuantumCircuit.html#qiskit.circuit.QuantumCircuit.u">Unitary gate - Qiskit documentation</a>
<br/><br/>




## Hadamard Gate

<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/hadamard-gate/node-appearance.png" alt="Node appearance" width="150px"/>
<br /><br />

**This node allows you to apply the Hadamard gate.**
**The Hadamard is mostly used to change a qubit from the '0' or '1' state to an equiprobable superposition of the 2 states (50% '0' / 50% '1').**
<br /><br />

Applying the hadamard gate to a qubit in the '0' state will put it in
the <b>Bloch Sphere</b> state at the intersection with the positive x-axis, known as |+> state. <br/>
Applying it to a qubit in the '1' state will put it in the <b>Bloch Sphere</b> state
at the intersection with the negative x-axis, known as |-> state.
<br/><br/>
In terms of the <b>Bloch Sphere</b>, this corresponds to 
a &#960;/2 radians rotation of the sphere along the line in between the x and 
z-axis (<u>e</u><sub>x</sub> + <u>e</u><sub>z</sub>).
<br/><br/>
The Hadamard operator being an unitary matrix, applying two successive 
Hadamard gates to the same qubit leaves the qubit in his original state.
<br/>

### Input
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/hadamard-gate/input.png" alt="Node input" width="650px"/><br />

### Output
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/hadamard-gate/output.png" alt="Node output" width="650px"/><br />

<a href="https://qiskit.org/textbook/ch-states/single-qubit-gates.html#hgate">Hadamard gate - Qiskit textbook</a><br/>
<a href="https://qiskit.org/documentation/stubs/qiskit.circuit.QuantumCircuit.html#qiskit.circuit.QuantumCircuit.h">Hadamard gate - Qiskit documentation</a>
<br/><br/>





# Multi Qubits Quantum Gates


## CNOT Gate

<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/cnot-gate/node-appearance.png" alt="Node appearance" width="150px"/>
<br /><br />

**This node allows you to apply a NOT gate to a 'target' qubit if the 'control' qubit is in the '1' state.**
**The NOT gate inverses the qubit state: 0 &#8594; 1 / 1 &#8594; 0.**
<br /><br />

To do this, connect two qubits as input and indicate whether the
target is the visually upper or visually lower qubit, out of the two input qubits.
<br /><br />
In terms of the <b>Bloch Sphere</b>,
this corresponds to a reflection of the sphere along the x-axis of the 'target' qubit.<br/>
The 'control' qubit state is not affected.
<br /><br />
Now, let's assume the 'target' qubit is in the '0' state. <br />
If the 'control' qubit is in a <b>superposition</b> state (25% '0' / 75% '1'),
then the combined state of the 2 qubits will be:
<ul>
    <li>'00' with 25% probability</li>
    <li>'11' with 75% probability</li>
</ul>
The 2 qubits are now connected by a 'spooky' phenomenon called <b>entanglement</b>.
<br/><br/>
<a href="https://qiskit.org/textbook/ch-gates/multiple-qubits-entangled-states.html#entangled">Entanglement - Qiskit textbook</a>
<br />  

### Input
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/cnot-gate/input.png" alt="Node input" width="650px"/><br />

### Output
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/cnot-gate/output.png" alt="Node output" width="650px"/><br />

<a href="https://qiskit.org/textbook/ch-gates/multiple-qubits-entangled-states.html#cnot">CNOT gate - Qiskit textbook</a><br/>
<a href="https://qiskit.org/documentation/stubs/qiskit.circuit.QuantumCircuit.html#qiskit.circuit.QuantumCircuit.cx">CNOT gate - Qiskit documentation</a>
<br /><br />






## TOFFOLI Gate

<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/toffoli-gate/node-appearance.png" alt="Node appearance" width="150px"/>
<br /><br />

**This node allows you to apply a NOT gate to a 'target' qubit if the 2 'control' qubits are in the '1' state.**
**The NOT gate inverses the qubit state: 0 &#8594; 1 / 1 &#8594; 0.**
<br /><br />

To do this, connect three qubits as input and indicate the visual position (top, middle or bottom) 
of the 'target' qubit among the connected qubits.
<br /><br/>
In terms of the <b>Bloch Sphere</b>, 
this corresponds to a reflection of the sphere along the x-axis of the 'target' qubit.<br/>
The 'control' qubits states are not affected.
<br /><br />
Now, let's assume the 'target' qubit in the '0' state. <br />
If the 2 'control' qubits that are in the same <b>superposition</b> state (50% '0' / 50% '1'),
then the combined state of the 3 qubits will be:
<ul> 
    <li>'00 0' with 25% probability</li>
    <li>'01 0' with 25% probability</li>
    <li>'10 0' with 25% probability</li>
    <li>'11 1' with 25% probability</li>
</ul>
The 3 qubits are now connected by a 'spooky' phenomenon called <b>entanglement</b>.
<br/><br/>
<a href="https://qiskit.org/textbook/ch-gates/multiple-qubits-entangled-states.html#entangled">Entanglement - Qiskit textbook</a>  
<br/>

### Input
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/toffoli-gate/input.png" alt="Node input" width="650px"/><br />

### Output
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/toffoli-gate/output.png" alt="Node output" width="650px"/><br />

<a href="https://qiskit.org/textbook/ch-gates/more-circuit-identities.html#ccx">TOFFOLI gate - Qiskit textbook</a><br/>
<a href="https://qiskit.org/documentation/stubs/qiskit.circuit.QuantumCircuit.html#qiskit.circuit.QuantumCircuit.toffoli">TOFFOLI gate - Qiskit documentation</a>
<br /><br />





## Controlled-U Gate

<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/controlled-u-gate/node-appearance.png" alt="Node appearance" width="150px"/>
<br /><br />

**This node allows you to apply a unitary (U) gate to a 'target' qubit if the 'control' qubit is in the '1' state.**
**The CU gate is the most general 2-qubits gate, it can apply any rotation, a phase shift and a global phase.**
<br /><br />

To do this, connect two qubits as input and indicate whether the
target is the visually upper or visually lower qubit, out of the two input qubits.
<br />
Then, use the sliders to set the values of the 4 gate parameters:
<ul>
    <li>Theta (&#952;): the rotation angle in radians along the y-axis</li>
    <li>Phi (&#966;): the rotation angle in radians along the z-axis</li>
    <li>Lambda (&#955;): the angle in radians for the phase shift</li>
    <li>Gamma (&gamma;): the angle in radians for the global phase</li>
</ul> 
A phase shift correspond to adding a factor e<sup>i&#955;</sup> in front of the '1' state of the qubit. 
If the qubit is in a superposition state, only the '1' state is affected by the phase.
<br/><br/>
A global phase correspond to adding a factor e<sup>i&gamma;</sup> in front of the overall qubit state.
If the qubit is in a superposition state, both the '0' and '1' states of the qubit are affected by the global phase.
<br/><br/>
In terms of the <b>Bloch Sphere</b>, this corresponds to rotations around
the y and z-axis along with a global phase and a phase shift of the 'target' qubit.
The 'control' qubit state is not affected.
<br /><br />
Now, let's assume we apply a U(&#960;,0,0) gate to a 'target' qubit in the '0' state. In this case the U gate is equivalent to a NOT gate (0 &#8594; 1 & 1 &#8594; 0).<br />
If the 'control' qubit is in a <b>superposition</b> state (25% '0' / 75% '1'),
then the combined state of the 2 qubits will be:
<ul>
    <li>'00' with 25% probability</li>
    <li>'11' with 75% probability</li>
</ul>
The 2 qubits are now connected by a 'spooky' phenomenon called <b>entanglement</b>.
<br/><br/>
<a href="https://qiskit.org/textbook/ch-gates/multiple-qubits-entangled-states.html#entangled">Entanglement - Qiskit textbook</a>  
<br />

### Input
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/controlled-u-gate/input.png" alt="Node input" width="650px"/><br />

### Output
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/controlled-u-gate/output.png" alt="Node output" width="650px"/><br />

<a href="https://qiskit.org/documentation/stubs/qiskit.circuit.QuantumCircuit.html#qiskit.circuit.QuantumCircuit.cu">CU gate - Qiskit documentation</a>
<br /><br />






## Multi-controlled-U Gate

<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/multi-controlled-u-gate/node-appearance.png" alt="Node appearance" width="150px"/>
<br /><br />

**This node allows you to apply a unitary (U) gate to a 'target' qubit if all 'control' qubits are in the '1' state.**
**The MCU gate is the most general multi qubits gate, it can apply any rotation and a phase shift.**
<br /><br />

To do this, open the node properties and enter the number of 'control' qubits.
Connect the 'control' qubits and one 'target' qubit as inputs. 
<br />
Indicate the visual rank (higher, second higher ...) of the 'target' qubit among the connected qubits.
<br />
Then, use the sliders to set the values of the 3 gate parameters:
<ul>
<li>Theta (&#952;): the rotation angle in radians along the y-axis</li>
<li>Phi (&#966;): the rotation angle in radians along the z-axis</li>
<li>Lambda (&#955;): the angle in radians for the phase shift</li>
</ul> 
A phase shift correspond to adding a factor e<sup>i&#955;</sup> in front of the '1' state of the qubit. 
If the qubit is in a superposition state, only the '1' state is affected by the phase.
<br/><br/>
In terms of the <b>Bloch Sphere</b>, this corresponds to rotations around
the y and z-axis along with a phase shift of the 'target' qubit.
The 'control' qubits states are not affected.
<br /><br />
Now, let's assume we apply a U(&#960;,0,0) gate to a 'target' qubit in the '0' state. In this case the U gate is equivalent to a NOT gate (0 &#8594; 1 & 1 &#8594; 0).
<br />
Let's assume that we are using 2 'control' qubits that are in the same <b>superposition</b> state (50% '0' / 50% '1').
Then the combined state of the 3 qubits will be:
<ul>
    <li>'00 0' with 25% probability</li>
    <li>'01 0' with 25% probability</li>
    <li>'10 0' with 25% probability</li>
    <li>'11 1' with 25% probability</li>
</ul>
The 3 qubits are now connected by a 'spooky' phenomenon called <b>entanglement</b>.
<br/><br/>
<a href="https://qiskit.org/textbook/ch-gates/multiple-qubits-entangled-states.html#entangled">Entanglement - Qiskit textbook</a>  
<br/>

### Input
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/multi-controlled-u-gate/input.png" alt="Node input" width="650px"/><br />

### Output
<img src="https://raw.githubusercontent.com/louislefevre/node-red-contrib-quantum/master/resources/quantum-nodes/multi-controlled-u-gate/output.png" alt="Node output" width="650px"/><br />

<a href="https://qiskit.org/textbook/ch-states/single-qubit-gates.html#generalU">Unitary gate - Qiskit textbook</a><br/>
<a href="https://qiskit.org/documentation/stubs/qiskit.circuit.QuantumCircuit.html#qiskit.circuit.QuantumCircuit.u">Unitary gate - Qiskit documentation</a>
<br /><br />
