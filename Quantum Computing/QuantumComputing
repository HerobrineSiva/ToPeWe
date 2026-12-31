# Quantum Computing
## Learning Record: Foundations, Principles, Hardware, and Applications

> **ToPeWe learning archive**  
> Week: 001  
> Topic Code: T001  
> Topic Name: Quantum Computing  
> Version: V002  
> Status: Foundational notes reconstructed; further study in progress  
> Last Updated: 2026-12-31

---

## 1. What is quantum computing?

Quantum computing is a specialised approach to computation that uses quantum-mechanical systems to represent and process information.

A conventional computer uses **bits**, each represented as either 0 or 1. A quantum computer uses **quantum bits**, or **qubits**, whose states can involve quantum superposition and entanglement. Quantum algorithms also use interference to shape the probabilities of measurement outcomes.

Quantum computers are not simply faster versions of ordinary computers. They are designed for particular classes of problems where a quantum algorithm may offer an advantage. They are not expected to replace classical computers for everyday tasks in general.

## 2. Classical bits and quantum bits

### 2.1 Classical bit

A classical bit has one of two logical values:

- 0
- 1

A computer represents and manipulates these values using physical electronic or other hardware states.

### 2.2 Qubit

A qubit is the basic unit of quantum information. A pure single-qubit state can be written as:

\[
|\psi\rangle = \alpha|0\rangle + \beta|1\rangle
\]

Here:
- \(|0\rangle\) and \(|1\rangle\) are the computational basis states.
- \(\alpha\) and \(\beta\) are complex probability amplitudes.
- The probabilities of measuring 0 or 1 are \(|\alpha|^2\) and \(|\beta|^2\).
- For a normalised state, \(|\alpha|^2 + |\beta|^2 = 1\).

A qubit is not simply a classical bit rapidly switching between 0 and 1. Its state is described by quantum mechanics, and measurement produces a classical outcome according to the state’s probabilities.

## 3. Core principles

### 3.1 Superposition

Superposition means a quantum system can be in a state that is a linear combination of possible basis states.

For a qubit, this can be represented as:

\[
|\psi\rangle = \alpha|0\rangle + \beta|1\rangle
\]

When the qubit is measured in the computational basis, the result is 0 with probability \(|\alpha|^2\) and 1 with probability \(|\beta|^2\).

**Coin analogy:** A coin spinning in the air can help introduce the idea that the result is not yet known. However, a spinning classical coin is not a true quantum superposition. The analogy is limited and should not be used as a literal explanation of a qubit.

**Important correction:** Superposition does not mean that a quantum computer simply tries every answer and then reads all answers at once. Measurement gives limited information. Quantum algorithms are designed so that interference makes useful outcomes more likely.

### 3.2 Entanglement

Entanglement is a quantum relationship between systems in which the joint state cannot be described as independent states of each part.

For example, two qubits can form an entangled state such as:

\[
|\Phi^+\rangle = \frac{|00\rangle + |11\rangle}{\sqrt{2}}
\]

When measured in the computational basis, this state produces correlated results: 00 or 11. Each individual result is not predetermined by a simple classical hidden instruction in the standard quantum description.

Entanglement is not merely the act of connecting many qubits with cables. It is a property of the joint quantum state and is one of the resources used by quantum algorithms.

### 3.3 Interference

Quantum states have probability amplitudes. During a quantum computation, amplitudes can combine constructively or destructively.

- Constructive interference can increase the amplitude of some outcomes.
- Destructive interference can reduce or cancel the amplitude of other outcomes.

Quantum algorithms use carefully designed operations and interference to increase the likelihood of useful measurement results.

### 3.4 Measurement

Measurement converts quantum information into a classical result. For a qubit in the state \(\alpha|0\rangle + \beta|1\rangle\), measurement in the computational basis returns 0 or 1 with the probabilities described above.

A measurement does not reveal every component of a superposition. Repeated runs may be needed to estimate the outcome distribution.

### 3.5 Decoherence and noise

Qubits are fragile. Interactions with the environment, imperfect control, and hardware noise can damage the quantum state. Loss of the coherence needed for quantum behaviour is called **decoherence**.

Quantum hardware and algorithms must manage errors. Quantum error correction uses additional physical resources to protect logical quantum information, and large-scale fault-tolerant quantum computing remains a major engineering challenge.

## 4. How quantum computation works

A common model is the **quantum circuit model**:

1. Prepare qubits in an initial state.
2. Apply quantum gates to change their states.
3. Use gates that can create entanglement between qubits.
4. Arrange operations so that interference shapes the outcome probabilities.
5. Measure the qubits to obtain classical results.
6. Repeat the circuit when needed to collect statistics.

Quantum gates are operations on qubits. They are represented mathematically by unitary transformations in the ideal circuit model.

A quantum computer works together with classical computers. Classical systems commonly handle tasks such as control, calibration, input preparation, error processing, and interpretation of results.

## 5. Quantum hardware

Quantum computers can be built using different physical approaches. Examples include:

- **Superconducting circuits:** Electrical circuits operated at extremely low temperatures to exhibit quantum behaviour.
- **Trapped ions:** Individual ions held and controlled using electromagnetic fields and laser or microwave techniques.
- **Photonic systems:** Use particles of light (photons) to encode and process quantum information.
- **Neutral atoms:** Use carefully controlled neutral atoms as qubits.
- **Other approaches:** Research also explores semiconductor spin qubits and other physical platforms.

There is no single universal appearance of a quantum computer. Some systems require cryogenic equipment, vacuum chambers, lasers, precision electronics, and extensive control infrastructure. The physical design depends on the qubit technology.

## 6. What can quantum computers be used for?

Potential and active research areas include:

- **Chemistry and materials science:** Simulating quantum systems that are difficult to model exactly with classical methods.
- **Physics research:** Studying quantum many-body systems and other specialised physical problems.
- **Optimisation:** Investigating whether quantum methods can help with particular optimisation problems.
- **Cryptography and cybersecurity:** Understanding how future large-scale quantum computers could affect some public-key cryptographic systems, and developing quantum-resistant cryptography.
- **Scientific research:** Exploring algorithms and computational methods that may provide advantages for specific tasks.

These are research areas, not guarantees of practical advantage. The usefulness of a quantum computer depends on the problem, algorithm, hardware quality, error rates, and comparison with the best classical methods.

### 6.1 Cybersecurity: an important distinction

A sufficiently capable, fault-tolerant quantum computer running Shor's algorithm could threaten widely used public-key systems based on integer factorisation or discrete logarithms, such as RSA and elliptic-curve cryptography.

This does **not** mean that today's quantum computers can break ordinary encryption in seconds. Current quantum hardware is not a general-purpose machine capable of doing that at practical scale.

Post-quantum cryptography develops classical cryptographic algorithms designed to resist attacks from both classical and quantum computers. Migration planning is important even before large-scale quantum computers exist because sensitive data may need long-term protection.

## 7. A historical research example: Google's Sycamore experiment

In 2019, Google's research team published an experiment using a programmable superconducting processor with 53 qubits. The paper reported that the processor sampled a particular quantum circuit's output distribution in about 200 seconds. The authors estimated that the corresponding task would take approximately 10,000 years on a then state-of-the-art classical supercomputer.

This result was presented as **quantum supremacy** for that specific sampling task.

Important context:
- The experiment did not show that quantum computers are faster at every task.
- It was a specialised benchmark, not a demonstration of a general-purpose quantum computer replacing a classical supercomputer.
- The classical comparison was an estimate based on the algorithms and hardware considered in the 2019 paper. Classical simulation methods can improve, so the number should not be treated as a timeless benchmark.
- “Quantum supremacy” is the term used in the original paper; “quantum advantage” is also used in the field, often with different meanings and standards.

## 8. Limitations and current challenges

- Qubits are sensitive to noise and environmental disturbances.
- Maintaining coherence and controlling many qubits is difficult.
- Error correction can require many physical qubits to create a more reliable logical qubit.
- Scaling hardware while maintaining high fidelity is challenging.
- Quantum algorithms provide advantages only for particular problems, not every computation.
- Classical computers remain more suitable, cheaper, and more reliable for most everyday computing tasks.
- Claims of advantage need careful comparison with the best available classical methods.

## 9. Corrections to the original notes

| Original idea | Corrected understanding |
|---|---|
| Quantum computers are simply much faster computers. | They are specialised systems that may offer advantages for particular problems. |
| A qubit changes between 0 and 1 simultaneously. | A qubit can occupy a quantum superposition, described by probability amplitudes. |
| A quantum computer tries every chess move or answer at once. | Superposition, entanglement, and interference are used by algorithms; measurement does not reveal all possible answers. |
| A coin in the air is both heads and tails. | A spinning coin is only a limited analogy; it is not a quantum superposition. |
| Entanglement means many qubits are connected together. | Entanglement is a non-classical property of a joint quantum state. |
| Quantum computers are used to break encryption in seconds. | A sufficiently powerful fault-tolerant quantum computer could threaten some public-key cryptography; today's devices cannot do this at practical scale. |
| Sycamore proved quantum computers are always faster. | The 2019 result concerned one specific sampling benchmark and a classical runtime estimate. |
| Every quantum computer looks like a chandelier. | Hardware appearance depends on the physical qubit technology. |
| The first quantum computer was built in 1981. | The original notes gave no source for this claim, so it has been removed pending reliable historical verification. |
| Quantum computers can find lost socks. | This was a joke, not a technical capability. It is not a research claim. |

## 10. Questions for further learning

1. What mathematical ideas are needed to understand a qubit state?
2. How do complex numbers and vectors represent quantum states?
3. What is the Bloch sphere?
4. How do common quantum gates such as X, H, and CNOT work?
5. How can a circuit create an entangled state?
6. How do measurement probabilities change after applying gates?
7. What are quantum algorithms such as Deutsch–Jozsa, Grover's search, and Shor's algorithm designed to do?
8. What is the difference between physical qubits and logical qubits?
9. How does quantum error correction work?
10. Which problems have demonstrated a practical quantum advantage over the best classical methods?

## 11. Practical exploration

Possible next steps, not yet completed:

- Use an interactive quantum circuit simulator to prepare and measure a single qubit.
- Apply a Hadamard gate and observe measurement statistics.
- Create a two-qubit Bell state and examine correlated outcomes.
- Compare a classical random-bit experiment with quantum measurement results.
- Follow an introductory quantum programming tutorial and document the circuit, code, and output.
- Study linear algebra concepts needed to understand quantum states and gates.

## 12. References

1. IBM, [What is Quantum Computing?](https://www.ibm.com/think/topics/quantum-computing)
2. IBM, [What is a Qubit?](https://www.ibm.com/think/topics/qubit)
3. National Institute of Standards and Technology (NIST), [Quantum Computing Explained](https://www.nist.gov/quantum-information-science/quantum-computing-explained)
4. IBM Quantum Learning, [Quantum Computing Fundamentals](https://quantum.cloud.ibm.com/learning/en/courses/quantum-business-foundations/quantum-computing-fundamentals)
5. Google Research, [Quantum Supremacy Using a Programmable Superconducting Processor](https://research.google/pubs/quantum-supremacy-using-a-programmable-superconducting-processor/)
6. Arute, F. et al. (2019). “Quantum supremacy using a programmable superconducting processor.” *Nature*, 574, 505–510. https://doi.org/10.1038/s41586-019-1666-5

---

## 13. Revision history

| Version | Date | Changes |
|---|---|---|
| V001 | Original record | Initial introductory notes on quantum computing. |
| V002 | 2026-12-31 | Reconstructed the foundations, corrected misconceptions about qubits, superposition, entanglement, speed, hardware, applications, and cybersecurity; added limitations and reliable references. |
