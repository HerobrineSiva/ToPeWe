# Reader Reference
## Quantum Computing

This file explains the terminology, symbols, abbreviations, and reading conventions used in the main Quantum Computing learning record.

Main document: [QuantumComputing](./QuantumComputing)

---

## 1. Core terms

| Term | Meaning |
|---|---|
| Classical computing | Computation using classical information and devices, commonly represented with bits. |
| Bit | A classical unit of information with logical value 0 or 1. |
| Quantum computing | Computation that uses quantum-mechanical systems to represent and process information. |
| Qubit | A quantum bit, the basic unit of quantum information. |
| Quantum state | The mathematical description of a quantum system. |
| Basis state | One of the reference states used to describe or measure a quantum system. For a computational-basis qubit these are `\\|0⟩` and `\\|1⟩`. |
| Superposition | A quantum state formed as a linear combination of basis states. |
| Probability amplitude | A complex number associated with a basis state; its squared magnitude gives the probability of that measurement outcome in the relevant basis. |
| Measurement | An operation that obtains a classical result from a quantum system according to measurement probabilities. |
| Entanglement | A relationship in which a joint quantum state cannot be described as independent states of its parts. |
| Interference | The combination of probability amplitudes, which can increase or decrease the likelihood of outcomes. |
| Quantum gate | An operation used to transform quantum states. |
| Quantum circuit | A sequence of quantum gates, measurements, and other operations used to perform a computation. |
| Decoherence | Loss of quantum coherence due to interaction with the environment. |
| Noise | Unwanted variation or error in quantum hardware or operations. |
| Quantum error correction | Methods that encode and protect quantum information against errors. |
| Physical qubit | A qubit implemented directly in a physical device. |
| Logical qubit | A more reliable encoded qubit constructed using multiple physical qubits and error-correction methods. |
| Quantum advantage | Evidence that a quantum system performs a defined task better than the best relevant classical alternative under stated conditions. |
| Quantum supremacy | A term used for a demonstration in which a quantum device performs a specific task beyond practical classical simulation under the comparison used. |

## 2. Mathematical symbols

| Symbol | Meaning |
|---|---|
| `\\|0⟩` | Computational basis state zero. |
| `\\|1⟩` | Computational basis state one. |
| `\\|ψ⟩` | “Ket psi”; notation for a quantum state vector. |
| `α` | Alpha; a complex probability amplitude. |
| `β` | Beta; a complex probability amplitude. |
| `|α|²` | Probability of measuring 0 for the state `α|0⟩ + β|1⟩` in the computational basis. |
| `|β|²` | Probability of measuring 1 for that state in the computational basis. |
| `√` | Square-root symbol. |
| `⊗` | Tensor product, used to combine state spaces or systems. |
| `H` | Hadamard gate, which creates or transforms superpositions. |
| `X` | Pauli-X gate, which swaps computational basis states 0 and 1. |
| `CNOT` | Controlled-NOT gate, a two-qubit operation often used to create entanglement. |

## 3. Important abbreviations

| Abbreviation | Meaning |
|---|---|
| ToPeWe | Topic Per Week |
| QC | Quantum Computing |
| Qubit | Quantum bit |
| QPU | Quantum Processing Unit |
| IBM | International Business Machines |
| NIST | National Institute of Standards and Technology |
| RSA | Rivest–Shamir–Adleman public-key cryptosystem |
| ECC | Elliptic-Curve Cryptography |
| Shor's algorithm | A quantum algorithm for integer factorisation and discrete logarithms |
| V | Version |
| Q | Quantum Computing source identifier in a future expanded source register |

## 4. Common misconceptions to avoid

- A qubit is not simply a classical bit switching quickly between 0 and 1.
- Superposition does not mean that all answers can be read out simultaneously.
- A quantum computer does not automatically outperform a classical computer.
- Entanglement is not merely a physical cable or ordinary communication link between qubits.
- A spinning coin is an analogy for uncertainty, not a literal quantum system.
- Quantum computers available today cannot break all modern encryption in seconds.
- The 2019 Sycamore result was a specialised experiment, not proof of universal quantum speed superiority.

## 5. Hardware terminology

| Term | Meaning |
|---|---|
| Superconducting qubit | A qubit implemented using a superconducting electrical circuit. |
| Trapped ion | An ion confined by electromagnetic fields and controlled for quantum operations. |
| Photon | A quantum of light, used in photonic quantum information systems. |
| Neutral atom | An electrically neutral atom controlled as part of a quantum system. |
| Cryogenic system | Equipment that produces extremely low temperatures, often required by superconducting quantum processors. |
| Vacuum chamber | An enclosure that maintains a low-pressure environment for certain quantum hardware. |
| Control electronics | Electronics used to operate and measure quantum devices. |

## 6. How to interpret claims about quantum advantage

A claim of quantum advantage should identify:
1. The exact task being performed.
2. The quantum hardware and algorithm used.
3. The classical algorithm and hardware used for comparison.
4. Whether the comparison is measured or estimated.
5. The accuracy, error rate, and resource requirements.
6. Whether the task has practical value beyond a benchmark.

A speed comparison for one benchmark must not be generalised to every problem.

## 7. Source-quality checklist

When adding a quantum computing source, ask:

- Is the source a scientific paper, official standards organisation, university course, vendor explanation, or general article?
- Does it explain the physical and mathematical context accurately?
- Is a performance claim tied to a specific task and comparison?
- Does it distinguish demonstrated capability from future potential?
- Are limitations, error rates, and hardware requirements discussed?
- Can the underlying paper or technical documentation be accessed?

---

## 8. Maintenance

Add new terms as they appear in the main notes. Keep definitions consistent with standard quantum-information terminology and revise them when the learner's understanding improves.
